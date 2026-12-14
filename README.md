# Cosmox Multi Account Manager (Windows x64)

> **One workspace for every AI account.** Run completely isolated **Muse**, **Hark**, OpenAI-compatible APIs, and local CLI agents side by side, with per-account HTTP CONNECT proxies, WebRTC/DNS anti-leak hardening, timezone spoofing, live quota tracking, and encrypted sync.

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-b03a13?style=flat-square)](https://cosmoxmultiaccountmanager.cosmoxorigin.com/)
[![License](https://img.shields.io/badge/License-Apache--2.0-1e1512?style=flat-square)](https://cosmoxmultiaccountmanager.cosmoxorigin.com/)
[![Visitors](https://visitor-badge.laobi.icu/badge?page_id=cosmoxorigin.cosmoxmultiaccountmanager&left_text=Visitors)](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager)

- **Official Website:** https://cosmoxmultiaccountmanager.cosmoxorigin.com/
- **Download Windows Trial:** [Cosmox Trial Setup for Windows x64 (WebView2 Bundled)](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/download/8.0.0.7/Cosmox-8.0.0.7-x64-Setup.exe)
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

All screenshots use demo accounts and sample conversations.

### 1. Account workspace

![Muse accounts in the sidebar with one account expanded](docs/screenshots/01-account-workspace.png)

Select an account in the sidebar to open its session. Expand its row to see timezone, plan usage, and cookie expiry.

### 2. Account health

![Account Health showing the status and available actions for six demo accounts](docs/screenshots/02-account-health.png)

Find accounts that need attention. Search by name, email, or tag, then filter by provider or sign-in status.

### 3. Group chat in Parallel mode

![Three members replying separately to the same newsletter question](docs/screenshots/03-group-chat.png)

One question gets three independent answers. Choose Recipients before sending to decide who receives it.

### 4. Review Flow

![A welcome message going through Initial Draft, Cross Review, and Final Summary](docs/screenshots/04-review-flow.png)

The first member writes a draft, the second reviews it, and the third produces the final version.

### 5. A2A Relay in dark mode

![A Design Desk member mentioning Field Notes for a follow-up](docs/screenshots/05-relay-dark.png)

A member asks @Field Notes to review the navigation. Max Hops limits how many times the task can be passed on.

### 6. Group members

![Edit Design Desk dialog with a group name and member checkboxes](docs/screenshots/06-group-members.png)

Rename a group or change who belongs to it from Edit Members.

### 7. Shared skills

![Shared Skills tab with the Plain-language edit skill enabled](docs/screenshots/07-shared-skills.png)

Save instructions that group members should reuse, like the Plain-language edit skill.

### 8. API and local CLI agents

![Configuration form for an external API or local command-line agent](docs/screenshots/08-api-cli-agents.png)

Set up an external API or local command-line member for group chats.

### 9. Backup and recovery

![Encrypted Backup File tab with email export and backup restore controls](docs/screenshots/09-backup-and-recovery.png)

Export the email list as CSV, or export an encrypted restorable backup.

### 10. Memory and performance

![Desktop Settings with Memory & Performance expanded](docs/screenshots/10-memory-and-performance.png)

Set how many account sessions stay ready and how long an idle session stays open.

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
| Size | `325,353,219` bytes (`310.3 MiB`) |
| Trial | 7-day full workspace evaluation; local data preserved after expiry |
| Direct Download | https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/download/8.0.0.7/Cosmox-8.0.0.7-x64-Setup.exe |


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

---

## Visitors & Growth

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=cosmoxorigin.cosmoxmultiaccountmanager&left_text=Total%20Visitors)

[![Star History Chart](https://api.star-history.com/svg?repos=cosmoxorigin/cosmoxmultiaccountmanager&type=Date)](https://star-history.com/#cosmoxorigin/cosmoxmultiaccountmanager&Date)
