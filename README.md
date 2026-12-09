# Cosmox Multi Account Manager (Windows x64)

> **One workspace for every AI account.** Run completely isolated **Muse**, **Hark**, OpenAI-compatible APIs, and local CLI agents side by side, with per-account HTTP CONNECT proxies, WebRTC/DNS anti-leak hardening, timezone spoofing, live quota tracking, and encrypted sync.

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-b03a13?style=flat-square)](https://cosmoxmultiaccountmanager.cosmoxorigin.com/)
[![License](https://img.shields.io/badge/License-Apache--2.0-1e1512?style=flat-square)](https://cosmoxmultiaccountmanager.cosmoxorigin.com/)

- **Official Website:** https://cosmoxmultiaccountmanager.cosmoxorigin.com/
- **Download Windows Trial:** [Cosmox Trial Setup for Windows x64 (WebView2 Bundled)](https://cosmoxmultiaccountmanager.cosmoxorigin.com/downloads/Cosmox-Trial-1.0.10-x64-Setup.exe)
- **Full License / Support:** [Message on WhatsApp](https://wa.me/919027748599)

---

## What it does

Running multiple AI accounts inside standard browser profiles causes cookie bleed, session logouts, mixed WebRTC/DNS fingerprints, and endless tab switching. **Cosmox Multi Account Manager** isolates every account at the WebView2 container, network, and timezone layers, then unifies them inside one multi-agent command center.

- **Isolated sessions:** every Muse and Hark account runs in its own WebView2 user-data directory. Zero cookie bleed, instant hot-switching.
- **One prompt, many agents:** broadcast to web sessions, OpenAI-compatible APIs, and local CLI agents (`claude`, `codex`, `gemini`) in a single Group Chat.
- **Stay undetected:** per-account proxies, remote DNS, WebRTC guard, and timezone matching keep sessions truly separate.
- **Never lose work:** encrypted vault sync moves profiles, cookies, and history across machines.

---

## Screenshots

### Isolated Profiles, Proxies & Live Quota Tracking

![Cosmox Multi Account Manager — Isolated Profiles Workspace](https://cosmoxmultiaccountmanager.cosmoxorigin.com/assets/screenshot-workspace.png)

### Multi-Agent Group Chat (`Review Flow` · Web + OpenAI API + Local CLI)

![Cosmox Multi Account Manager — Group Chat Orchestrator](https://cosmoxmultiaccountmanager.cosmoxorigin.com/assets/screenshot-group-chat.png)

### Obsidian Dark Mode

![Cosmox Multi Account Manager — Dark Mode Workspace](https://cosmoxmultiaccountmanager.cosmoxorigin.com/assets/screenshot-dark-mode.png)

---

## Key Features

### 1. Isolated Multi-Account Sessions & Quota Control

- **Dedicated WebView2 Profiles:** separate user-data directories, local storage, and cookie jars per account, with instant keyboard switching.
- **Smart Quota Dashboard:** live tracking of remaining plan/token quotas with one-click **Max Quota** switching and descending quota sort.
- **Cookie Portability:** copy, import, and export session cookies per isolated container cleanly.

### 2. Anti-Leak & Network Fingerprint Hardening

- **Per-Account Proxy Binding:** route each profile through an independent `HTTP CONNECT` proxy.
- **Remote DNS & QUIC Enforcement:** Chromium `--host-resolver-rules` and `--disable-quic` block local ISP DNS leaks.
- **WebRTC & Permission Guard:** enforces `disable_non_proxied_udp` and blocks runtime geolocation, camera, and mic leak vectors.
- **Timezone Spoofing Parity:** matches IANA timezone (`Asia/Singapore`, `America/Los_Angeles`, etc.) across CDP and JavaScript `Intl`/`Date` APIs.
- **Same-Proxy Warm-Slot Eviction:** automatically manages warm-slot eviction and jittered polling when multiple profiles share an upstream proxy.

### 3. Multi-Agent Group Chat & AI Orchestration

Collaborate across **Muse**, **Hark**, **OpenAI-compatible REST endpoints** (DeepSeek, OpenRouter, Ollama, custom vLLM), and **local CLI agents** (`claude`, `codex`, `gemini`) in one workspace:

- **Parallel Broadcast Mode:** send one prompt to selected members, or let `@auto` choose the highest-quota healthy account per channel.
- **Review Flow Pipeline:** ordered sequential collaboration (`Initial Draft -> Cross Review -> Final Summary`) with automatic large-draft attachment spillover.
- **A2A Relay Mode:** bounded (`1-3` hops) `@mention` handoffs between specialist agents with anti-loop tracking.
- **Shared Context & Skills:** sync background context, role assignments, and prompt presets incrementally across bound sessions; pin round conclusions with one click.

### 4. End-to-End Encrypted Sync & Verified Updates

- **AES-GCM Encrypted Vault Sync:** move profiles, cookies, and workspace state across Windows machines using **LAN QR Share**, encrypted **WebDAV**, or portable `.maam` files.
- **SHA-256 Verified Updater:** built-in HTTPS manifest and direct installer verification.

---

## Download & Verify

| Property | Value |
| --- | --- |
| Package | Windows x64 Setup, WebView2 Runtime included |
| Size | `305,248,131` bytes (`291.1 MiB`) |
| Trial | 7-day full workspace evaluation; local data preserved after expiry |
| Direct Download | https://cosmoxmultiaccountmanager.cosmoxorigin.com/downloads/Cosmox-Trial-1.0.10-x64-Setup.exe |
| SHA-256 | `a32e22909abc99ff2350606ae457beccc61c7029f38aec71d34567db031d55f9` |

Verify the downloaded installer hash on Windows before running:

```powershell
Get-FileHash .\Cosmox-Trial-*-x64-Setup.exe -Algorithm SHA256
```

```cmd
certutil -hashfile Cosmox-Trial-*-x64-Setup.exe SHA256
```

The hash must match the SHA-256 above.

---

## Trial & Full Version

- **Trial (7 days):** the complete workspace, no registration needed. When the trial ends, access locks cleanly without wiping your profiles, proxies, cookies, or Group Chat logs.
- **Full version:** unlock via WhatsApp ([wa.me/919027748599](https://wa.me/919027748599)). All saved profiles, groups, and history stay intact.

---

## System Requirements

- Windows 10 / 11, 64-bit
- WebView2 Runtime (bundled with the installer)
- Internet connection for account sessions and sync

---

## Use Cases & Supported Stack

`multi-account AI manager` · `anti-detect AI workspace` · `Muse multi account` · `Hark account switcher` · `isolated WebView2 sessions` · `per-account HTTP proxy browser` · `WebRTC leak protection Windows` · `multi-LLM group chat` · `OpenAI API + local CLI orchestration` · `AES-GCM WebDAV profile sync`

---

## Links & Licensing

- **Website:** https://cosmoxmultiaccountmanager.cosmoxorigin.com/
- **Full Version Upgrade:** https://wa.me/919027748599
- **Instagram:** https://www.instagram.com/akb_cosmos/
- **License:** Apache License 2.0
