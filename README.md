# Cosmox Multi Account Manager

**Windows 10 & 11 · x64 · v9.0.0.1** &nbsp; | &nbsp; [Download Windows Setup](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/download/v9.0.0.1/Cosmox-9.0.0.1-x64-Setup.exe) · [Latest release](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/latest) · [Website](https://cosmoxmultiaccountmanager.cosmoxorigin.com/)

Keep your AI accounts in separate browser profiles, compare replies in one conversation and assign work to people or AI accounts. **AI Hub** shows which accounts are ready, which tasks are due and how much worker capacity is available.

![AI Hub dashboard showing available browser accounts, a recommended account, deadlines and tool health](docs/screenshots/v9/dashboard.png)

[Get started](#get-started) · [Accounts](#accounts-and-quotas) · [AI tools](#ai-tools-and-group-chat) · [Company](#company-workspace) · [Automation](#automation-and-monitoring) · [Notes](#global-notebook) · [Backups](#backup-and-recovery) · [Updates](#windows-updates)

> The screenshots show the v9.0.0.1 Windows interface with sample accounts, tasks and usage data. Provider features and quota reporting vary by account.

## Get started

1. Install Cosmox and choose a platform in the left sidebar. Select **+ Add**, sign in and give your profile a name.
2. Open the account to work in its WebView. Use **Ctrl+K** to find an account or **Ctrl+B** to hide the sidebar.
3. Hover over or click the **gear** at the bottom left. Choose **Health** to review sign-ins, **AI Hub** to compare accounts, or **Company** to assign work. Press **Esc** to close the menu.

![The gear menu with AI Hub, Health, Pools, Brain, Company, Notes, Sync, Settings and Update](docs/screenshots/v9/tools.png)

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

## AI tools and group chat

| Connection | Examples and use |
| --- | --- |
| Browser profiles | Muse, Instinct, Grok Bot, Hark, Cue, Xiaodou, Dot and ChatGPT. Open the provider in its own session. Browser support alone does not guarantee group chat or automation support. |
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

| Data | Backup and restore |
| --- | --- |
| Accounts | In **Sync**, create a password-protected `.maam` backup. Select all accounts and include Company if needed. Keep the password separately. LAN sharing and WebDAV sync are also available. |
| Company | **Company → Backups** offers local recovery points, restore previews, a second backup folder and portable `.cosmox` exports. When moving PCs, restore accounts first, then company data and review links. |
| AI Hub | **Backup & Recovery** keeps jobs and configuration in separate local database snapshots. Create a manual copy or use scheduled backups. The newest ten scheduled copies are retained. Review paused jobs after restoring. |

![AI Hub backup page with encrypted account backup, company recovery points and Hub backup controls](docs/screenshots/v9/hub-backups.png)

## Windows updates

**Upgrading from v9.0.0.0 or earlier?** If the old updater is waiting for channel confirmation, save your work, back up your accounts and [install v9.0.0.1 manually](https://github.com/cosmoxorigin/cosmoxmultiaccountmanager/releases/download/v9.0.0.1/Cosmox-9.0.0.1-x64-Setup.exe) once.

Starting with **v9.0.0.1**, Windows checks the official GitHub Releases feed directly. The updater checks the stable release tag, installer, size and SHA-256. Automatic setup gives a 30-second warning. Choose **Later**, skip an optional version or turn off automatic setup under **Update**. Windows Setup remains interactive.

This release also fixes manager permissions for showing downloads, cancelling transfers and opening account recovery.

| Windows x64 installer | v9.0.0.1 |
| --- | --- |
| File | `Cosmox-9.0.0.1-x64-Setup.exe` |
| Size | 310.69 MiB · 325,785,251 bytes |
| Publisher signature | Unsigned |
| Requirements | Windows 10 or 11 x64, WebView2 runtime (bundled), internet for online providers, sync and updates |

<details>
<summary>Verify the v9.0.0.1 download with PowerShell</summary>

Run this in the folder containing the downloaded installer.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Cosmox-9.0.0.1-x64-Setup.exe'
```

Expected SHA-256

```text
C96739131AD29F3A80433C9EA3D7572A6F50A88F52C3C1636D63985DEEC9DB02
```

</details>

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

## Growth

![Daily Visitors](https://raw.githubusercontent.com/cosmoxorigin/cosmoxmultiaccountmanager/main/docs/visitors-chart.svg)


[![Star History Chart](https://api.star-history.com/svg?repos=cosmoxorigin/cosmoxmultiaccountmanager&type=Date)](https://star-history.com/#cosmoxorigin/cosmoxmultiaccountmanager&Date)
