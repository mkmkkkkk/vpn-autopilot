# VPN CLI: A Self-Healing Proxy Management System for AI-Assisted Development

A methodology for building a CLI tool that keeps your proxy alive, your AI coding tools connected, and your network resilient — without manual intervention.

Born from running Claude Code behind the GFW, where connections drop every 90 seconds and proxy nodes get blocked daily. The result: a 3,500-line shell script that manages multiple proxy instances, auto-detects failures, tries backup lanes, and recovers — all without interrupting your coding session.

This document describes the **architecture and patterns**, not a ready-to-run script. Adapt it to your setup.

---

## Table of Contents

- [The Problem](#the-problem)
- [Architecture Overview](#architecture-overview)
- [Core Concepts](#core-concepts)
  - [1. Multi-Instance Proxy Separation](#1-multi-instance-proxy-separation)
  - [2. Multi-Lane Failover](#2-multi-lane-failover)
  - [3. Network Mode Detection](#3-network-mode-detection)
  - [4. The Watchdog Loop](#4-the-watchdog-loop)
  - [5. IDE/Tool Hook Integration](#5-idetool-hook-integration)
  - [6. State & Observability](#6-state--observability)
  - [7. Chain Visualization](#7-chain-visualization)
  - [8. WebSocket Proxy Injection](#8-websocket-proxy-injection)
  - [9. Subscription Management](#9-subscription-management)
  - [10. Security Hardening](#10-security-hardening)
- [CLI Design](#cli-design)
- [Implementation Patterns](#implementation-patterns)
- [Lessons Learned](#lessons-learned)

---

## The Problem

If you use AI coding tools (Claude Code, Cursor, Copilot) from a censored network:

1. **Proxy nodes get blocked.** Your current node works for 2 hours, then returns 403.
2. **WebSocket connections are killed.** GFW detects long-lived WebSocket and RSTs it every ~90 seconds.
3. **Docker can't share the host proxy.** Traffic from host and Docker fighting over one port causes intermittent failures.
4. **Different services need different exit IPs.** Claude API needs a US residential IP; GitHub works fine on any node.
5. **Your AI tool dies silently.** It just shows "connection error" — no retry, no fallback, no diagnosis.
6. **Manual recovery kills flow.** Every time you `Ctrl+C` to fix the proxy, you lose context and momentum.

The goal: **zero-touch network resilience**. The proxy breaks → the system detects → tries alternatives → reconnects — all while you keep coding.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│ Your Machine                                                     │
│                                                                   │
│  Terminal / IDE / AI Tool                                         │
│       │                                                           │
│       ▼                                                           │
│  mihomo A (127.0.0.1:17890) ──→ Proxy Nodes ──→ Internet         │
│       Host-only, config: ~/.mihomo/                               │
│                                                                   │
│  Docker Container                                                 │
│       │                                                           │
│       ▼                                                           │
│  mihomo B (0.0.0.0:27890)  ──→ Proxy Nodes ──→ Internet          │
│       LAN-accessible, config: ~/.mihomo-docker/                   │
│                                                                   │
│  Remote Server (via Tailscale/SSH)                                │
│       │                                                           │
│       ▼                                                           │
│  mihomo C (0.0.0.0:7890)   ──→ Proxy Nodes ──→ Internet          │
│       Different ISP, different network path                       │
│                                                                   │
│  ┌────────────┐  ┌───────────┐  ┌──────────────────┐            │
│  │  Watchdog   │  │ IDE Hook  │  │  State + Logs    │            │
│  │  (5 min)    │  │ (on-fail) │  │  (JSON + JSONL)  │            │
│  └────────────┘  └───────────┘  └──────────────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

**Key insight: one mihomo instance per network boundary.** Host and Docker share the same physical network but have different proxy requirements (`allow-lan`, port ranges, API binding). A remote server on a different ISP gives you a completely independent network path.

---

## Core Concepts

### 1. Multi-Instance Proxy Separation

**Problem:** Host and Docker competing for the same proxy port causes intermittent 502s and connection resets.

**Solution:** Run separate mihomo (Clash Meta) instances, each with its own:
- Config directory
- HTTP/SOCKS ports
- API port
- LaunchAgent/systemd unit

```
Instance A (Host):     port 17890, API 19090, allow-lan: false
Instance B (Docker):   port 27890, API 29090, allow-lan: true
Instance C (Remote):   port 7890,  API 9090,  allow-lan: true
```

Docker containers access Instance B via `host.docker.internal:27890`. The remote server is accessed via Tailscale IP.

**Why separate configs:** Each instance may need different proxy groups, routing rules, or node selections. For example, Instance A routes `claude.ai` through a residential proxy, while Instance B routes it through a different proxy group.

### 2. Multi-Lane Failover

**Problem:** When your primary proxy path dies, you need alternatives — and you need them fast.

**Solution:** Define an ordered list of "lanes" — independent network paths to reach the target. The CLI tries them in sequence until one works.

```
Lane Priority (for Claude API):
  1. reality    — Residential proxy (VLESS + Reality protocol)
  2. remote     — Remote server's mihomo via Tailscale
  3. letsvpn    — Commercial VPN (if running)
  4. tailscale  — Tailscale exit node → local mihomo → nodes
  5. mihomo     — Scan all proxy nodes for one that works
```

Each lane is a function that:
1. Tests the specific path (curl with `-x proxy` to the target URL)
2. Accepts HTTP status codes that prove connectivity (200, 400, 401, 404 are all "alive")
3. On success: writes the working proxy to a state file and returns 0
4. On failure: logs the attempt and returns 1

```bash
# Pattern for a lane function
try_lane_remote() {
    local code=$(curl -s --max-time 8 -x "$REMOTE_PROXY" \
        "https://api.anthropic.com/" -w "%{http_code}" -o /dev/null)
    if [[ "$code" =~ ^(200|400|401|404|405)$ ]]; then
        echo "remote" > /tmp/vpn_backup_type
        echo "$REMOTE_PROXY" > /tmp/vpn_claude_proxy
        return 0
    fi
    return 1
}
```

**Key design choice:** The lane order changes based on network mode (see next section). At home, residential proxy is first. On mobile hotspot, direct connection is first (no GFW on cellular in some regions).

**Lane memory:** After a successful failover, save the winning lane + network mode. Next time, try the remembered lane first before walking the full sequence. This turns a 30-second failover into a 3-second reconnect.

```bash
save_preferred_lane() {
    local lane_type="$1" proxy="$2" node="$3" network_mode="$4"
    echo "${lane_type}|${proxy}|${node}|${network_mode}" > "$STATE_DIR/preferred_lane"
}

load_preferred_lane() {
    cat "$STATE_DIR/preferred_lane" 2>/dev/null
}
```

### 3. Network Mode Detection

**Problem:** The best failover strategy depends on where you are — home WiFi, office network, mobile hotspot, or Ethernet.

**Solution:** Auto-detect the network environment and adapt lane order.

```bash
detect_network_mode() {
    # Check if on USB tethering (iPhone hotspot)
    if ifconfig en5 2>/dev/null | grep -q "inet 172.20.10"; then
        echo "hotspot"
        return
    fi

    # Check WiFi SSID
    local ssid=$(networksetup -getairportnetwork en0 | sed 's/^.*: //')
    case "$ssid" in
        *"office"*|*"corp"*)  echo "office" ;;
        *"home"*)             echo "home" ;;
        *)                    echo "unknown" ;;
    esac
}
```

Then map modes to lane orders:

```bash
get_lane_order() {
    case "$(detect_network_mode)" in
        home)    echo "reality remote letsvpn tailscale mihomo" ;;
        hotspot) echo "direct reality letsvpn remote mihomo" ;;
        office)  echo "reality remote letsvpn tailscale mihomo" ;;
        *)       echo "reality remote mihomo" ;;
    esac
}
```

**Why this matters in practice:** On office networks, all proxy protocol ports may be blocked — but Tailscale works because it tunnels over HTTPS. On cellular hotspot, direct connections sometimes work because mobile ISPs have lighter censorship.

### 4. The Watchdog Loop

**Problem:** Your proxy dies at 3 AM while a long training job is running. Nobody's there to fix it.

**Solution:** A lightweight watchdog that runs every 5 minutes via launchd (macOS) or systemd timer (Linux).

```
Watchdog Decision Tree:
  1. Is mihomo process alive and responding to API?
     No → restart mihomo
  2. Is Tailscale exit node pointing to an offline peer?
     Yes → disable exit node (prevents total network blackout)
  3. Can the proxy reach the internet?
     No → run backup chain
  4. Can we reach the AI API specifically?
     No → try switching to lower-latency nodes (top 3),
           then run backup chain if none work
  5. Can Docker's proxy reach the AI API?
     No → sync Docker's node to match host's working node,
           or independently fix Docker's proxy
  6. All checks pass → log "OK" and exit
```

**LaunchAgent (macOS):**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
    "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.vpn.watchdog</string>
    <key>ProgramArguments</key>
    <array>
        <string>/path/to/vpn</string>
        <string>watchdog</string>
        <string>quiet</string>
    </array>
    <key>StartInterval</key>
    <integer>300</integer>
    <key>StandardOutPath</key>
    <string>/tmp/vpn-watchdog.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/vpn-watchdog.log</string>
</dict>
</plist>
```

**Critical subtlety:** The watchdog should not restart your AI tool's daemon — only fix the network. Your tool reconnects on its own once the proxy is back. Restarting the daemon could kill an in-progress session.

### 5. IDE/Tool Hook Integration

**Problem:** The watchdog runs every 5 minutes, but a connection failure during an active coding session needs faster response.

**Solution:** Hook into your AI tool's event system. Many tools (Claude Code, etc.) support post-execution hooks that see tool output.

```bash
#!/bin/bash
# network-failover-hook.sh
# Triggered after every shell command your AI tool runs
# Detects network errors in output → runs backup in background

INPUT=$(cat)

# Only process shell/bash tool output
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // empty')
[ "$TOOL_NAME" != "Bash" ] && exit 0

TOOL_OUTPUT=$(echo "$INPUT" | jq -r '.tool_output // empty')
[ -z "$TOOL_OUTPUT" ] && exit 0

# Pattern match network errors
if echo "$TOOL_OUTPUT" | grep -qiE \
    '(502 Bad Gateway|503 Service|Connection refused|ETIMEDOUT|ECONNREFUSED|curl: \(7\)|curl: \(28\)|APIConnectionError)'; then

    # Debounce: don't re-trigger within 60 seconds
    LOCK="/tmp/vpn_failover_lock"
    if [ -f "$LOCK" ]; then
        AGE=$(( $(date +%s) - $(stat -f %m "$LOCK") ))
        [ "$AGE" -lt 60 ] && exit 0
    fi
    touch "$LOCK"

    # Background repair — don't block the AI tool
    (vpn backup > /tmp/vpn_failover.log 2>&1) &
fi
```

**The debounce is critical.** Without it, a cascade of failed requests triggers a cascade of backup attempts, each fighting for network resources.

### 6. State & Observability

Without state tracking, you're flying blind. The system maintains three layers:

**Layer 1: State file** (`vpn_state.json`)
```json
{
    "exit_ip": "203.0.113.42",
    "exit_country": "US",
    "node": "US-SJC-01",
    "proxy_type": "reality",
    "timestamp": "2024-01-15T14:30:00",
    "failover_count": 3,
    "last_failover": "2024-01-15T14:28:00"
}
```

**Layer 2: Event log** (`vpn_events.log`)
```
2024-01-15 14:28:00|WATCHDOG_WARN|proxy=up claude=down
2024-01-15 14:28:05|CLAUDE_FIX|started
2024-01-15 14:28:12|CLAUDE_FIX|success via=reality node=住宅Reality
2024-01-15 14:30:00|WATCHDOG_OK|proxy=up claude=up docker=up
```

**Layer 3: Diagnostic JSONL** (`vpn_diag-YYYY-MM-DD.jsonl`)
```json
{
    "ts": "2024-01-15T14:28:05",
    "kind": "diag",
    "trigger": "manual",
    "summary": "claude fix",
    "details": {
        "network_mode": "home",
        "wifi": "MyNetwork",
        "current_node": "JP-Tokyo-03",
        "probes": {
            "remote_api": "401",
            "mihomo_api": "000",
            "docker_api": "401"
        }
    }
}
```

**Log rotation:** Event log caps at ~8000 lines (tail the oldest). JSONL files auto-delete after 14 days.

**The `explain` command:** Reads the last diagnostic snapshot and outputs a human-readable explanation of what likely went wrong:

```
时间: 2024-01-15T14:28:05
网络模式: home
当前节点: JP-Tokyo-03

关键探测:
- remote API: 401  (reachable)
- mihomo API: 000  (timeout)
- Docker API: 401  (reachable)

结论: remote and Docker can reach the API, but host mihomo exit failed.
      Host should switch to remote lane instead of continuing with mihomo.
```

### 7. Chain Visualization

**Problem:** "The proxy isn't working" tells you nothing. Where exactly did it break?

**Solution:** Model the network as a chain and mark the break point.

```
Chain: DNS ✓ → Bare Net ✓ → mihomo ✓ → Proxy ✓ → Node [✗] → Exit → Target
```

```bash
show_chain() {
    local fail_step="$1"
    local steps=("DNS" "Bare Net" "mihomo" "Proxy" "Node" "Exit" "Target")
    local chain="" hit=false
    for s in "${steps[@]}"; do
        [ -n "$chain" ] && chain+=" → "
        if $hit; then
            chain+="$s"  # unknown state (after failure)
        elif [ "$s" = "$fail_step" ]; then
            chain+="[$s X]"  # failure point
            hit=true
        else
            chain+="$s OK"  # verified working
        fi
    done
    echo "Chain: $chain"
}
```

Each check function calls `show_chain` with the failure point when something goes wrong. This immediately tells you: "DNS works, bare internet works, mihomo is running, but the proxy node itself is returning errors."

### 8. WebSocket Proxy Injection

**Problem:** Many AI tools use WebSocket for real-time communication. Node.js WebSocket clients typically ignore `HTTP_PROXY` environment variables.

**Solution:** Monkey-patch Node.js `https.request` at startup to inject a proxy agent.

```javascript
// proxy-bootstrap.js
// Load via NODE_OPTIONS='-r /path/to/proxy-bootstrap.js'
const { HttpsProxyAgent } = require('https-proxy-agent');
const https = require('https');

const PROXY = process.env.HTTPS_PROXY || 'http://127.0.0.1:17890';
const agent = new HttpsProxyAgent(PROXY);
const origRequest = https.request;

https.request = function(options, callback) {
    if (typeof options === 'string') options = new URL(options);
    if (options instanceof URL) {
        options = {
            hostname: options.hostname,
            port: options.port || 443,
            path: options.pathname + options.search,
            method: 'GET',
            headers: {}
        };
    }
    if (!options.agent) options.agent = agent;
    return origRequest.call(this, options, callback);
};
```

**Critical:** Use `https-proxy-agent` v5.x (CommonJS). v7+ is ESM-only and can't be `require()`'d via `NODE_OPTIONS=-r`.

**How to inject:** Set `NODE_OPTIONS='-r /path/to/proxy-bootstrap.js'` in the environment where the AI tool's daemon starts.

### 9. Subscription Management

**Problem:** Proxy subscriptions deliver a config file with node definitions. After refreshing, your custom rules (routing, proxy groups) get wiped.

**Solution:** Post-process the subscription config with rule injection.

```bash
refresh_subscription() {
    local config_path="$1"

    # 1. Download fresh config
    curl -sL -H "User-Agent: clash.meta" "$SUBSCRIPTION_URL" > "$config_path"

    # 2. Adjust ports (subscription defaults to 7890)
    sed -i '' "s/^port: 7890/port: ${MY_PORT}/" "$config_path"
    sed -i '' "s/^socks-port: 7891/socks-port: ${MY_SOCKS_PORT}/" "$config_path"

    # 3. Set API binding
    sed -i '' "/^log-level:/a\\
external-controller: ${MY_API_BIND}" "$config_path"

    # 4. Inject routing rules (must come before default rules)
    sed -i '' "/^rules:/a\\
  - DOMAIN-SUFFIX,claude.ai,ResidentialProxy\\
  - DOMAIN-SUFFIX,vercel.com,DIRECT" "$config_path"

    # 5. Inject custom proxy nodes and groups
    inject_residential_proxy "$config_path"

    # 6. Restart
    killall mihomo; sleep 1
    mihomo -d "$(dirname "$config_path")" &
}
```

**Make the inject script idempotent:** Check for existing entries before inserting. Running it twice should not create duplicates.

### 10. Security Hardening

Four areas to protect:

**Credential isolation:** Never hardcode proxy credentials in the script. Store them in a separate file with `chmod 600`, and `source` it at runtime.

```bash
# ~/.config/proxy/credentials.conf (chmod 600)
PROXY_USER="user123"
PROXY_PASS="secret456"

# In your script
if [ -f "$CRED_FILE" ]; then
    source "$CRED_FILE"
fi
```

**Log masking:** All logs, temp files, and event records should mask credentials.

```bash
mask_proxy() {
    echo "$1" | sed 's|://[^:]*:[^@]*@|://***:***@|'
}

# Usage
log_event "FAILOVER" "proxy=$(mask_proxy "$working_proxy")"
```

**Python injection prevention:** When passing shell variables to inline Python, use `os.environ` instead of string interpolation.

```bash
# BAD — shell injection via variable content
python3 -c "print('$USER_INPUT')"

# GOOD — environment variable isolation
MY_VAR="$USER_INPUT" python3 -c "import os; print(os.environ['MY_VAR'])"
```

**Temp file permissions:** Files containing proxy addresses get `chmod 600`. Files containing only the proxy type (e.g., "mihomo") are safe at default permissions.

---

## CLI Design

A single entry point with subcommands. The default (no args) runs full diagnosis + repair.

```
vpn               Full diagnosis + repair + restart daemon
vpn doctor        Quick overview: default proxy, AI lane, Docker status
vpn mode          Show current proxy/lane/Docker/daemon routing
vpn claude        Show + fix AI tool connectivity specifically
vpn env           Output export commands for current shell

vpn check         Health check (read-only, no repairs)
vpn ip            Show exit IP and region
vpn audit         Audit system proxy settings + Chrome policy
vpn sub           Show subscription health (node count, whitelist)
vpn history       Last 14 days of diagnostic snapshots
vpn explain       Explain the last failure in plain language

vpn backup        Try all backup lanes
vpn refresh       Re-download subscription + inject rules
vpn whitelist     Auto-detect which regions work for your target
vpn on / off      Enable/disable system proxy settings
vpn probe         Test all backup lanes without switching

vpn watchdog      Lightweight check + auto-repair (for cron/launchd)
vpn watch [sec]   Continuous background monitoring (default: 300s)
vpn log [N]       Show last N event log entries
vpn setup         Print setup instructions for new users
vpn help          Show all commands
```

**Design principles:**
- **Read-only by default:** `check`, `ip`, `audit`, `probe` don't change anything
- **Repair commands are explicit:** `backup`, `refresh`, `fix` — you know what they'll do
- **JSON output:** Add `--json` flag to `mode`, `doctor`, `env` for scripting
- **Quiet mode:** `watchdog quiet` suppresses output (for cron)

---

## Implementation Patterns

### Pattern 1: Test with acceptable status codes

Don't just check for HTTP 200. An API endpoint that returns 401 (Unauthorized) or 404 proves the network path works — you just don't have valid credentials in your test request.

```bash
test_api_reachable() {
    local proxy="$1" url="$2" timeout="${3:-8}"
    local code=$(curl -s --max-time "$timeout" -x "$proxy" "$url" \
        -w "%{http_code}" -o /dev/null 2>/dev/null)
    [[ "$code" =~ ^(200|400|401|404|405)$ ]]
}
```

### Pattern 2: Region whitelist, not blacklist

Instead of maintaining a list of blocked regions, maintain a list of known-good regions. New/unknown regions default to "skip." This is safer — a new region you haven't tested won't accidentally get selected.

```bash
WHITELIST=("US" "CA" "SG" "TW" "JP" "KR")

is_whitelisted() {
    local node_name="$1"
    for region in "${WHITELIST[@]}"; do
        [[ "$node_name" == *"$region"* ]] && return 0
    done
    return 1
}
```

### Pattern 3: Timed diagnostics with diag_curl

Wrap every probe in a timing function that logs the result. This builds up a historical picture of what's slow vs. what's broken.

```bash
diag_curl() {
    local label="$1" proxy="$2" url="$3" timeout="${4:-8}"
    local start=$(date +%s%N)
    local code
    if [ -n "$proxy" ]; then
        code=$(curl -s --max-time "$timeout" -x "$proxy" "$url" \
            -w "%{http_code}" -o /dev/null 2>/dev/null)
    else
        code=$(curl -s --max-time "$timeout" "$url" \
            -w "%{http_code}" -o /dev/null 2>/dev/null)
    fi
    local elapsed=$(( ($(date +%s%N) - start) / 1000000 ))
    log "PROBE ${label} proxy=${proxy:-direct} code=${code:-000} time=${elapsed}ms"
    echo "$code"
}
```

### Pattern 4: Docker node sync

When the host proxy works but Docker's doesn't, sync Docker's mihomo to the same node before trying independent repair.

```bash
fix_docker_proxy() {
    # Try syncing host's working node to Docker first
    local host_node=$(get_current_node "$HOST_API")
    if [ -n "$host_node" ]; then
        switch_node "$DOCKER_API" "$host_node"
        sleep 2
        if test_docker_api; then
            return 0  # sync fixed it
        fi
    fi
    # Independent repair: try nodes until one works
    independent_fix "$DOCKER_API"
}
```

### Pattern 5: Network snapshot on failure

Before attempting any repair, capture the full network state. This is invaluable for debugging patterns that only happen at specific times or on specific networks.

```bash
log_network_snapshot() {
    log "=== NETWORK SNAPSHOT ==="
    log "WIFI ssid=$(get_wifi_ssid)"
    log "GATEWAY $(get_default_gateway)"
    log "DNS $(get_dns_servers)"
    log "TAILSCALE $(get_tailscale_status)"
    log "MIHOMO pid=$(pgrep -x mihomo) node=$(get_current_node)"
    log "BARE domestic=$(curl -s --max-time 5 https://domestic-site.com -w '%{http_code}' -o /dev/null)"
    log "BARE foreign=$(curl -s --max-time 5 https://www.google.com/generate_204 -w '%{http_code}' -o /dev/null)"
    log "=== END SNAPSHOT ==="
}
```

---

## Lessons Learned

These are real problems encountered over 3 months of daily use.

| Problem | Cause | Fix |
|---------|-------|-----|
| Docker 502 intermittent | Host and Docker sharing one proxy port | Separate mihomo instances per boundary |
| WebSocket dies every 90s | GFW detects and RSTs long-lived WebSocket | Proxy injection via NODE_OPTIONS monkey-patch |
| `require('https-proxy-agent')` fails | v7+ is ESM-only | Pin to v5.x (CommonJS) |
| Switching nodes during session crashes | mihomo cuts connections during switch | Never auto-switch in active sessions; only watchdog does it |
| Vercel deploy fails (SSL error) | Singapore node blocked by Vercel | Add `DOMAIN-SUFFIX,vercel.com,DIRECT` to rules |
| AI API returns 403 | Exit IP in banned region (HK, CN, RU) | Region whitelist + auto-switch on detection |
| All nodes fail on office WiFi | Office firewall blocks proxy protocol ports | Skip mihomo nodes, go straight to VPN/Tailscale lanes |
| Tailscale exit node → total blackout | Exit node peer went offline | Watchdog detects offline exit node, auto-disables |
| Chrome ignores system proxy | Chrome has its own proxy policy | `defaults write com.google.Chrome ProxyMode fixed_servers` |
| PAC URL hijacks proxy | Old PAC config left enabled | Audit detects and disables PAC |
| Config refresh wipes custom rules | Subscription overrides everything | Post-process injection (idempotent) |
| Credentials in logs | `mask_proxy()` missed edge cases | Mask at write-time, never at read-time |
| Python code injection | Shell variable directly in `python3 -c` | Use `os.environ` for all variable passing |

---

## Getting Started

1. **Install mihomo** (Clash Meta): the proxy core.
2. **Get a proxy subscription** (Trojan, VLESS, Shadowsocks, etc.).
3. **Start small:** Build `vpn check` (read-only health check) first.
4. **Add `vpn fix`:** Auto-repair the most common failure (node down → switch node).
5. **Add the watchdog:** LaunchAgent/cron runs `vpn watchdog` every 5 minutes.
6. **Add the IDE hook:** Catches failures in real-time during active sessions.
7. **Add lanes one at a time:** Each new backup path is a new lane function.
8. **Add observability:** State file + event log + diagnostic snapshots.

The script grows organically. Don't try to build all 3,500 lines on day one.

---

## License

MIT. Use it, adapt it, share it.

---

*Built by someone who got tired of typing `curl -x http://127.0.0.1:17890 https://api.anthropic.com/` fifty times a day.*
