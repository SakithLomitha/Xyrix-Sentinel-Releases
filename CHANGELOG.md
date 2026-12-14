# Changelog

All notable changes to **Xyrix's Session Vault Guard** (`Xyrix Sentinel`) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.8.2] - 2026-12-14

### Security
- **License Worker Hardening (`license-worker/src/index.js`, `schema.sql`):** Verified deterministic Ed25519 signatures, `version === 1`, `kind === "subscription"`, and active D1 seat rows on `/v1/validate` (#48); gated `/v1/claim-order` behind 15-minute emailed one-time verification codes (`claim_challenges`) (#49); rejected `test_mode` orders and added product/seller allowlist & chargeback revocation checks on Lemon Squeezy and Gumroad webhooks (#50).
- **Safelist & Layer-2 Rule Hardening (`vault-core::safelist`, `rules`):** Anchored critical OS/Defender/Sentinel paths to `[a-z]:\` or `\device\harddiskvolume<digits>\` and removed prefix wildcards (#51, #52); required verified Authenticode publisher + non-Temp/Downloads path for browser child exemption and enforced Rule B for unapproved parents launching custom `--user-data-dir` (#53).
- **Decoy & Path Canonicalization (`vault-core::decoy`):** Rejected `"Default"` and path traversal (`..`, `/`, `\`) in decoy profile names (#54); stripped `//?/` / `\\.\` / NTFS ADS (`:stream`), resolved `.` / `..` segments, and trimmed trailing dots/spaces in `normalize_win_path_str` (#59).
- **Self-Updater Integrity & Handoff Validation (`vault-app::updater`, `main.rs`):** Pinned `download_url` to official `Xyrix-Sentinel-Releases` GitHub hosts and verified Authenticode publisher matching when the running binary is signed (#55); validated `PendingUpdateRequest` (`staged_exe` inside admin-protected `VaultState\Updates\`, `target_exe == current_exe`), verified `--apply-update` staging path, and wiped pre-planted handoff manifests during elevated init (#56).
- **Offline Token & Anti-Rollback (`vault-core::licensing`, `vault-engine::licensing`):** Enforced `version == 1`, non-future `issued_at_utc`, non-null subscription expiry, and monotonic `last_validated_utc` high-water mark persistence in DPAPI `license.dat` (#58).

### Fixed
- **Expanded Browser & Profile Coverage (`vault-core::discovery`, `rules`):** Added `opera_gx.exe`, `chromium.exe`, `arc.exe`, and `yandex.exe` to `MONITORED_BROWSER_EXECUTABLES` plus Beta/Canary/Dev/Chromium/Arc/Yandex roots and `Guest Profile` / `System Profile` discovery (#60); replaced `name[..8]` slicing with UTF-8-safe byte prefixing (#57).
- **VIP Minting CLI (`license-worker/mint-code.mjs`):** Printed minted codes before clipboard copy and replaced undefined `tryCopyClipboard` with `copyToWindowsClipboard` (#61).

## [1.8.1] - 2026-12-14

### Changed
- **Public Closed-Source Distribution (`Xyrix-Sentinel-Releases`):** Pointed `DEFAULT_UPDATE_MANIFEST_URL`, `update.json` manifest links, and `README.md` download links to `https://github.com/SakithLomitha/Xyrix-Sentinel-Releases` so users can download and auto-update `XyrixSentinel.exe` publicly while the source repository remains private, and enabled `[profile.release] strip = true` in `Cargo.toml`.

## [1.8.0] - 2026-12-14

### Changed
- **Simplified 2-Tier Licensing (`Lite (Free)` + `Sentinel Pro`):** Consolidated `Sentinel Pro` and `Sentinel Max` into a single **Sentinel Pro** plan that includes Vault Lock, Multi-App Canary Traps, Strict Mode, WFP Network Containment, Unlimited Trusted Rules, Custom Overview Widgets, and **Full Forensic Autopsy & Payload Unmasking**; made **1-Click In-App Auto-Updater** available to all users starting in **Lite (Free)**; updated Settings UI cards and `license-worker` / `Mint-VIP-Code.bat` defaults to `"pro"` (retaining backwards compatibility for existing `max` VIP tokens).

## [1.7.5] - 2026-12-14

### Fixed
- **Live Incident Bar & History Auto-Refresh (`dashboard.rs`, `vault-engine::responder`):** Added live SQLite file-stamp (`incidents.db`, `-wal`, `-journal`) + periodic 2-second auto-reloading in `DashboardApp::reload_incidents_if_changed` so the sidebar incident badge, Overview paused-threat banner, Recent Incidents card, Incident History list, and Doctor WFP blocked-app state automatically stay up to date without clicking Refresh, and added a 500ms SQLite `busy_timeout` in `open_incidents_connection`.

## [1.7.4] - 2026-12-14

### Security & Reliability Fixes (WFP Containment + Signed IDE / Allowlist Resilience)
- **Non-Persistent, Loopback-Exempt WFP Filters (`vault-engine::network_guard`):** Removed `FWPM_FILTER_FLAG_PERSISTENT` so WFP rules are dynamic and clear cleanly across Windows reboots, added `FWPM_CONDITION_FLAGS` (`FWP_MATCH_FLAGS_NONE_SET` on `FWP_CONDITION_FLAG_IS_LOOPBACK`) so localhost (`127.0.0.1` / `::1`) IDE/IPC traffic is never broken when external internet access is blocked, enforced a hard `is_never_network_contain_binary` safelist inside `block_app_network`, added fallback/GUID-filtered WFP enumeration error propagation, and logged all WFP actions to `%PROGRAMDATA%\XyrixSessionVaultGuard\VaultState\netguard_audit.jsonl`.
- **Automatic WFP Release on Pause / Exit / Reset (`vault-app::main.rs`, `alerts.rs`, `dashboard.rs`):** Stopped applying WFP network blocks prior to explicit user action on frozen alerts, released all active WFP blocks automatically on Protection Pause/Disable and clean tray exit, fixed `--reset-protections` to exit non-zero when elevated cleanup fails, and added a 10-minute `exe_path` cooldown after **Allow Once (10m)** so helper respawns do not re-freeze.
- **Signed IDE / Language Server Safelist & Update-Resilient Allowlist (`vault-core::rules`, `safelist`, `config`, `vault-engine::trust`):** Extended `is_verified_coding_agent` for Authenticode-signed IDE language servers (including Google LLC's `language_server*.exe` under `\antigravity\`), and added `signer`-aware path continuity (`AllowlistEntry.signer` + `is_allowlisted_binary_with_signer`) so trusted signed applications stay allowlisted across version updates.
- **Doctor Visibility, Per-App WFP Release & Confirmation UX (`doctor.rs`, `dashboard.rs`, `assets/user_guide.html`):** Made **System Health Doctor -> WFP Network Containment Rules** highlight any isolated executables (`ok: false`), added per-app **Release** buttons accessible on all subscription tiers (including Lite), added a confirmation banner before manual **Block Net**, and added a troubleshooting section in the User Guide.
- **Upgrade Note:** Anyone upgrading from <= `v1.7.3` who has pre-existing persistent WFP rules can clear them with one click via **Settings -> System Health Doctor -> Release**, or from an Administrator prompt via `XyrixSentinel.exe --reset-protections`.

## [1.7.3] - 2026-12-13

### Fixed
- **Windows Clipboard Copy/Paste & Activation Error Messaging (`vault-app/Cargo.toml`, `license_client.rs`, `dashboard.rs`):** Enabled `"clipboard"` and `"links"` features on `eframe` so `Ctrl+C`/`Ctrl+V`, **Copy PC ID**, and **Copy Research** talk directly to the native Windows clipboard; added native `Win32` `read_windows_clipboard_text`/`write_windows_clipboard_text` helpers with a 1-click **Paste** button beside **Activate Code**; and updated `license_client.rs` network error text cleanly.

## [1.7.2] - 2026-12-10

### Changed & Added
- **Configured Default Public Verifying Key & Interactive Code Generator (`vault-core::licensing`, `license-worker/Mint-VIP-Code.bat`):** Configured the official Ed25519 public verifying key in `DEFAULT_LICENSE_PUBLIC_KEY_HEX` and added [`license-worker/Mint-VIP-Code.bat`](license-worker/Mint-VIP-Code.bat) so offline machine-locked `XYRIX1...` codes and Cloudflare D1 `XYRIX-VIP-...` keys can be generated interactively in one double-click.

## [1.7.1] - 2026-12-10

### Changed & Added
- **VIP Access Key Branding & Offline Token Generator (`dashboard.rs`, `licensing.rs`, `license-worker/`):** Renamed user-facing unlock labels to **VIP Access Key** / **One-Time VIP Pass** (`one_time_vip` with backwards-compatible serde alias), added a **Copy PC ID** button in Settings, fixed empty compile-time `option_env!` handling in `.github/workflows/release.yml` + `vault-core::licensing`, and added [`license-worker/mint-code.mjs`](license-worker/mint-code.mjs) for minting offline machine-locked `XYRIX1...` tokens or short `XYRIX-VIP-...` Cloudflare D1 keys.

## [1.7.0] - 2026-12-10

### Added
- **3-Tier Licensing, Ed25519 Machine Binding & Non-Shareable Friend Unlock Codes (`vault-core::licensing`, `vault-engine::licensing`, `license_client.rs`, `dashboard.rs`, `main.rs`):** Added `Lite (Free)`, `Sentinel Pro`, and `Sentinel Max` tiers with single-source `FeatureFlag` gates, privacy-preserving `MachineGuid` + system volume SHA-256 machine lock (`compute_local_machine_hash`), Windows DPAPI-sealed local `license.dat` storage, 14-day offline subscription grace, automatic Vault Lock restore safeguard on tier downgrade, and the **Subscription Tier & One-Time Friend Unlock** card in **Settings**.
- **Free-Tier Cloudflare Worker + D1 License Service (`license-worker/`):** Added `license-worker/` with WebCrypto Ed25519 token minting, D1 SQLite atomic single-use Friend Code binding (`XYRIX-VIP-...`), subscription seat tracking (`/v1/activate`, `/v1/validate`, `/v1/deactivate`), and `gen-keys.mjs` keypair helper.

## [1.6.4] - 2026-12-10

### Fixed & Changed
- **Toast Footer Non-Overlapping Layout (`toast_widget.rs`):** Separated bottom countdown hint, action buttons (`Open Dashboard` / `Review & Decide` + `Dismiss`), and progress bar into a pinned `egui::Panel::bottom` footer (`412x178`) so multi-line notification copy never collides with bottom buttons or hover status text.
- **Grid Item Spacing & Width Clamping (`theme.rs`, `dashboard.rs`):** Fixed `render_bounded_col`, `two_column_grid_ctx`, and `four_column_grid` restoring `item_spacing` inside every column so adjacent pills and header buttons (`Paused` / `Administrator`, `4/5 Healthy` / `Run Health Check`, `Balanced | Strict | Log Only`) always maintain crisp horizontal spacing, and clamped Settings column cards so left cards never bleed under the right column.
- **Stitch Protection Preferences, Vault Lock Card & Guide App Icon (`theme.rs`, `dashboard.rs`, `system_settings.rs`, `assets/user_guide.html`):** Rebuilt `Protection Preferences` with crisp `1px` hairline dividers (`setting_divider_row`), right-aligned `Policy Synced` / active sensitivity label, and a full-width 3-column `segmented_control_bar`; aligned the `Unlocked` / `Armed` pill cleanly to the right of `Vault Lock (Away Mode)` with a `Protected Vaults` footer strip; thickened vector icon strokes; and embedded `assets/icon.png` into `assets/user_guide.html` so the offline browser User Guide displays the official shield logo.

## [1.6.3] - 2026-12-10

### Added & Changed
- **Geometric Vector Icon System Across All UI Surfaces (`theme.rs`, `dashboard.rs`, `toast_widget.rs`, `alerts.rs`):** Added custom crisp painted vector icons (`UiIcon`) matching the 9 HTML UI designs across all 7 sidebar tabs (`Dashboard`, `Monitoring`, `Lock`, `CrisisAlert`, `History`, `VerifiedUser`, `Settings`), top header (`VerifiedUser` Admin badge, `Bolt` Quick Scan button), Overview hero shield & `LockClock` Away-Mode icon badges, 4 metric card icons (`FolderManaged`, `CrisisAlert`, `Lock`, `Verified`), 4 Defense Layer row icons (`Cookie`, `Key`, `Bug`, `Lan`), search box magnifying glass icons, Trusted `+ Add App` / `USB Device` icons, Forensic Autopsy `Biotech` / `Close` icons, Settings `HealthSafety` / `CheckCircle` / `Warning` / `Build` / `MenuBook` icons, and updated `ToastWidgetApp` + offline `assets/user_guide.html` to match the final Dark Slate designs cleanly.

## [1.6.2] - 2026-12-09

### Fixed
- **Strict Column Widths, Text Wrapping & Card Alignment (`theme.rs`, `dashboard.rs`):** Replaced unconstrained `ui.columns(...)` layouts with width-bounded `two_column_grid` / `four_column_grid` containers, enabled global `TextWrapMode::Wrap` with explicit `wrapped_label` helpers, constrained `setting_toggle_row` and System Health Doctor rows so toggle switches never clip off-screen, wrapped long update status / guide / file-path / header rows cleanly, and prevented adjacent Settings and Overview cards from overlapping on standard desktop widths.

## [1.6.1] - 2026-12-09

### Changed
- **Google Stitch Dark Slate Cybersecurity UI (`theme.rs`, `dashboard.rs`, `alerts.rs`, `toast_widget.rs`):** Adopted the exported Dark Slate palette (`#0B1120` canvas, `#0F172A` chrome/drawer/rows, `#1E293B` elevated cards, `#070B14` monospace payload terminal insets, `#14B8A6` Cyber Teal CTAs, `#10B981` Emerald active badges, `#DC2626`/`#450A0A` Crimson threat surfaces, `1px` `#334155` structural hairlines), smooth vector pill toggle switches without missing font glyphs, a slim `222px` navigation rail with live urgent incident counts, a top header status/Quick Scan strip, a slide-in **Forensic Autopsy Drawer** in **Incident History**, and a two-column **Settings & System Health Doctor** layout.

## [1.6.0] - 2026-12-09

### Added
- **Multi-App Sweep Behavioral Correlation (`vault-core/src/sweep.rs`, `main.rs`):** Correlates vault & decoy access across categories (`Chrome`, `Edge`, `Brave`, `Firefox`, `Discord`, `Telegram`, `Exodus`, `MetaMask`) per PID and parent process tree inside a 120-second sliding window, automatically escalating multi-app infostealer sweeps (`>= 2` categories) to Critical freeze & alert.
- **Hosted LOLBin Command-Line Unmasking (`vault-core/src/hosted_payload.rs`, `vault-engine/src/autopsy.rs`):** Reads live process command lines (`NtQueryInformationProcess(ProcessCommandLineInformation)`) to decode PowerShell `-EncodedCommand` / `-File` scripts, `rundll32.exe` (`dll,Entry`, `#ordinal`, `-sta {CLSID}`), `regsvr32.exe` (`/i:`), `mshta.exe`, and `wscript`/`cscript` payloads (safely skipping remote UNC/URL fetches) inside alert popups and incident cards.
- **Verified Coding-Agent Recognition (`vault-core/src/rules.rs`):** Recognizes verified developer IDEs & AI coding agents (`Antigravity.exe`, `Code.exe`, `Cursor.exe`, `Windsurf.exe`, `Claude.exe`, `Zed.exe`, `devenv.exe`, `idea64.exe`) strictly by Authenticode publisher + non-Temp/Downloads path so developers avoid noisy Layer 2 / sweep false positives.
- **Post-Freeze Forensic Autopsy & Generic IOC Extractor (`vault-engine/src/autopsy.rs`, `dashboard.rs`):** Adds **Inspect IOCs** and **Export IOC JSON** on Incident History cards, surfacing loaded unsigned/user-writable DLLs, recent `%TEMP%` staging archives, Discord webhooks, Telegram bot API tokens, and C2 URLs cleanly offline.
- **WFP Network Containment Kill-Switch (`vault-engine/src/network_guard.rs`, `dashboard.rs`):** Uses Windows Filtering Platform (`fwpuclnt.dll`) to isolate untrusted third-party binaries from inbound/outbound internet on freeze (`Unblock Net` / `Block Net` controls in Incident History, auto-restored on **Allow Once** / **Always Allow** / `--reset-protections`).
- **System Health Check (Doctor) & Canary Recent-Shortcut Scrubbing (`doctor.rs`, `decoy.rs`, `dashboard.rs`):** Added **Settings → System Health Check (Doctor)** inspecting live ETW traces, canary SQLite integrity, `ProgramData` storage, startup registration, and WFP network blocks, plus one-click **Repair Decoys & Scrub Recent Shortcuts** (`remove_canary_recent_shortcuts`).

## [1.5.12] - 2026-12-09

### Fixed
- **Decoy Profile Extension False-Positive Prevention (`decoy.rs`):** Narrowed `VaultPathIndex::add_decoy_profile` to register credential, cookie, web-data, and token vault files/folders inside the canary profile (`Cookies`, `Network\Cookies`, `Login Data`, `Web Data`, `Local Storage\leveldb`) rather than matching the entire profile root directory — eliminating false canary freezes when legitimate apps (`Antigravity.exe` / browser extensions) scan `Profile 99\Extensions\...`.
- **Reliable Threat Notifications & Popups (`alerts.rs`, `toast_widget.rs`, `main.rs`):** Granted Win32 foreground activation (`AllowSetForegroundWindow`) when spawning `--toast-widget`, `--alert-file`, and `--dashboard`, activated/topmost-boosted `AlertModalApp` and `ToastWidgetApp`, added a `"Review & Decide"` button and 20s visibility to threat toast notifications, added an automatic Win32 `MessageBoxW` decision fallback (`Allow Once` / `Kill & Block` / `Open Dashboard`) if `--alert-file` fails to initialize, and prevented repeated double-suspension (`NtSuspendProcess`) or immediate re-freezing after **Allow Once**.
- **In-Dashboard Resolution for Frozen Alerts (`responder.rs`, `dashboard.rs`):** Added `resolve_frozen_incident_sqlite` and inline **Allow Once**, **Always Allow**, and **Kill & Block** action controls inside **Overview → Paused Process Awaiting Decision** and **Incident History** so resolved incidents clear `frozen_alert` cleanly and users can always unfreeze or block processes even if a popup was closed.

## [1.5.11] - 2026-12-09

### Fixed
- **Live Admin ETW Detection Across UI Processes (`etw_file.rs`, `main.rs`, `dashboard.rs`):** Added `is_etw_session_active` (treating `ERROR_ACCESS_DENIED` on `ControlTraceW(..., EVENT_TRACE_CONTROL_QUERY)` from a non-elevated viewer as an active Admin-owned ETW trace session) and live-synced `DashboardApp` + `--dashboard` + tray-already-running detection so the Dashboard correctly displays **Protected (Live ETW)** instead of `Standby (Admin needed)` whenever the elevated shield is active, and shows `Standby (ETW Inactive)` when already elevated without active ETW.
- **Toggle Button Missing-Glyph Fix (`theme.rs`):** Removed unsupported Unicode `●` / `○` prefixes from `toggle_pill_button` so **ON** / **OFF** toggle pills render crisply without missing-font `▯` boxes.
- **Plain-English Offline Update Errors (`updater.rs`):** Mapped WinHTTP send errors (`0x80072EE7`, `0x80072EFD`, `0x80072EE2`) to readable status notes instead of raw hex codes when checking GitHub releases offline.

## [1.5.10] - 2026-12-09

### Added
- **Creator & Contributors Credits (`assets/user_guide.html`, `dashboard.rs`, `system_settings.rs`):** Added creator attribution (**Sakith Lomitha** — `https://github.com/SakithLomitha/Xyrix-Sentinel`) and contributor credits (**Hexer** — `https://github.com/HEXER365`, **Tharusha** — `https://github.com/nightfall53`, **Pamod** — `https://github.com/pamod-madubashana`) with clickable links directly inside **Settings → User Guide & About Xyrix Sentinel** and inside the embedded HTML User Guide.

## [1.5.9] - 2026-12-09

### Added
- **Embedded HTML Consumer Guide & About Xyrix Sentinel (`assets/user_guide.html`, `system_settings.rs`, `dashboard.rs`):**
  - Added a **User Guide & About Xyrix Sentinel** section inside **Settings** showing plain-English summaries of **What Xyrix Sentinel Does** and **Quick Consumer Instructions**, version & local-privacy badges, and an **`Open Full Guide (HTML)`** button.
  - Embedded a standalone dark-teal interactive HTML guide (`assets/user_guide.html`) directly inside `XyrixSentinel.exe` (`include_str!`) so users can open and read a clean offline manual in their browser anytime with zero external dependencies.
- **Sandboxed Protection-Rate Benchmark (`benchmark.rs`, `main.rs`, `docs/PROTECTION_TEST_REPORT.md`):**
  - Added `XyrixSentinel.exe --benchmark-protection` to safely test detection rates, latencies, and zero-false-positive checks against isolated temporary sandbox files (`%TEMP%\xyrix_protection_bench_*`) — verified `9 / 9` executed locally (Standard User) and `10 / 10` on elevated `windows-latest` CI.

### Fixed
- **ETW Embedded-Drive NT Path Normalization (`etw_file.rs`):** Fixed `DosDeviceMapper::nt_to_win32` so kernel ETW file paths that embed a Win32 drive letter after a container/mount volume prefix (such as `\Device\HarddiskVolume4\C:\Users\...`) normalize cleanly to `C:\Users\...` instead of `D:\C:\Users\...`, and switched `KERNEL_FILE_PROVIDER_GUID` to keyword-level kernel filtering (`0x11B0`) for broad Windows compatibility.

## [1.5.8] - 2026-12-09

### Added & Fixed
- **Custom Logo Desktop Notification Widget (`toast_widget.rs`, `alerts.rs`, `main.rs`):** Replaced the generic WinRT PowerShell-labeled notification wrapper (`{1AC14E77-...}\WindowsPowerShell\v1.0\powershell.exe`) with a custom frameless **Xyrix Sentinel** desktop notification widget (`--toast-widget`):
  - Displays the embedded **Xyrix Sentinel shield logo (`assets/icon.png`)**, brand badge, color-coded severity tone (`SHIELD ACTIVE`, `NOTICE`, `THREAT BLOCKED`), headline, plain-English body, **Open Dashboard** quick button, **Dismiss**, and a hover-pausing countdown bar.
  - Anchors cleanly at the bottom-right Windows work area above the taskbar across DPI scales and automatically cascades up to 3 stacked alerts without overlapping.

## [1.5.7] - 2026-12-09

### Improved
- **Real-Time Protection Inside Settings (`dashboard.rs`, `theme.rs`):** Added a dedicated **Real-Time Protection (`ON / OFF`)** toggle row directly at the top of the **Settings** tab alongside **Run at Windows Startup**, **Shield Sensitivity Mode** segmented option pills (`Balanced`, `Strict`, `Log Only`), **Automatic Update Checks** + **Check for Updates Now**, **Threat Notifications**, and **Customizable Overview Widgets**.
- **Cleaner Consumer-First UI (`dashboard.rs`, `theme.rs`):**
  - Added a unified top page header with plain-English subtitles, a one-click **Protection ON/OFF** pill toggle, **Refresh**, and **Settings** shortcut across every screen.
  - Organized left sidebar navigation into clear **PROTECTION** (`Overview`, `Live Access`, `Vault Lock`, `Canary Traps`) and **MANAGEMENT** (`Incidents`, `Trusted & Devices`, `Settings`) sections with wider, calmer spacing (`1040x700` default window).
  - Replaced raw Settings checkboxes with clean pill-toggle rows (`setting_toggle_row`, `toggle_pill_button`, `segmented_pill_button`) so consumers can read and adjust every security control at a glance.

## [1.5.6] - 2026-12-09

### Added
- **Windows Startup Toggle (`system_settings.rs`, `dashboard.rs`, `config.rs`):** Added **`Run Xyrix Sentinel automatically when Windows starts`** (`On / Off`) inside **Settings**. When running elevated, Xyrix Sentinel registers a silent highest-privilege Task Scheduler logon job (`XyrixSentinelAutoStart`, no UAC prompt); when un-elevated, it cleanly uses the `HKCU\...\Run` key, and disabling cleans up both entries.
- **Settings Section & Live Notification Toggle (`dashboard.rs`, `main.rs`, `config_sync.rs`):** Added a dedicated **Settings** sidebar tab featuring:
  - **Threat & Unauthorized Access Notifications (`On / Off`)**: Enables or silences Windows Toast alerts across ETW Layer 1, the Open-Handle Watchdog, and ABE Layer 2 live without pausing detection or SQLite incident logging, plus a **Send Test Notification** check.
  - **Clear Cache & Maintenance**: Displays real-time staged update & temporary alert cache footprint and adds **Clear Cache Now** (clearing disk cache files + in-memory TrustEngine SHA-256 cache without touching Vault Lock backups, config, or decoys) and **Clear Incident History**.
  - **Shield Sensitivity & Auto-Updates**: Manage `Balanced` / `Strict` / `Log Only` sensitivity and automatic release update checks directly from Settings.
- **Customizable Overview Dashboard Widgets (`config.rs`, `dashboard.rs`):** Added **Customize Widgets** directly on the **Overview** screen and in **Settings** so users can toggle individual cards/widgets (`Metrics Summary Row`, `Defense Layers`, `Vault Lock Quick-Toggle`, `Live File Access Inspector Widget`, and `Recent Incidents & Research Widget`) or reset to defaults.

## [1.5.5] - 2026-12-08

### Added & Improved
- **Automated Process Research & Suspected Incident Logging (`open_access.rs`, `config.rs`, `responder.rs`, `dashboard.rs`, `main.rs`, `alerts.rs`):**
  - Added `research_process()` returning `ProcessResearch` (0–100 risk score, parent PID & executable ancestry, execution folder risk classification, Authenticode signature status, findings bullets, and remediation advice) for every suspected detection in **Live Access**, ETW Layer 1/Layer 2, and Open-Handle Watchdog.
  - Automatically persists suspected (`suspected_detected` / `frozen_alert`) and remediated incidents with `risk_score` and `research_summary` into `incidents.db` (with automatic SQLite schema migration), viewable in **Incidents** with a new **`Suspected`** filter pill and one-click **`Copy Research`** action.
  - Expanded safelist coverage from research (`MpDefenderCoreService.exe`, `NisSrv.exe`, `smartscreen.exe`, Google Chrome `updater.exe`/`googlecrashhandler*.exe`, Brave `bravecrashhandler*.exe`, Telegram `updater.exe`) to prevent unnecessary false positives on legitimate OS and browser updaters.

## [1.5.4] - 2026-12-08

### Fixed
- **Canonical Long-Path Normalization for Live Access & Safelist Checks (`open_access.rs`, `etw_file.rs`, `safelist.rs`):** Fixed a false positive where legitimate signed apps (such as `Discord.exe` opening `Local Storage\leveldb` files) were flagged as `Unnecessary / Untrusted` when Restart Manager / handle enumeration hit the registered 8.3 short alias (`locals~1`). `collect_restart_manager_targets` and `scan_open_vault_access` now expand paths to their canonical long form via `expand_long_win32_path` (with parent-directory fallback), and `safelist.rs` accepts `\discord\locals~1\leveldb` (plus Canary/PTB) for signed `Discord Inc.` binaries.

## [1.5.3] - 2026-12-08

### Added & Hardened
- **Live Open File Access Inspector & Background Watchdog (`open_access.rs`, `dashboard.rs`, `main.rs`, `responder.rs`):**
  - Added dual-tier Windows open-handle inspection combining `NtQuerySystemInformation(SystemExtendedHandleInformation)` (`GetFileType == FILE_TYPE_DISK` pipe-safe filtering + physical NTFS file-ID matching) and Windows Restart Manager (`rstrtmgr.dll`), classified through `TrustEngine`.
  - Added **Live Access** view to the Dashboard sidebar (`Scan Open Files Now`, `Check Any File...` custom picker, auto-refresh toggle, Authorized vs. **Unnecessary / Untrusted** classification, plus direct **`Kill & Block`** and **`Trust App`** controls).
  - Integrated a non-blocking periodic open-handle watchdog into the elevated Tray Shield (`layer1_open_handle`) to freeze and alert on unauthorized apps holding vault handles open even if opened before shield startup, and prevented `quarantine_binary` from attempting to relocate protected Windows `System32`/`SysWOW64` LOLBins.

## [1.5.2] - 2026-12-08

### Added & Improved
- **Sidebar Dashboard Redesign (`dashboard.rs`, `theme.rs`):** Replaced top tabs with a clean 5-section left sidebar (`Overview`, `Vault Lock`, `Canary Traps`, `Incidents`, `Trusted & Devices`), 4-card overview metrics, Defense Layers health panel, searchable Protected Vaults & Incident History with disposition filter pills, and dismissible action toast banners — keeping the dark slate & teal Sentinel color palette.
- **`+ Add Trusted App` & `+ Add Trusted Device` Controls (`config.rs`, `trust.rs`, `dashboard.rs`, `config_sync.rs`):**
  - Added **`+ Add Trusted App`** with native Windows `.exe` file browser (`GetOpenFileNameW`), live SHA-256 hashing, Authenticode signature inspection, and LOLBin notice before adding to `config.allowlist`.
  - Added **`+ Add Trusted Device`** enumerating attached USB/removable flash drives and storage volumes (`GetLogicalDriveStringsW` / `GetVolumeInformationW`) bound strictly to hardware volume serial numbers (`TrustedDeviceEntry`) with optional signed-binary enforcement (`require_signed`), live ConfigSync reload, and preserved LOLBin + canary decoy protections.

## [1.5.1] - 2026-12-08

### Security & Fixed
- **Admin-Only Vault Lock State & Hardened Unlock Verification ([#17](https://github.com/SakithLomitha/Xyrix-Sentinel/issues/17)):** Moved `acl_backup.json` and `SessionBackup` from user-writable `%LOCALAPPDATA%` into `%PROGRAMDATA%\XyrixSessionVaultGuard\VaultState` protected with `D:P(A;OICI;FA;;;SY)(A;OICI;FA;;;BA)`. Added reparse-point (junction/symlink) rejection, strict consumer-vault path scoping, `SessionBackup` containment checks, and live DACL `SY`+`BA`-only verification before applying any saved SDDL in `unlock_all_vaults` (plus cleanup of legacy `%LOCALAPPDATA%\...\acl_backup.json` without trusting it).
- **Physical Alias, 8.3 Short Path, Hard-Link, and Chromium `Web Data` Telemetry ([#18](https://github.com/SakithLomitha/Xyrix-Sentinel/issues/18)):** Added `VaultTargetKind::WebData` discovery for Chromium autofill/credit-card SQLite stores, NTFS `(volume_serial, file_index)` file-identity indexing (`GetFileInformationByHandle`), hard-link enumeration (`FindFirstFileNameW` / `FindNextFileNameW`), 8.3 short-path expansion/registration (`GetLongPathNameW` / `GetShortPathNameW`), and junction target resolution in `etw_file.rs` and `decoy.rs`.
- **Path-Qualified OS Safelist, Publisher-Path Binding, and LOLBin Kill/Block ([#19](https://github.com/SakithLomitha/Xyrix-Sentinel/issues/19)):** Bound `CRITICAL_OS_PROCESSES` immutability checks strictly to legitimate Windows system directories (`System32`, `SysWOW64`, Windows Explorer, Defender platform/Program Files) with traversal rejection, removed the blanket `"Microsoft Corporation"` publisher allowlist on real vaults, restricted Microsoft signer trust exclusively to Edge binaries in `\microsoft\edge\` accessing `\microsoft\edge\`, and fixed `Kill & Block` (`terminate_and_quarantine_for_target`) so frozen non-Edge Microsoft-signed tools are no longer shielded by publisher immutability.
- **Tamper-Resistant `config.json` & Security Evaluation Ordering ([#20](https://github.com/SakithLomitha/Xyrix-Sentinel/issues/20)):** Moved `config.json` to `%PROGRAMDATA%\XyrixSessionVaultGuard\Config\config.json` (`D:P(A;OICI;FA;;;SY)(A;OICI;FA;;;BA)(A;OICI;FR;;;BU)`), `Updates\` + `pending_update_request.json` + pending alert staging into Admin-only `%PROGRAMDATA%\...\VaultState\`, enforced LOLBin & decoy evaluation BEFORE `config.allowlist` checks, bound allowlist entries to both SHA-256 and recorded `exe_path`, and surfaced `ConfigSync` security transition warnings/toasts when `active` becomes `false` or allowlist entries expand.

## [1.5.0] - 2026-12-08

### Added
- **Auto-Update Pull & Verified Self-Updater (`updater.rs`, `.github/workflows/release.yml`, `package-portable.ps1`):**
  - Tagged GitHub Releases now generate and publish `update.json` containing `version`, `tag`, `download_url`, `sha256`, `release_notes_url`, and `published_at_utc`.
  - Added native Windows `WinHTTP` update checking (`DEFAULT_UPDATE_MANIFEST_URL` + customizable `update_manifest_url` / `auto_check_updates` in `config.json`), SemVer comparison, PE `MZ` + SHA-256 verification before staging, and clean two-stage `--apply-update` self-replacement with automatic relaunch.
  - Added **Check for Updates** to the tray menu, **Check Updates** & **Download & Install** banner in the Dashboard, startup background update notification, and `--check-update` CLI mode.

## [1.4.0] - 2026-12-08

### Added
- **Vault Lock with Lossless Session Rollback (`vault_lock.rs`, `dashboard.rs`, `tray.rs`, `alerts.rs`, `main.rs`):** Re-introduced 1-click **Vault Lock (Away Mode)** backed by an Admin-protected pre-lock `SessionBackup` snapshot (`SY`/`BA` ACLs) and original SHA-256 verification. Turning Vault Lock off (**Turn Off & Restore All Sessions** in Dashboard or **Unlock & Restore Vaults** in Tray, plus Exit/Crash recovery) politely closes any browser opened while locked, restores original Windows NTFS permissions, removes stale SQLite `-wal`/`-shm`/`-journal` sidecars, and rolls back any modified or reset `Local State`/`Cookies`/`Login Data` files so logged-in accounts require zero re-login. Added a Windows toast warning if a browser opens while Vault Lock is active.

## [1.3.2] - 2026-12-06

### Fixed
- **Prevent Browser Session Loss from NTFS Vault Locking (`crates/vault-app/src/dashboard.rs`, `crates/vault-app/src/tray.rs`):** Removed interactive NTFS Vault Lock buttons from the Dashboard and tray menu because opening Chromium browsers (Chrome/Edge) while `Local State`/`Cookies` are ACL-locked causes Chromium to treat profile storage as corrupted and wipe login sessions even after cloud sync. Kept startup/exit/uninstaller ACL recovery (`--reset-protections` + `acl_backup.json` cleanup) intact while relying on zero-breakage always-on ETW, Layer 2 debug-hijack protection, app-scoped trust, target-only LOLBin blocking, and multi-app canary traps.

## [1.3.1] - 2026-12-06

### Fixed
- **Prevent Duplicate Dashboard Windows (`crates/vault-app/src/main.rs`, `crates/vault-app/src/tray.rs`):** Added a single-instance Dashboard mutex (`Local\XyrixSentinelDashboardSingleton`) that focuses the existing `"Xyrix Sentinel — Dashboard"` window instead of opening a second window, tracked active Dashboard child processes from the tray controller, and debounced tray left-click events (removing duplicate `DoubleClick` spawning).

## [1.3.0] - 2026-12-06

### Added
- **OS NTFS Vault Lock (`crates/vault-engine/src/vault_lock.rs`, Dashboard, Tray):** 1-click **"Lock Closed Vaults"** and **"Close Apps & Lock All"** modes lock closed browser, Discord, Telegram, and crypto wallet folders with Admin/SYSTEM-only NTFS DACLs (`D:P(A;OICI;FA;;;SY)(A;OICI;FA;;;BA)`) so non-admin stealers receive `ERROR_ACCESS_DENIED` (0 bytes read). Saves original Windows SDDL descriptors atomically to `acl_backup.json` before locking and auto-restores permissions on **Unlock All Vaults**, tray **Exit**, startup crash recovery, or `--reset-protections` uninstall cleanup.
- **Hidden Multi-App Canary Traps (`crates/vault-core/src/decoy.rs`):** Expanded decoy coverage beyond Chromium to unregistered hidden canary traps for **Mozilla Firefox** (`xyrix99.canary` without modifying `profiles.ini`), **Discord / Canary / PTB** (`leveldb_canary`), **Telegram Desktop** (`tdata_canary`), and **Exodus Wallet** (`exodus.wallet.canary`).
- **App-Scoped Publisher Trust & Target-Only LOLBin Blocking (`crates/vault-core/src/safelist.rs`, `crates/vault-engine/src/trust.rs`, `crates/vault-engine/src/responder.rs`):** Blocked dual-use script/LOLBin tools (`powershell.exe`, `cmd.exe`, `wscript.exe`, `mshta.exe`, `curl.exe`, etc.) from reading credential vaults, added `Discord Inc.`, `Telegram FZ-LLC`, and `Exodus Movement, Inc.` scoped strictly to their own vault directories, and prevented false positives for verified `Telegram.exe` installs in `%APPDATA%`.
- **Dynamic Browser-Root Decoy Indexing (`crates/vault-app/src/main.rs`, `crates/vault-engine/src/etw_file.rs`):** Tray shield now indexes all planted Chrome/Edge/Brave/Vivaldi `Profile 99` folders plus multi-app canary traps and hot-reloads the ETW index when new decoys are planted from the Dashboard.

## [1.2.4] - 2026-12-05

### Fixed
- **Live Config Reload & Cross-Process Pause Sync ([#8](https://github.com/SakithLomitha/Xyrix-Sentinel/issues/8)):** Added `ConfigSync` (`crates/vault-app/src/config_sync.rs`) and atomic `config.json` writes (`GuardConfig::save_to_path`) so changes made by the Alert Modal (`Always Allow`) or Dashboard (`Pause/Resume`, removing Trusted Apps, sensitivity changes) take effect immediately in the running tray shield without restarting. Added `paused_until_utc` to `GuardConfig` so tray-initiated 15-minute pauses are visible in the Dashboard, auto-resume cleanly on expiration or restart, and are never clobbered by concurrent `allowlist` writes.

## [1.2.3] - 2026-12-05

### Added
- **Windows Executable Icon & Version Metadata:** Converted `assets/icon.png` into multi-resolution `assets/icon.ico` (16x16 through 256x256) and embedded the icon and Windows `VERSIONINFO` metadata into `XyrixSentinel.exe` via `crates/vault-app/build.rs` (plus `SetupIconFile` in `packaging/XyrixSentinel.iss`).

## [1.2.2] - 2026-12-05

### Fixed
- **Prevent Self-Flagging & Notification Spam:** Added `TrustEngine::for_running_guard` to trust sibling `XyrixSentinel.exe` instances (by normalized path and SHA-256), added a 30-second per-PID alert cooldown (`alerted_pids`) to prevent duplicate toast storms, and added a single-instance tray mutex (`Local\XyrixSentinelTraySingleton`).
- **Consistent Branding:** Updated alert toast/modal headline to `"Xyrix Sentinel — Blocked potential account theft"`.

### Added
- **Local Self-Signing Script:** Added `scripts/sign-local-dev.ps1` using PowerShell `New-SelfSignedCertificate` + `Set-AuthenticodeSignature` for local trusted code signing.

## [1.2.1] - 2026-12-05

### Changed
- **Modern Dark UI (`dashboard.rs`, `alerts.rs`, `theme.rs`):** Redesigned the desktop dashboard and alert modal with a custom slate-navy & teal-emerald dark theme, embedded `Xyrix Sentinel` header logo, status pills, hero protection card, 3-column metric stat cards, and card-based Incident History / Trusted Apps views.

## [1.2.0] - 2026-12-05

### Added
- **Consumer 1-Click Experience (`XyrixSentinel.exe`):** Renamed primary binary to `XyrixSentinel.exe`, enabled `windows_subsystem = "windows"` (no black console window on double-click, with `AttachConsole` preserved for CLI flags), and added automatic UAC prompt (`ShellExecuteW("runas")`) when launched un-elevated.
- **Tray & Window Polish:** Left-clicking or double-clicking the tray icon now opens the Dashboard directly, added startup welcome Windows toast notifications, embedded `assets/icon.png` on Dashboard/Alert windows, and added a 1-click **"Protect All Browsers"** button.

## [1.1.0] - 2026-12-05

### Added
- **Working-Set Memory Optimization:** Added `K32EmptyWorkingSet` trimming in `vault-app` after tray/decoy initialization to keep idle release working set strictly under `25 MB`.
- **Windows Native Toast Notifications:** Added `alerts::send_threat_toast` via `winrt-notification` when suspicious processes are frozen.
- **Browser Canary Decoy UI Toggle:** Added `vault_core::decoy::remove_chromium_decoy_profile` (with canary watermark safety check) and `list_browser_decoy_statuses`, wired to 1-click `[Plant Decoy]` / `[Remove Decoy]` and `[Run Safe Self-Test]` buttons in the dashboard.
- **Linux `fanotify` Backend Adapter:** Added `FanotifyConfig` and `LinuxFanotifyMonitor` implementing `TelemetryBackend` in `vault_engine::platform`.
- **Installer & Portable Packaging:** Added `packaging/XyrixSentinel.iss` (Inno Setup), `scripts/package-portable.ps1`, and `scripts/run-elevated-etw-test.ps1`.

## [1.0.0] - 2026-12-05

### Added
- **Phase 0:** Open-source GitHub repository scaffolding (`.github/workflows/ci.yml`, `release.yml`, templates, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`) and immutable OS critical process safelist (`vault_core::safelist`).
- **Phase 1:** Consumer vault discovery (`vault_core::discovery`) for Chromium browsers, Firefox, Discord, Telegram, Exodus, and MetaMask; backdated SQLite canary decoy generator (`Profile 99`) and zero-alloc-prefilter `VaultPathIndex` (`vault_core::decoy`).
- **Phase 2:** Real-time `Microsoft-Windows-Kernel-File` ETW listener (`vault_engine::etw_file`) with `QueryDosDeviceW` NT-to-Win32 path normalization, clean ETW shutdown, and `--log-only` diagnostic mode.
- **Phase 3:** `WinVerifyTrust` Authenticode verification with signer extraction, `(path, mtime, len)` SHA-256 caching (`vault_engine::trust`), and safelist-guarded `NtSuspendProcess` / `NtResumeProcess` / `TerminateProcess` + `.quarantined` relocation + SQLite incident logging (`vault_engine::responder`).
- **Phase 4:** Layer 2 ABE-bypass & browser debug-abuse guard (`vault_engine::etw_process`, `vault_core::rules`) catching headless/remote-debugging hijacks and cloned `--user-data-dir` launches, plus `mock-stealer --mode abe-debug`.
- **Phase 5:** Consumer system tray app (`tray.rs`), plain-English freeze alert modal (`alerts.rs`), and 3-tab `egui` dashboard (`dashboard.rs`) verified under `< 25 MB` idle RAM and `< 1%` idle CPU.
- **Phase 6:** Finalized documentation (`README.md`, `docs/ARCHITECTURE.md`, `docs/THREAT_MODEL.md`) and verified Windows release build (`cargo build --workspace --release`).
