<h1 align="center">Xyrix Sentinel</h1>

<p align="center">
  <img src="assets/icon.png" alt="Xyrix Sentinel Icon" width="160" />
</p>

<p align="center">
  Xyrix Sentinel (Xyrix's Session Vault Guard) is a lightweight Windows tray shield that protects your browser cookies, saved passwords, Discord/Telegram tokens, and crypto wallets from infostealers — using decoy traps, real-time OS monitoring, and instant process freezing with zero kernel drivers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.8.2-0969da" alt="version 1.8.2" />
  <img src="https://img.shields.io/badge/Windows-supported-2ea44f?logo=windows&logoColor=white" alt="Windows supported" />
  <img src="https://img.shields.io/badge/Linux-fanotify%20adapter-2ea44f?logo=linux&logoColor=white" alt="Linux fanotify adapter" />
  <img src="https://img.shields.io/badge/Built%20with-Rust-dea584?logo=rust&logoColor=white" alt="Built with Rust" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Proprietary-0969da" alt="Proprietary License" /></a>
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9PPH2GTM41CH">
    <img src="https://img.shields.io/badge/Microsoft%20Store-Get%20Xyrix%20Sentinel-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Get it from Microsoft Store" />
  </a>
  <a href="https://github.com/SakithLomitha/Xyrix-Sentinel-Releases/releases/download/v1.8.2/XyrixSentinel.exe">
    <img src="https://img.shields.io/badge/Download-XyrixSentinel.exe%20(v1.8.2)-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download XyrixSentinel.exe" />
  </a>
  <a href="https://github.com/SakithLomitha/Xyrix-Sentinel-Releases/releases/download/v1.8.2/xyrix-sentinel-v1.8.2-windows-x64.zip">
    <img src="https://img.shields.io/badge/Download-Portable%20ZIP-0969da?style=for-the-badge" alt="Download Portable ZIP" />
  </a>
</p>

---

## Download & Quick Start (3 Steps)

1. **Download:** Install from **[Microsoft Store](https://apps.microsoft.com/detail/9PPH2GTM41CH)** *(recommended — signed by Microsoft, zero SmartScreen prompt)*, or click **[Download XyrixSentinel.exe (v1.8.2)](https://github.com/SakithLomitha/Xyrix-Sentinel-Releases/releases/download/v1.8.2/XyrixSentinel.exe)** / **[Portable ZIP](https://github.com/SakithLomitha/Xyrix-Sentinel-Releases/releases/download/v1.8.2/xyrix-sentinel-v1.8.2-windows-x64.zip)** on [Releases](https://github.com/SakithLomitha/Xyrix-Sentinel-Releases/releases).
2. **Launch:** Double-click **`XyrixSentinel.exe`** and click **Yes** when Windows asks for Administrator permission *(needed for Windows live file/process telemetry — no black console window opens)*.
3. **Protect:** You'll see a **Green Shield** icon in your taskbar tray:
   - **Left-click** the shield icon anytime to open the Dashboard.
   - Click **`Protect All Browsers`** to plant decoy traps inside Chrome, Edge, Brave, Vivaldi, Firefox, Discord, Telegram, and Exodus.
   - *(Optional Away Mode)* Click **`Lock Closed Vaults`** or **`Close Apps & Lock All`** when stepping away; when you click **`Turn Off & Restore All Sessions`**, original permissions and pre-lock login sessions are restored cleanly with zero re-login needed.

> Note: For direct GitHub `.exe` downloads, Windows SmartScreen may show *"Windows protected your PC"* on first run — click **More info → Run anyway** (or install from **[Microsoft Store](https://apps.microsoft.com/detail/9PPH2GTM41CH)** for a Microsoft-signed install).

---

## How It Works

Infostealer malware silently steals your logged-in accounts and wallets — **Xyrix Sentinel** stops both file theft and browser debug hijacks locally without slowing down your PC (`< 1 MB` idle RAM, `0%` idle CPU):

1. **Multi-App Canary Decoy Traps (`Layer 1`):**
   - Auto-discovers real vaults across Chrome, Edge, Brave, Vivaldi, Opera, Firefox, Discord (`leveldb`), Telegram (`tdata`), Exodus, and MetaMask (including Chromium `Cookies`, `Login Data`, `Web Data`, and `Local State`), while planting hidden canary traps (`Profile 99`, Firefox `xyrix99.canary`, Discord `leveldb_canary`, Telegram `tdata_canary`, Exodus `exodus.wallet.canary`) that browsers never show or use.
   - Watches decoy and real vault reads via Windows ETW (`Microsoft-Windows-Kernel-File`) with physical NTFS file-ID, hard-link, junction, and 8.3 short-path alias tracking.
2. **OS NTFS Vault Lock with Session Rollback (`Away Mode`):**
   - Locks closed app folders with Admin/SYSTEM-only Windows NTFS permissions (`ERROR_ACCESS_DENIED` for any non-admin reader) while storing a strictly Admin-only pre-lock session backup (`%PROGRAMDATA%\XyrixSessionVaultGuard\VaultState`) and tamper-resistant configuration (`%PROGRAMDATA%\XyrixSessionVaultGuard\Config\config.json`).
   - Turning Vault Lock off (**Turn Off & Restore All Sessions** / **Unlock & Restore Vaults** / tray **Exit**) gracefully closes any app opened while locked, restores original permissions, cleans stale SQLite `-wal`/`-shm` sidecars, and rolls back any reset `Local State`/`Cookies`/`Login Data` so websites stay signed in cleanly.
3. **App-Scoped Publisher Trust & LOLBin Guard:**
   - Scopes verified publishers (`Google LLC`, `Brave Software`, `Mozilla Corporation`, `Discord Inc.`, `Telegram FZ-LLC`, `Exodus Movement, Inc.`) strictly to their own folders.
   - Blocks script hosts and dual-use LOLBins (`powershell.exe`, `cmd.exe`, `wscript.exe`, `mshta.exe`, `curl.exe`, etc.) specifically on protected vault paths without affecting normal Windows usage.
3. **Hidden Browser Debug-Hijack Guard (`Layer 2`):**
   - Watches browser process launches via Windows ETW (`Microsoft-Windows-Kernel-Process`) to catch App-Bound Encryption bypasses (`--headless`, `--remote-debugging-port`, or suspicious `--user-data-dir` clones) while leaving normal browsing untouched.
4. **Freeze First & Ask Clearly:**
   - Before an untrusted process can continue reading or exfiltrating secrets, Xyrix Sentinel freezes it via `NtSuspendProcess`, turns the tray icon **Red**, sends a Windows notification, and shows clear choices:
     - **`Kill & Block`** — terminates the program, moves it to Quarantine, and logs the incident.
     - **`Allow Once`** — resumes it for this run only.
     - **`Always Allow`** — adds its SHA-256 hash to Trusted Apps and resumes it (live-reloaded immediately without restarting).
   - **OS Anti-Bricking Safelist:** Core Windows processes (`lsass.exe`, `csrss.exe`, `svchost.exe`, `explorer.exe`, Windows Defender, PID `0`/`4`, and Xyrix Sentinel itself) can **never** be paused or killed.

---

## Architecture Summary

```text
+-------------------------------------------------------------------+
| Layer 1: File & Decoy ETW (Microsoft-Windows-Kernel-File)         |
|  -> DosDeviceMapper (\Device\HarddiskVolumeX -> C:\)              |
|  -> Zero-alloc fast_prefilter + live RwLock<VaultPathIndex>       |
+---------------------------------+---------------------------------+
                                  |
                                  v
+---------------------------------+---------------------------------+
| Trust Engine & App-Scoped Safelist                                |
|  -> safelist::evaluate_vault_process_protection (LOLBin/Scoped)   |
|  -> WinVerifyTrust + SHA-256 cache + live ConfigSync reload       |
+---------------------------------+---------------------------------+
                                  |
+---------------------------------+---------------------------------+
| Layer 2: Process ETW (Microsoft-Windows-Kernel-Process)           |
|  -> Rule A: Headless / Remote-Debug Hijack                        |
|  -> Rule B: Suspicious Profile Clone (--user-data-dir)            |
+---------------------------------+---------------------------------+
                                  |
                                  v
+---------------------------------+---------------------------------+
| Responder & Consumer Desktop UI (XyrixSentinel.exe)               |
|  -> NtSuspendProcess -> Toast + Alert Modal -> Kill & Block       |
|  -> System Tray + 3-Tab egui Dashboard + SQLite Incident History  |
+-------------------------------------------------------------------+
```

---

<details>
<summary><strong>For Developers: Workspace Crates, Build from Source & Safe CLI Self-Tests</strong></summary>

### Workspace Crates

| Crate | Purpose |
| --- | --- |
| `crates/vault-core` | Shared config/incidents, app-scoped safelist & LOLBin rules, vault discovery, multi-app decoy generator |
| `crates/vault-engine` | User-mode ETW file/process listeners, `WinVerifyTrust` Authenticode verifier, NTFS Vault Lock, `NtSuspendProcess` responder |
| `crates/vault-app` | `XyrixSentinel.exe`: system tray icon, native toast + `egui` alert modal, 3-tab dashboard, live config reload |
| `crates/mock-stealer` | Harmless local Red-Team self-test binary (`--mode decoy-read` & `--mode abe-debug`) |

### Building from Source (Windows)

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace --release
```

### Safe Self-Test & CLI Modes

```powershell
# 1. Discover installed browser/app vaults & verify temporary SQLite decoys (no elevation needed)
.\target\release\XyrixSentinel.exe --dry-run-discovery

# 2. Measure idle tray shield memory & CPU budget (< 25 MB RAM, < 1% CPU)
.\target\release\XyrixSentinel.exe --measure-idle

# 3. Simulated freeze -> alert modal -> Kill & Block -> SQLite incident log
.\target\release\XyrixSentinel.exe --simulate-alert --auto-kill-test

# 4. Open the 3-tab egui dashboard directly
.\target\release\XyrixSentinel.exe --dashboard

# 5. Check the release update endpoint from CLI
.\target\release\XyrixSentinel.exe --check-update

# 6. Restore all Vault Lock permissions and remove canary decoys
.\target\release\XyrixSentinel.exe --reset-protections

# 7. Live ETW diagnostic mode (run in Administrator PowerShell)
.\target\release\XyrixSentinel.exe --log-only
.\target\release\mock-stealer.exe --mode decoy-read
.\target\release\mock-stealer.exe --mode abe-debug
```

### Auto-Update Endpoint

- Every tagged release (`v*`) publishes an `update.json` manifest asset (`https://github.com/SakithLomitha/Xyrix-Sentinel-Releases/releases/latest/download/update.json`).
- Xyrix Sentinel checks this endpoint automatically (or on **Check Updates** in Dashboard/Tray), verifies the downloaded `.exe` against `sha256`, and applies the update cleanly without restarting the PC.

### Packaging & Release Distribution

- Tagged GitHub Releases (`v*`) automatically build Windows x64 binaries (`XyrixSentinel.exe` + portable `.zip` + `.sha256`) via [.github/workflows/release.yml](.github/workflows/release.yml).
- Local portable zip packaging: [scripts/package-portable.ps1](scripts/package-portable.ps1)
- Local development self-signing helper: [scripts/sign-local-dev.ps1](scripts/sign-local-dev.ps1)
- Inno Setup installer script: [packaging/XyrixSentinel.iss](packaging/XyrixSentinel.iss)
- Elevated Administrator ETW verification helper: [scripts/run-elevated-etw-test.ps1](scripts/run-elevated-etw-test.ps1)

</details>

---

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Threat Model](docs/THREAT_MODEL.md)
- [Security Policy](SECURITY.md)
- [Contributing](CONTRIBUTING.md)

## License

Licensed under the [MIT License](LICENSE).
