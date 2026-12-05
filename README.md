<p align="center">
  <img src="assets/icon.svg" width="76" height="76" alt="Wi-Fi Improver logo">
</p>

<h1 align="center">Wi-Fi Improver</h1>

<p align="center">
  <strong>Sequential home Wi-Fi diagnostics, root-cause fixes, and verified Before vs. After benchmarks.</strong><br>
  No placebo tweaks. No new hardware. Works on any home network.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-0ea5e9?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/Runtime-PowerShell%20%2B%20Node.js%2018%2B-22c55e?style=flat-square" alt="Runtime">
  <img src="https://img.shields.io/badge/Dependencies-Zero-8b5cf6?style=flat-square" alt="Zero Dependencies">
  <img src="https://img.shields.io/badge/License-MIT-64748b?style=flat-square" alt="MIT License">
</p>

---

## Proof: Before vs. After ($0 Hardware Cost)

Results on a gigabit fiber home network (Wi-Fi 5 ISP gateway) after fixing RF channels, disabling Band Steering, and replacing a flaky router DNS relay:

| Device / Metric | Before | After | Improvement |
|---|---:|---:|---|
| **Mobile Wi-Fi Download** | 98.5 Mbps | **376 Mbps** | **3.8× faster (+282%)** |
| **Mobile Wi-Fi Upload** | 64.9 Mbps | **101 Mbps** | **+56% (line rate)** |
| **Mobile Download Loaded Latency** | 52.1 ms | **23.3 ms** | **-55% lag under load** |
| **Mobile Upload Loaded Latency** | 57.6 ms | **17.9 ms** | **-69% lag under load** |
| **Mobile Upload Jitter** | 213 ms | **22.2 ms** | **-90% jitter** |
| **Laptop Wi-Fi Link Rate** | 130 Mbps (2.4 GHz) | **325 Mbps (5 GHz)** | **2.5× link rate** |
| **Laptop Wi-Fi Download (Avg / Peak)** | 42 / 55 Mbps | **90 / 120 Mbps** | **2.1× faster** |
| **Laptop Average Latency** | 34 ms | **8 ms** | **-76% latency** |
| **Laptop Router Ping Max Spike (30 pkts)** | 65 ms | **30 ms** | **-54% spike** |
| **Desktop DNS Reliability (10 lookups)** | 9/10 (10% drop) | **10/10 (0% drop)** | **Zero DNS timeouts** |

### Visual Proof

#### Wi-Fi Speed & Loaded Latency (Cloudflare Speed Test)

<table>
  <tr>
    <th align="center">Before (Shared SSID + DFS Ch 60 + Router DNS)</th>
    <th align="center">After (Split 5 GHz SSID + Clean Ch 36 + 1.1.1.1 DNS)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/proof/speedtest-before.jpg" width="320" alt="Before speed test: 98.5 Mbps down, 64.9 Mbps up, 213 ms upload jitter"></td>
    <td align="center"><img src="assets/proof/speedtest-after.jpg" width="320" alt="After speed test: 376 Mbps down, 101 Mbps up, 22.2 ms upload jitter"></td>
  </tr>
</table>

#### Laptop Wi-Fi Summary (2.4 GHz → 5 GHz Ch 36)

<p align="center">
  <img src="assets/proof/laptop-stats-comparison.png" width="700" alt="Laptop Wi-Fi Before vs After stats table">
</p>

#### Laptop 30-Packet Ping to Router

<table>
  <tr>
    <th align="center">Before (Max 65 ms)</th>
    <th align="center">After (Max 30 ms)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/proof/ping-before.png" width="380" alt="Before router ping: 0% loss, min 1ms, max 65ms, avg 5ms"></td>
    <td align="center"><img src="assets/proof/ping-after.png" width="380" alt="After router ping: 0% loss, min 1ms, max 30ms, avg 5ms"></td>
  </tr>
</table>

---

## The Sequential Protocol

Running speed tests alongside pings skews idle latency. **Wi-Fi Improver** tests one layer at a time:

1. **Link & RF Congestion** - Active PHY mode, band, channel, width, packet errors, and nearby AP overlap (co-channel and adjacent-channel).
2. **Idle Latency & Stability** - Idle background traffic, 30-packet pings to the gateway and `1.1.1.1`, IPv6 state, and a 5-hop traceroute to separate Wi-Fi/LAN jitter from ISP routing.
3. **DNS Latency & Reliability** - Direct UDP queries to the router relay, `1.1.1.1`, and `8.8.8.8` to catch silent drops.
4. **Throughput & Bufferbloat** - Sequential downlink and uplink load with ICMP + HTTP RTT probes for loaded latency, RPM, and bufferbloat grade (`A+` to `F`).

### Root Causes Found

1. **5 GHz Auto-Channel + DFS**: `Auto` picked DFS Ch 60 (`52-64`) with **8 neighbor BSSIDs**, while non-DFS **Ch 36-48 had 0 APs**.
2. **Band Steering on a Shared SSID**: One SSID across 2.4/5 GHz pinned laptops to congested 2.4 GHz and left phones on weak 5 GHz (**45.9% retries**). Splitting the 5 GHz SSID stopped it.
3. **Flaky Router DNS Relay**: The gateway's 100-entry DNS relay dropped 10% of queries. Moving clients to `1.1.1.1` + `8.8.8.8` (with DoH) eliminated timeouts.

> Full numbers and details: [`results/case-study.md`](results/case-study.md) and [`docs/methodology.md`](docs/methodology.md).

---

## Quick Start

### Windows (Full 4-Step Benchmark)

Requires **Windows 10/11** (PowerShell) and optional **Node.js 18+** for Step 4:

```powershell
# Run full sequential benchmark and save baseline JSON
.\scripts\benchmark.ps1 -OutJson results\local-before.json

# Quick check (skip throughput load test)
.\scripts\benchmark.ps1 -SkipLoad
```

### Cross-Platform Throughput & Bufferbloat (Windows / macOS / Linux)

Zero npm dependencies - runs on **Node.js 18+**:

```bash
node scripts/netbench.mjs
node scripts/netbench.mjs --duration 12 --streams 6 --json
```

### Apply Fixes & Re-Measure

1. Follow [`docs/fix-playbook.md`](docs/fix-playbook.md).
2. Re-run the same benchmark:
   ```powershell
   .\scripts\benchmark.ps1 -OutJson results\local-after.json
   ```
3. Compare your before and after tables.

---

## Run It With an AI Agent

This entire workflow (diagnostics, RF analysis, router fixes, DNS changes, and verification) was run with AI coding agents. Copy the prompt in **[`docs/agent-prompt.md`](docs/agent-prompt.md)** into your AI coding agent to run it on your own network.

> **Router logins & AI guardrails:** Some hosted AI models refuse to access local gateway IPs (`192.168.x.x`, `10.x.x.x`) or handle router credentials. If yours refuses, open the router admin page yourself and paste screenshots of its Wireless Settings page instead - or use an open-source/local model. (If you ever paste a router password into a cloud chat, change it afterward.)

---

## Repository Structure

```text
scripts/
  benchmark.ps1       # Windows 4-step sequential diagnostic suite
  netbench.mjs        # Cross-platform Node.js throughput & bufferbloat bench
docs/
  methodology.md      # Sequential testing, RF math, DFS, Band Steering & bufferbloat
  fix-playbook.md     # Vendor-agnostic fixes and rollback commands
  agent-prompt.md     # Copy-paste AI agent prompt
results/
  case-study.md       # Sanitized before/after case study
```

---

## Privacy & License

Personal identifiers (SSIDs, passwords, MACs, hostnames, IPs, ISP details) are stripped. Local outputs (`results/local-*.json`, `dns-backup*.txt`) are gitignored.

Licensed under [MIT](LICENSE). Inspired by [Bruno Volpato's Wi-Fi diagnostic prompt](https://x.com/brunovolpato/status/2124706066516885709).
