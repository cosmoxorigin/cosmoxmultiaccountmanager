# Cosmox Multi Account Manager for Windows and Android

**Manage multiple AI accounts, compare model responses and organize team assignments in one Windows app.** Cosmox keeps separate WebView2 profiles for work and personal sessions. Open ChatGPT, Gemini, Muse or Hark from the sidebar, or add Claude, DeepSeek and other HTTPS sites with a preset.

[![Download Windows x64](https://img.shields.io/badge/Download_Windows_x64-v9.0.0.49-c2410c?style=for-the-badge&logo=github)](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/download/v9.0.0.49/Cosmox-9.0.0.49-x64-Setup.exe)
[![Download Android ARM64](https://img.shields.io/badge/Download_Android_APK-v9.0.0.49-059669?style=for-the-badge&logo=android)](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/download/v9.0.0.49/Cosmox-9.0.0.49-arm64.apk)
[![Latest GitHub release](https://img.shields.io/github/v/release/cosmoxorigin/cosmoxmultiaccountmanager?label=Latest&style=for-the-badge)](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/latest)

**Windows 10 / 11 x64** · **7-day trial** · **WebView2 bootstrapper included** · [Check the installer checksum](#windows-updates)

[Supported AI websites](#supported-ai-websites) · [First account](#get-started) · [Quota dashboard](#accounts-and-quotas) · [Group chat](#ai-tools-and-group-chat) · [Company](#company-workspace) · [Automation](#automation-and-monitoring) · [Notes](#global-notebook) · [Backup](#backup-and-recovery)

![Cosmox Multi Account Manager Windows workspace with isolated AI profiles, proxy zones and quota tracking](docs/screenshots/v9032/workspace-preview.png)

*Clean sample-data workspace preview — separate WebView2 profiles, per-account proxy/time zone badges and live quota tracking.*

![First launch in Cosmox with the Add Muse account button](docs/screenshots/v908/welcome.png)

## First account walkthrough

1. Choose **Muse** on the left and select **+ Add Muse account**. Give the profile a recognizable name and sign in on the provider page.
2. Add another profile for a different project. Use **Search accounts** to find it by name.
3. Select **Hide** to give the website more space. Click the account name at the top to switch profiles, or **Web · Active** to inspect the connection.

The new screenshots use sample accounts in a desktop UI preview. Click any image for the full view.

| Account list | Search and switch |
| --- | --- |
| ![Muse workspace with named profiles](docs/screenshots/v908/home.png) | ![Searchable profile switcher in compact mode](docs/screenshots/v908/switch.png) |
| **Connection details** | **Tools menu** |
| ![Session status and connection checks](docs/screenshots/v908/connection.png) | ![Gear menu for workspace tools](docs/screenshots/v908/menu.png) |

## Android mobile UI preview

| Home (Light) | Home (Dark) |
| :---: | :---: |
| <img src="docs/screenshots/v9039/mobile-home-light.png" width="250" alt="Cosmox Android Home screen in Light mode with rounded account cards, quota bar and Drive Sync status"> | <img src="docs/screenshots/v9039/mobile-home-dark.png" width="250" alt="Cosmox Android Home screen in Dark mode with rounded account cards, quota bar and Drive Sync status"> |
| **Accounts (Light)** | **Accounts (Dark)** |
| <img src="docs/screenshots/v9039/mobile-accounts-light.png" width="250" alt="Cosmox Android Accounts tab in Light mode with grouped provider cards, squircle avatars and Light badge"> | <img src="docs/screenshots/v9039/mobile-accounts-dark.png" width="250" alt="Cosmox Android Accounts tab in Dark mode with grouped provider cards, squircle avatars and Light badge"> |

## [What’s new in v9.0.0.49](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/tag/v9.0.0.49)

### Desktop sidebar toggle & layout sync fixes (Windows)
- **Reliable Hide / Show Sidebar & `Ctrl+B`**: `set_sidebar_collapsed` now bypasses the global `busy` lock so slow background commands never freeze the sidebar toggle button.
- **Instant native WebView2 bounds sync**: Updates `desktop_left_pane_width` and `desktop_top_offset` immediately on startup and toggle (`0 / 44` when collapsed, `sidebar_width + 68 / 0` when expanded) and re-applies bounds even when state matches, preventing stale overlay offsets.
- **Live state read & immediate render**: `#toggle-sidebar-btn` reads the live `snapshot.settings.sidebarCollapsed` value, clears pending pointer guards before rendering, and pushes immediate backend pane width sync.

### Performance, modularization & stability audit (Windows + Android)
- **Modular codebase & faster builds**: Split monolithic Rust `session_manager.rs` into 12 cohesive submodules and extracted 11 frontend UI modules; added direct Lucide imports and incremental TypeScript checks for faster builds.
- **Cross-platform reliability fixes**: Fixed Android API 28 biometric dialog crash, hardened ProGuard keep rules (`MuseAlertWorker` and `AndroidClipboardBridge`), fixed macOS build warnings, and restored missing mobile ACL permissions.
- **Google Drive backup hardening**: Deduplicated manual backup listings and pruning by file ID, handled `404` skips and mid-loop `401` token refresh, and made credential imports Windows-safe with poisoned-mutex recovery.
- **Frontend polish & media safety**: Fixed collapsed sidebar Org Grid / Notebook rendering, null-safe download MIME handling, blob URL deduplication & PDF LRU refresh, markdown mention link parsing, and Escape guards for dialogs.
- **Android mobile UI upgrades**: Refined Home, Accounts, and More layouts with Home edit options, reduced sidebar flicker during quota refreshes, and preserved Android drawer scroll and Windows pinned tools.

### Previous changes in v9.0.0.47

### Connector OAuth fixes (Windows + Android)
- **No premature Chrome auto-close**: Already-authenticated accounts (Muse and all other providers) no longer auto-close the isolated Chrome window mid-OAuth based on an existing tab title. Finish sign-in and allow access in Chrome, then click **Finish & Sync** (or close Chrome).
- **Nested popups & `l.meta.ai` link shims**: Windows popup windows now handle nested `window.open(...)` OAuth flows (routing Google Sign-In cleanly to isolated Chrome), and `l.meta.ai` link shims unwrap before checking connector/Google rules so connectors never leak to the default system browser.
- **Multi-hop OAuth & full domain/path parity**: Upgraded Windows `same_tab_oauth_nav` to track up to 8 host families (10-min TTL), matched Android connector/SSO domains (`auth0.com`, `okta.com`, `workos.com`, `clerk.com`, `composio.dev`, `nango.dev`, etc.), fixed doc/blog URL exclusions (`/wiki`, `/docs`, `/blog`, `/help`), and bumped Chrome `lockfile` wait to `6.0s` on **Finish & Sync**.
- **Android mid-OAuth redirects**: Kept `activeOAuthFamilies` alive across intermediate provider/callback/oauth redirects.

### Mobile WebView clipboard fixes (Android)
- **Write-only JS Clipboard Bridge (`__maamAndroidClipboard`)**: Added a user-activation-gated, write-only bridge fallback for `navigator.clipboard.writeText`, `navigator.clipboard.write` (`text/plain`), and `document.execCommand('copy')` (500K char cap, **no `readText` exposed** to websites).
- **ActionMode Copy & toolbar Paste fixes**: Fixed silently dropped floating-toolbar **Copy** taps on Android OEMs (Samsung/Xiaomi/OnePlus), upgraded **Paste** with `KEYCODE_PASTE` plus safe user-initiated insertion for `<input>`, `<textarea>`, `email`/`number`, and `contenteditable` editors, and added `selectAll` fallback.

### Previous changes in v9.0.0.40

### Backup and restore
- Restored organization groups survive replayed deletion records from before the restore. Newer deletions still apply when deletion sync is enabled.
- Skipping an account also excludes shared chats and organization groups involving that account. Partial restores preserve local account order.
- Sync checks the 200-group limit after processing deletions. A replacement can fit without displacing another group.

### Muse approvals
- New Muse accounts imported on desktop start in **Ask me**. Review tool access in Account settings before enabling background publishing. Existing accounts keep their local approval settings.

### Android
- Larger touch targets for account status filters. The restore preview explains which shared records are excluded and how Muse approvals work.

### Previous changes in v9.0.0.39

- **Mobile Home & Accounts UI redesign (Android)** — Separated `18px` rounded account cards, squircle avatars, crisp active left indicators, dark/light-tuned `Light` & mode pill badges, compact section reorder arrows & `+` controls, unified pill tags, single top-right `+` quick menu (removed duplicate bottom FAB), and direct **Sidebar & visible sites** link inside **App Settings**.
- **Security & reliability audit fixes (Windows + Android + Rust)** — Expanded Windows DPAPI credential protection to cover sync passphrases, bridge/MCP tokens, and bot secrets; enforced `0o600` file permissions on Unix/Android; auto-backed up corrupt `accounts.json`; eliminated `google_drive.rs` lock poisoning; added `AbortOnDrop` OAuth listener cleanup; preserved existing Drive/sync sessions and passphrases on cancel or failed verify; enforced `schema_version` on relay decrypt; and tightened `download_and_install_update` origin guard.
- **Android WebView, downloads & sync hardening** — Tightened `oauthHostFamily` multi-tenant suffixes and added WorkOS/AuthKit/Stytch/Kinde/B2C/Duo/OneLogin/Ping SSO support; added canonical `Download/` containment and authority allowlist for file open/share/delete/preview; capped `data:` downloads at `64 MiB`; added dedicated `IMPORTANCE_LOW` Drive background sync channel; fixed Bulk Unlock Vault PIN gate, Download filter/preview race guards, and added **Drive Ready** indicator when Drive is connected in manual mode.

### Previous changes in v9.0.0.38

- **10 new cross-platform features (Windows + Android)** — Cross-provider Best Quota auto-picker, 48h Cookie Expiry alerts & badges, E2EE Per-Account Vault Notes, Bulk Account Actions, Dynamic Prompt Variables (`{{var}}` / `{{var|default}}`), Connected Devices list, Optional Sync Deletions toggle, 14-site Custom Site Presets Store, Per-Account Lock (biometric / PIN), and Unified In-App Downloads & Media Manager.
- **3 Android-native power features** — In-WebView Prompt Injector (`⚡`) & Save-to-Notes (`+Note`), Home Screen direct account & top-4 dynamic shortcuts, and WorkManager background Drive sync.
- **Windows WebView2 CDP timeout, Sync & Android Updater fixes** — Fixed `Timed out calling Windows WebView2 CDP API` via deferred hide + native COM fallbacks, fixed desktop status chip overlap, added live Drive backup progress, delivered 14 EXE ↔ Android sync hardening fixes (64 MiB Drive Live Sync, bidirectional labels/pins/hidden sidebar sites), and fixed Android versionCode (`9000043`) to eliminate post-update nagging.

### Previous changes in v9.0.0.36

- **Backup password persistence fixed (Windows + Android)** — Saving a `.maam` backup, backing up to Google Drive, merging cloud sync, or saving Auto-Sync now persists your E2EE password cleanly across reopens, tab switches, and Drive restores.
- **Zoom-safe responsive dialogs (80%–150% zoom)** — Replaced `100vw`/`100dvh` modal sizing with `%`-based zoom-safe layouts so App Settings, Encrypted Sync, Proxy Pools, Customize Filter Tabs, and Update dialogs never clip at the right edge; added 3-column Sync tabs, sticky Home filter `⚙`, and feature-rich **Share Cosmox** links.
- **Updater reliability (Android 13–16 + Windows)** — API 33+ `GET_SIGNING_CERTIFICATES` APK verification, 3-attempt HTTP `Range` resume/retry for APK downloads, `.sha256` sidecar checksum fallback, clean formatted release notes, and Android Retry / Check again controls.

### Previous changes in v9.0.0.35

- **Gemini image & document downloads (Windows + Android)** — Added Google media/export hosts (`googleusercontent.com`, `usercontent.google.com`, `docs/sheets/slides/drive.google.com`), safe `data:` downloads, Google `gg-dl` / `docs/export` filename parsing & truncation, Android cross-host redirect cookies, revoked-blob grace cache, and in-WebView authenticated `fetch()` fallback.
- **PC ↔ Android Google Drive Add-on Merge & Auto-Backup** — Full-vault pushes merge remote accounts before uploading so devices never overwrite each other, with 1-tap Auto-Backup toggle, `Cosmox-*.maam` fallback sync, and floating toast feedback on **Test connection** and sync actions.
- **Android ARM64 companion app (v9.0.0.35)** — Isolated per-account Chromium profiles, in-app Gemini & OAuth connectors, auto-`https://` Custom Isolated Sites with direct `+ Account`, redesigned Notifications UI + Android 13–16 push channel, unified **Show / Hide Sites** across Sidebar/Home/Accounts, and responsive dialogs.

### Previous changes in v9.0.0.34

- **WebView2 CDP timeout fix** — Upgraded Windows WebView2 CDP API calls to a 2-attempt `6s + 9s` retry to eliminate false startup/switch timeout warnings.
- **Muse connector OAuth & login fixes** — Added `threads.net` / `threads.com` allowed hosts, kept GitHub & Microsoft OAuth in-app for Muse, unwrapped `l.meta.ai` link shims to external Google OAuth, preserved `window.opener` with a 10-minute same-tab OAuth grace window, and preserved active signed-in Muse pages across Google 2SV.
- **Windows popup profile, locale & geo parity** — OAuth popups inherit parent timezone and CDP configuration (`ResolvedPopupEnv`), external Chrome auth passes `--lang=`, CDP `userAgentMetadata` is populated consistently, and proxy geo lookup adds an `ipwho.is` fallback.

### Previous changes in v9.0.0.33

- **Redesigned sidebar & no-jump selection** — Active account stays in place on click; policy/status badges sit cleanly below the account name; single-row status strip and color-coded quota pills.
- **WebView2 speed, theme & memory upgrades** — Dark/light native background color and `PreferredColorScheme` eliminate white flashes; hidden warm WebViews trim RAM (`SetMemoryUsageTargetLevel(LOW)`) while keeping background approvals active; coalesced resize layout, status-bar/swipe-nav hardening, and 8s stalled **Retry** auto-reveal.
- **Group Chat reliability & stop controls** — Protocol `WaitingApproval` waits and resumes Review, Commander, and A2A Relay pipelines cleanly; unified round **Stop** and cancel-on-clear/delete; safe 120-message trimming; large text/code attachments (`> 4000` chars) upload cleanly; commander cleanup and relay UI stability fixes.
- **Google Drive backup overhaul** — Embedded Desktop OAuth, DPAPI-encrypted persistent session with silent `refresh_token` auto-refresh, concurrent OAuth callback with auto-focus, clear Google API errors, up to 10 recent backups with per-backup **Delete**, and 1-click OAuth JSON import fallback.
- **Single-instance tray lock & sleeping Muse approvals** — Relaunching focuses the running tray instance; sleeping background Muse approval cards match `Full Social Access` reliably.

### Previous changes in v9.0.0.32

- **Verified Muse connector cards (`Full Social Access`)** — Supports structured `facebook_cli` (`pages.posts.write`), `threads` (`content.post`), `instagram` (`content.publish`), and `pinterest` (`pins.write`) approval cards across both WebView and Protocol paths, plus `Exact post text`, `Pin description`, `Thread text`, `Tweet text`, and `Video description` disclosure labels.
- **Hardened safety boundaries** — **Standard**, **Custom**, and **Auto Publish** stay strict. Blocks English paid-ad phrases (`create/run/launch/publish/edit/pause/resume a new ad(s)`, `promote post`, `paid promotion`, `ad campaign/set/account/spend`), `change/update/reset email/password`, `delete/remove comment/reply`, `pages.delete`, `delete page`, and expanded billing/auth/webhook connector segments while allowing organic `delete page post` under **Full Social Access**.
- **Protocol hardening & diagnostics** — Extracts structured `host`/`method`/`policy`/`action` and `display.fields`/`rows`/`details` metadata, respects `input_mode`/`input_placeholder`/`requires_input`/`input_fields`, preserves server option labels, enforces `input-field`/`too-long`/`approval_id` guards on fallback paths, rejects broad-scope fallback `allow`, and retries transient lock contention.
- **Single-click sidebar fix** — Prevents background state refreshes and focus unread-clearing from replacing the sidebar DOM mid-click so `Tags`, `Pin`, `Account details`, `Alerts`, and `Prompts` respond on the first click.
- **Silent in-app Windows updates** — Launches the SHA-256 and RSA-3072 verified installer directly (`/S /UPDATE /R`) under a `FILE_SHARE_READ` lock so in-app updates avoid the Windows Attachment Manager popup. Manual browser downloads may still show **Unknown Publisher** without Authenticode.

### Previous changes in v9.0.0.26

- **Hybrid Muse approvals** — **Standard**, **Custom**, and **Auto Publish** stay strict. **Full Social Access** accepts normal organic post captions (including `also`, `then`, `ad`, `ads`, `edit`, `send`, `https:`, `|`, `;`, `comment`, `reply`), expanded social scopes, common social verbs (`create`, `edit`, `update`, `draft`, `save`, `delete`, `share`, `upload`), and `permission`/`upload` metadata hints. Paid ads/spend, billing, credentials, auth, and account/page deletion remain hard-blocked across both Protocol and WebView checks.
- **Exact poll diagnostics** — WebSocket handshake HTTP status codes (`429`, `503`, `403`, etc.) are extracted instead of collapsing into generic `HTTP error`, and `Protocol · review` rows show redacted hold reasons (`Held: ...`) in **Approval history**.
- **Full verb+object safety checks** — Account and page deletion checks now evaluate the full action phrase in both Protocol and WebView paths.

### Previous changes in v9.0.0.25

- **Muse approvals** — A null placeholder no longer hides a pending list elsewhere in the response. Requests with invalid or conflicting status fields are skipped.
- **Approval history** — The panel stays open and keeps your scroll position when a background check recovers.
- **Google Drive** — A temporary network failure while reopening backups keeps your connection available. Select **Refresh** to retry. A failed list request no longer shows an empty backup history.
- **Account settings** — If the permission saves but a later step fails, the editor keeps the saved permission visible.

### Muse approval settings

Open an existing Muse profile on Windows and go to **Account settings → Account → Tool approvals**. Choose one mode and select **Save**. The summary shows your saved setting while you try another option.

| Mode | What Muse can do automatically |
| --- | --- |
| Default | Follow the global setting shown in the editor. |
| Ask me | Wait for your review on new requests. |
| Standard | Read and search when the request is recognized. |
| Smart Allow All | Also download files and publish individual posts. |
| Auto Publish | Also approve recognized publishing and scheduling permissions. Combined edit and delete permissions still need review. |
| Full Social Access | Also approve combined permissions that let Muse **edit drafts and delete posts**. Switching to this mode requires confirmation. |
| Custom | Use the routine actions you select. |

### Background publishing in Muse

Keep Cosmox Multi Account Manager running or minimized to the tray and keep the account signed in. Auto Publish and Full Social Access work in the background even when global automation is off. Choose **Ask me** and save to stop new automatic approvals. Revoke existing permissions in Muse.

**Approval history** groups repeated failures, shows the next scheduled check when available and reports when background checks resume. Before retrying a rejected decision, the app checks the current account permissions again.

The app recognizes supported request formats for Facebook Pages, Threads, Instagram, LinkedIn, X, TikTok, YouTube, Pinterest, Bluesky, Mastodon and Reddit. Approval does not guarantee that the platform publishes a post. Check **Approval history** and the destination platform for the outcome.

### Profile time zones

Fixed the date formatting fallback for embedded pages. For a fixed time zone, open **Fingerprint**, disable automatic time zone selection from IP and select a zone such as `America/Los_Angeles`. The setting applies to the embedded browser. Remote tasks can use a separate time zone.

### Previous changes in v9.0.0.17

Smart Allow All introduced individual Muse post approvals, clearer account status and duplicate request checks.

### Previous changes in v9.0.0.16

- Manage fingerprint settings per account. Turning off the profile or blocking location clears saved manual coordinates. IP-based location stays blocked if the lookup or WebView override fails.
- Restoring a new account starts with location blocked. Existing accounts keep their local location permissions. A fingerprint or timezone change refreshes the active account view even when no cookies are imported.
- The app saves account changes before applying them and warns if it cannot save session details afterward.

> [!WARNING]
> **Choose one local backup per restore.** Switching files can leave the previous preview active. To change files or recover from a read error, close the sync dialog and reopen it. Select one file, wait for it to load and check the preview before confirming. Use files up to 64 MiB.

If an automatic download times out, open **Check for updates** and retry manually. After restarting the app, reconnect the same Google account to see your Drive backups.

[Backup and restore instructions](#backup-and-recovery)

## Group chat

### Find signed-out group members

Open **Groups** and edit a group. The editor lists each signed-out member by provider and account name. Expand **Unavailable accounts** to check other profiles with expired sessions, unconfirmed sign-ins or page errors.

To keep a member, sign back in from the account sidebar and reopen the editor. To continue without them, choose **Remove from group** and **Save**. This keeps the account in Cosmox. At least one member must remain.

![Group editor with two signed-out Muse profiles, Research and Review, and separate removal buttons](docs/screenshots/v909/group-status.png)

Version 9.0.0.9 fixed a Groups display error when a CLI agent has arguments stored as text.

### Compact toolbar and dialogs

- Search accounts from the compact toolbar and see which profile is selected.
- View connection details with the sidebar hidden. This fixes the blank grey overlay.
- Review your edition, copy your machine ID and confirm before deactivating a license.
- Use updated dialogs with clearer focus indicators and wrapping actions on smaller windows.

### Settings and licensing

Open the gear menu, then choose **Settings** for zoom, downloads and shortcuts. Choose **About → Manage license** to review your edition or replace a key.

| Desktop settings | Encrypted sync |
| --- | --- |
| ![General settings and zoom controls](docs/screenshots/v908/settings.png) | ![Encrypted sync and backup options](docs/screenshots/v908/sync.png) |
| **About Cosmox** | **License and edition** |
| ![Version, edition and support links](docs/screenshots/v908/about.png) | ![Demo license details and key entry](docs/screenshots/v908/license.png) |

## What you can do

| If you want to… | Start here |
| --- | --- |
| **Separate client and personal logins** | Give each account its own profile, name, tags and optional network settings. |
| **Find an available account** | Check sign-in status and reported quotas, then use Smart Switch to open a suitable profile. |
| **Compare answers to one prompt** | Use Group Chat with compatible accounts and agents. Choose parallel answers, a review sequence or a handoff. |
| **Track a project** | Link accounts to team roles, assign tasks, follow deadlines and save drafts in the Global Notebook. |
| **Run batches of jobs** | Connect API or local workers, preview routes and monitor the queue in AI Hub. |

![Cosmox AI Hub on Windows showing the recommended account, team deadlines and provider health](docs/screenshots/v9/dashboard.png)

## Supported AI websites

### Built-in sidebar entries

Choose one of these nine entries and select **+ Add**. The links below are the entry addresses configured in Cosmox v9.0.0.26.

| Sidebar entry | Website | Where it opens |
| --- | --- | --- |
| **ChatGPT** | [chatgpt.com](https://chatgpt.com/) | Main ChatGPT workspace |
| **Gemini** | [gemini.google.com/app](https://gemini.google.com/app) | Google Gemini web workspace |
| **Muse** | [muse.ai](https://muse.ai/) | Muse workspace |
| **Hark** | [app.hark.com](https://app.hark.com/) | Hark web app |
| **Instinct** | [app.instinct.com](https://app.instinct.com/) | Instinct web app |
| **Grok Bot** | [x.com/i/chat](https://x.com/i/chat) | Chat on X. For grok.com, use the Grok preset below. |
| **Cue** | [cue.im](https://cue.im/) | Cue desktop sign-in flow |
| **Xiaodou** | [doubao.com](https://www.doubao.com/) | Doubao web app |
| **Dot** | [chatgpt.com/dots](https://chatgpt.com/dots) | Separate shortcut to the Dots page on ChatGPT |

### Custom AI site presets

Use the **+** button in the platform rail to open **Custom isolated sites**. Choose a preset to fill in the entry URL and related sign-in domains.

| Preset | Entry URL | Preset | Entry URL |
| --- | --- | --- | --- |
| **Claude** | [claude.ai](https://claude.ai/) | **Gemini** | [gemini.google.com](https://gemini.google.com/) |
| **DeepSeek** | [chat.deepseek.com](https://chat.deepseek.com/) | **Kimi** | [kimi.moonshot.cn](https://kimi.moonshot.cn/) |
| **Grok** | [grok.com](https://grok.com/) | **ChatGPT** | [chatgpt.com](https://chatgpt.com/) |

**Optional custom profile.** Gemini is already in the sidebar. To configure a separate custom entry, select **Gemini**, review the Google sign-in domain, then choose **+ Add custom site**. Select the new site in the rail and create a profile for each account you want to use.

![Adding Google Gemini through the custom AI website presets in Cosmox](docs/screenshots/v9/custom-sites.png)

> **Can I add another website?** Enter its name and HTTPS address, plus any sign-in domains the site requires. Some sites restrict embedded browsers or require separate access. A site preset opens a browser profile. Quota tracking, direct chat, group chat and automated jobs each require provider-specific support. ChatGPT appears in both lists.

## Get started

1. **Install.** [Download the Windows installer](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/latest) and choose the x64 Setup EXE under **Assets**. The installer has a detached RSA signature. Windows may display Unknown Publisher because it lacks Authenticode. [Verify its SHA-256](#windows-updates) before opening it.
2. **Choose a site.** Select a built-in provider or add a custom site. Click **+ Add** and choose a recognizable name such as *Editorial* or *Research*.
3. **Sign in.** Leave the proxy and time zone at their defaults unless you need a specific configuration. Choose **Create and open**, then sign in on the provider's page.
4. **Add a second account.** Repeat the process under the same provider. Use **Ctrl+K** to search accounts or **Ctrl+B** to hide the sidebar.
5. **Open your tools.** Hover over or click the **gear** at the bottom left. Choose **Health** to check sessions, **AI Hub** for recommendations or **Company** to assign work. Press **Esc** to close the menu.

| Create a profile | Switch between accounts |
| :---: | :---: |
| <img src="docs/screenshots/v9/profile.png" width="400" alt="Add Muse account with display name, proxy, time zone and tool approval options"> | <img src="docs/screenshots/v9/accounts.png" width="270" alt="Muse profiles with account tags, quota percentages and an expanded account card"> |



## Accounts and quotas

| Goal | Where to go |
| --- | --- |
| Separate workspaces | Each account has its own WebView2 profile and local browser storage. Use names, tags and pins to organize accounts. |
| Check remaining usage | Account cards show available plan and extra token information when reported. Use **Max Quota** or **Sort by Quota** to compare accounts. |
| Find a working account | **Health** shows expired sign-ins, quota issues, cookie expiry and suggested alternatives. Refresh quotas, filter by platform or export signed-in emails as CSV. |
| Choose by role | **AI Hub → Smart Switch** filters by tool, company and role. It prioritizes eligible favorites, remaining quota and recent checks. You choose when to open the account. |
| Manage connections | **Accounts** shows browser profiles and API or local connections, status, active jobs and recent checks. Filter by issue, check a connection, or edit tags and company links. |
| Add several connections | Use **Import / Export** for account profiles or **Bulk Connect** to preview a CSV before importing supported connections. |
| Control memory | Use **Keep Alive** for frequently used accounts. Memory settings control how inactive WebViews are kept or put to sleep. |
| Configure networking | **Pools** manages shared proxy settings, manual nodes, subscriptions, connectivity tests and linked account time zones. The app reports connectivity changes and checks for recovery. |

![Quota and sign-in dashboard with account filters, alerts and switch actions](docs/screenshots/v9/health.png)

<details>
<summary>See Smart Switch, account details and provider health</summary>

![Smart Switch lists ready profiles by tool, company and role](docs/screenshots/v9/hub-smart.png)
![Account and connection filters with status, workload and available actions](docs/screenshots/v9/hub-accounts.png)
![Provider health and individual accounts that need attention](docs/screenshots/v9/hub-health.png)

</details>

<details>
<summary>See shared proxy pools, connection tests and time zones</summary>

![Shared proxy pools with relay, manual nodes, speed test and default time zone](docs/screenshots/v9/proxy-pools.png)

</details>

## AI tools and group chat

| Connection | Examples and use |
| --- | --- |
| Browser profiles | Muse, Gemini, Instinct, Grok Bot, Hark, Cue, Xiaodou, Dot and ChatGPT. Open the provider in its own session. Browser support alone does not guarantee group chat or automation support. |
| Model endpoints | **Brain** includes presets for OpenAI, OpenRouter, Gemini-compatible endpoints, DeepSeek, Ollama and Magpie. Configure a model and base URL, then supply an API key if required. |
| Local tools | Connect a configured CLI agent such as Claude, Codex or Gemini. Use **MCP Extensions** for compatible tools and **Desktop Control** for supported computer-use models. |

**Group chat** brings supported web accounts, API models and local agents into one thread. For example, ask two members to propose a newsletter, have a reviewer compare the drafts and save the final version to Notes.

- **Parallel** sends a prompt to selected members so you can compare independent answers. Use `@auto` for eligible account selection where supported.
- **Review Flow** runs ordered steps such as initial draft, cross review and final summary.
- **A2A Relay** lets members hand off work through mentions with a limit on follow-ups.
- **Shared knowledge** keeps team context, member roles, skills, prompt templates and pinned conclusions available across rounds.
- **Direct chat** supports saved prompts, attachments and saving replies as notes where the connection allows it. Review tool permissions per account.

<details>
<summary>See Built-in Brain and model configuration</summary>

![Built-in Brain model presets, model selection, vision, Desktop Control and MCP Extensions](docs/screenshots/v9/brain.png)

</details>

<details>
<summary>See group chat examples from the earlier Windows interface</summary>

**Parallel answers** — compare three responses to a newsletter brief.

![Parallel AI group chat with three replies](docs/screenshots/03-group-chat.png)

**Review Flow** — follow a draft through review and final summary.

![Multi-agent writing and review sequence](docs/screenshots/04-review-flow.png)

**A2A Relay** — see a teammate request a follow-up in dark mode.

![An agent hands off a question using an @mention](docs/screenshots/05-relay-dark.png)

</details>

## Company Workspace

Build a reporting tree for each company. Add a founder, people and linked AI accounts. Define reusable roles, departments, responsibilities and backup members. Switch between chart and list, search by name or tag, and pan or zoom larger charts.

![Organization chart for a sample studio showing the founder, team members and a linked AI account](docs/screenshots/v9/company.png)

- **Assets** records websites, pages and channels with a human owner, assigned helper and backup.
- **Tasks** tracks assignees, owners, reviewers, deadlines, priorities, blockers, briefs and outputs. The reference field stores a link or path as text.
- **Activity and backups** help you review changes and restore earlier company data. A missing linked account can be relinked without recreating the member.
- **AI Hub → Tasks** groups work by stage. Open the corresponding company to edit a task. Assigning a task to an AI account does not send it a prompt.

![Task board with example assignments in To do, In progress, In review, Blocked and Done](docs/screenshots/v9/hub-tasks.png)

## Automation and monitoring

A **browser account** opens for interactive work. A **worker** is an API or local connection configured to process jobs. A ready browser account does not add worker capacity.

1. **Providers and worker pools** — configure a compatible connection, attach it to a pool and check its status.
2. **Load Balancer** — choose round robin or least busy, preview the route and dispatch a single job or batch. Optional autoscaling operates within the pool's configured limits.
3. **Routes and Queue & Jobs** — configure fallback routes and inspect waiting, running, completed or failed jobs.
4. **Live Map** — inspect the scheduler, connections, capacity and queue. **Analytics** shows usage and **Notifications** collects incidents that need attention.

![Live Map showing the scheduler, interactive profiles, worker pool and connection activity](docs/screenshots/v9/hub-map.png)

<details>
<summary>See the load balancer and batch dispatcher</summary>

![Worker pool capacity, routing policy and batch dispatch controls](docs/screenshots/v9/hub-balancer.png)

</details>

## Global Notebook

Search titles, note text and tags. Edit alongside the list, pin a note, preview Markdown, copy text or export a Markdown file. Insert notes into a conversation or add them to group context. **AI notebook access** controls whether supported direct and group chats can read or write notes.

![Global Notebook with tagged notes and a launch brief open in the editor](docs/screenshots/v9/notes.png)

## Backup and recovery

### Google Drive

1. Open **Encrypted sync → Encrypted backup → Back up**. Select the accounts and any Company workspaces you want to include.
2. Connect Google Drive and check the account shown. Enter a backup password, select **Back up to Drive** and wait for verification. Keep the password separately.
3. To restore on another PC, open **Restore** and connect the same Google account. Choose **Load for restore**, enter the original password and select **Preview backup**. Review the selection before **Confirm import**.

Backups live in private app storage and do not appear in My Drive. The app lists up to five recent files, with the newest shown first. Reconnect if your session expires. A new export can create a separate backup.

Backups may include sign-in cookies. Protect the file and password. Some sessions require a fresh sign-in. [Google Drive privacy notice](https://cosmoxmultiaccountmanager.cosmoxorigin.com/drive-privacy.html)

### Other backup options

| Data | Backup and restore |
| --- | --- |
| Accounts | In **Sync**, create a password-protected `.maam` backup. Select all accounts and include Company if needed. Keep the password separately. LAN sharing and WebDAV sync are also available. |
| Company | **Company → Backups** offers local recovery points, restore previews, a second backup folder and portable `.cosmox` exports. When moving PCs, restore accounts first, then company data and review links. |
| AI Hub | **Backup & Recovery** keeps jobs and configuration in separate local database snapshots. Create a manual copy or use scheduled backups. The newest ten scheduled copies are retained. Review paused jobs after restoring. |

![AI Hub backup page with encrypted account backup, company recovery points and Hub backup controls](docs/screenshots/v9/hub-backups.png)

### Move accounts to another PC

Choose **Sync → QR code / LAN**, select the accounts to share and start a temporary transfer. On the receiving device, use the address or sync string and passcode. If you prefer an offline file, choose **Encrypted backup** instead. Keep passcodes and backup files private.



## Windows updates

**Upgrading from v9.0.0.0 or earlier?** If the old updater is waiting for channel confirmation, save your work, back up your accounts and [install v9.0.0.49 manually](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/download/v9.0.0.49/Cosmox-9.0.0.49-x64-Setup.exe) once.

Open **Check for updates** and turn on **Automatic updates**. While the app is running, it checks hourly and downloads eligible signed updates. From v9.0.0.15 onward, the app can restart in the background after a 30-second countdown. Choose **Pause restart** to finish your work, then select **Restart now**. Setup runs for the current Windows user. For manual installation, download the EXE. The updater verifies both SHA-256 and the matching `.exe.sig` RSA-3072 signature before running `/S /UPDATE /R` silently in-app. Manual browser downloads may still show **Unknown Publisher** because the installer lacks Authenticode.

| Windows x64 installer | v9.0.0.49 |
| --- | --- |
| File | `Cosmox-9.0.0.49-x64-Setup.exe` |
| Size | 40.52 MiB · 42,488,089 bytes |
| Publisher signature | Unsigned |
| Requirements | Windows 10 or 11 x64, WebView2 runtime (Setup needs internet if the runtime is missing), internet for online providers, sync and updates |

<details>
<summary>Verify the v9.0.0.49 download with PowerShell</summary>

Run this in the folder containing the downloaded installer.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Cosmox-9.0.0.49-x64-Setup.exe'
```

Expected SHA-256

```text
81D862A65F3CADA0822BC5077E0A968A4EFB296DB3B3D141739E547C21F464E6
```

</details>

| Android ARM64 APK | v9.0.0.49 |
| --- | --- |
| File | `Cosmox-9.0.0.49-arm64.apk` |
| Size | 54.06 MiB · 56,689,864 bytes (`versionCode 9000054`) |
| SHA-256 | `B1CCC3E180643A0E83696574A49B03AA87D9440EF5DEBE92AA3AC49F3B5702A8` |
| Signature | APK Signature Scheme v3 verified |

## Trial & Full Version

- **Trial (7 days):** the complete workspace, no registration needed. When the trial ends, access locks cleanly without wiping your profiles, proxies, cookies, or Group Chat logs.
- **Full version:** unlock via WhatsApp ([wa.me/919027748599](https://wa.me/919027748599)). All saved profiles, groups, and history stay intact.

---

## Links & Licensing

- **Website:** https://cosmoxmultiaccountmanager.cosmoxorigin.com/
- **Full Version Upgrade:** https://wa.me/919027748599
- **Instagram:** https://www.instagram.com/akb_cosmos/
- **License:** Apache License 2.0

---


## Common Use Cases & FAQ

**Who is Cosmox Multi Account Manager for?**
Agencies, solo builders, researchers, and social teams who run multiple ChatGPT, Gemini, Muse, Hark, Claude, or DeepSeek accounts on Windows 10/11 and need isolated WebView2 sessions, per-account proxies, quota visibility, and encrypted backups without switching browsers.

**Does every account keep separate cookies, proxy, and time zone?**
Yes. Each profile runs in its own isolated WebView2 partition with optional per-account HTTP/SOCKS proxy, timezone matching, fingerprint profile, and local tags.

**How does Muse background publishing handle safety?**
Only explicit **Full Social Access** profiles approve supported organic social publishing cards (`facebook_cli`, `threads`, `instagram`, `pinterest`). Paid ads/spend, billing, credentials, auth, emails/DMs, comments, and page/account deletion remain blocked.

**How do I verify the Windows installer?**
Run `Get-FileHash -Algorithm SHA256 -LiteralPath '.\Cosmox-9.0.0.49-x64-Setup.exe'` in PowerShell and confirm it matches `81D862A65F3CADA0822BC5077E0A968A4EFB296DB3B3D141739E547C21F464E6`.

**Keywords:** multi account AI manager Windows, multiple ChatGPT accounts app, multiple Muse accounts Windows, isolated WebView2 browser profiles, AI quota tracker Windows, multi-agent group chat desktop app, per-account proxy manager, encrypted AI account backup.

## Project activity

![Daily Visitors](https://raw.githubusercontent.com/cosmoxorigin/cosmoxmultiaccountmanager/main/docs/visitors-chart.svg)


[![Star History Chart](https://api.star-history.com/svg?repos=cosmoxorigin/cosmoxmultiaccountmanager&type=Date)](https://star-history.com/#cosmoxorigin/cosmoxmultiaccountmanager&Date)

