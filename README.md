# Cosmox Multi Account Manager (Windows x64)

> **One workspace for every AI account.** Run completely isolated **Muse**, **Hark**, OpenAI-compatible APIs, and local CLI agents side by side with per-account HTTP CONNECT proxies, WebRTC/DNS anti-leak hardening, timezone spoofing, live quota tracking, and encrypted sync.

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-b03a13?style=flat-square)](https://cosmoxmultiaccountmanager.cosmoxorigin.com/)
[![Release](https://img.shields.io/badge/Trial%20Release-v1.0.6-e85d2a?style=flat-square)](https://cosmoxmultiaccountmanager.cosmoxorigin.com/downloads/Cosmox-Trial-1.0.6-x64-Setup.exe)
[![License](https://img.shields.io/badge/License-Apache--2.0-1e1512?style=flat-square)](https://cosmoxmultiaccountmanager.cosmoxorigin.com/)

- **Official Website:** https://cosmoxmultiaccountmanager.cosmoxorigin.com/
- **Download Windows Trial (v1.0.10):** [Cosmox-Trial-1.0.10-x64-Setup.exe (291.1 MiB, WebView2 Bundled)](https://cosmoxmultiaccountmanager.cosmoxorigin.com/downloads/Cosmox-Trial-1.0.10-x64-Setup.exe)
- **Full License / Support:** [Message on WhatsApp](https://wa.me/919027748599)

---

## Screenshots

### Isolated Profiles, Proxies & Live Quota Tracking
![Cosmox Multi Account Manager — Isolated Profiles Workspace](https://cosmoxmultiaccountmanager.cosmoxorigin.com/assets/screenshot-workspace.png)

### Multi-Agent Group Chat (`Review Flow` · Web + OpenAI API + Local CLI)
![Cosmox Multi Account Manager — Group Chat Orchestrator](https://cosmoxmultiaccountmanager.cosmoxorigin.com/assets/screenshot-group-chat.png)

### Obsidian Dark Mode
![Cosmox Multi Account Manager — Dark Mode Workspace](https://cosmoxmultiaccountmanager.cosmoxorigin.com/assets/screenshot-dark-mode.png)

---

## Why Cosmox?

Operating multiple AI accounts inside standard browser profiles causes cookie bleed, session logouts, mixed WebRTC/DNS fingerprints, and tedious tab switching. **Cosmox Multi Account Manager** isolates every account at the WebView2 container, network, and timezone layers—then unifies them inside one multi-agent command center.

---

## Key Features & Architecture

### 1. Isolated Multi-Account Sessions & Quota Control
- **Dedicated WebView2 Profiles:** Separate user-data directories, local storage, and cookie jars per account with instant keyboard switching.
- **Smart Quota Dashboard:** Live tracking of remaining plan/token quotas with one-click **Max Quota** switching and descending quota sort.
- **Cookie Portability:** Copy, import, and export session cookies per isolated container cleanly.

### 2. Anti-Leak & Network Fingerprint Hardening
- **Per-Account Proxy Binding:** Route each profile through an independent `HTTP CONNECT` proxy.
- **Remote DNS & QUIC Enforcement:** Configures Chromium `--host-resolver-rules` and `--disable-quic` to block local ISP DNS leaks.
- **WebRTC & Permission Guard:** Enforces `disable_non_proxied_udp` and blocks runtime geolocation/camera/mic leak vectors.
- **Timezone Spoofing Parity:** Matches IANA timezone (`Asia/Singapore`, `America/Los_Angeles`, etc.) across CDP and JavaScript `Intl`/`Date` APIs.
- **Same-Proxy Warm-Slot Eviction:** Automatically manages warm-slot eviction and jittered polling when multiple profiles share an upstream proxy.

### 3. Multi-Agent Group Chat & AI Orchestration
Collaborate across **Muse**, **Hark**, **OpenAI-compatible REST endpoints** (DeepSeek, OpenRouter, Ollama, custom vLLM), and **local CLI agents** (`claude`, `codex`, `gemini`) in one workspace:
- **Parallel Broadcast Mode:** Send one prompt to selected members or let `@auto` choose the highest-quota healthy account per channel.
- **Review Flow Pipeline:** Ordered sequential collaboration (`Initial Draft -> Cross Review -> Final Summary`) with automatic large-draft attachment spillover.
- **A2A Relay Mode:** Bounded (`1-3` hops) `@mention` handoffs between specialist agents with anti-loop tracking.
- **Shared Context & Skills:** Sync background context, role assignments, and prompt presets incrementally across bound sessions; pin round conclusions with one click.

### 4. End-to-End Encrypted Sync & Verified Updates
- **AES-GCM Encrypted Vault Sync:** Move profiles, cookies, and workspace state across Windows machines using **LAN QR Share**, encrypted **WebDAV**, or portable `.maam` files.
- **SHA-256 Verified Updater:** Built-in HTTPS manifest and direct installer verification.

---

## Windows x64 Installer & Integrity Verification

| Property | Value |
| --- | --- |
| Package | `Cosmox-Trial-1.0.6-x64-Setup.exe` |
| Version | `1.0.6` (7-day full workspace evaluation; local data preserved) |
| Size | `305,248,131` bytes (`291.1 MiB`, WebView2 Runtime included) |
| Direct Download | https://cosmoxmultiaccountmanager.cosmoxorigin.com/downloads/Cosmox-Trial-1.0.10-x64-Setup.exe |
| SHA-256 | `a32e22909abc99ff2350606ae457beccc61c7029f38aec71d34567db031d55f9` |

Verify downloaded installer hash on Windows before running:

```powershell
Get-FileHash .\Cosmox-Trial-1.0.6-x64-Setup.exe -Algorithm SHA256
```

```cmd
certutil -hashfile Cosmox-Trial-1.0.6-x64-Setup.exe SHA256
```

---

## Use Cases & Supported Stack

`multi-account AI manager` · `anti-detect AI workspace` · `Muse multi account` · `Hark account switcher` · `isolated WebView2 sessions` · `per-account HTTP proxy browser` · `WebRTC leak protection Windows` · `multi-LLM group chat` · `OpenAI API + local CLI orchestration` · `AES-GCM WebDAV profile sync`

---

## Links & Licensing

- **Website & Changelog:** https://cosmoxmultiaccountmanager.cosmoxorigin.com/
- **Full Version Upgrade:** https://wa.me/919027748599
- **Instagram:** https://www.instagram.com/akb_cosmos/
- **License:** Apache License 2.0
