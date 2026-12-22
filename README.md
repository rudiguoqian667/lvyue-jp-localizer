# Lüyue — JP Server Localizer

A Chinese localization tool for the Japan PC client of Azur Promilia. Double-click the executable to open the graphical interface — no Python or .NET runtime installation required.

## 1. What It Does

It replaces in-game text, launch strings, static UI text, and fonts inside the JP client with Simplified or Traditional Chinese. The core technique is **equal-length replacement + CRC32 balancing**: modified files keep the same size, whole-package CRC32, and per-section CRC32 as the originals, without touching the YooAsset manifest or executable files.

- Bundles both Simplified and Traditional Chinese language packs; install one at a time and switch anytime (the old backup is auto-restored before switching).
- Three ways to obtain a language pack: community update sources, offline ZIP import, or extraction from a CN client (Simplified only).
- Auto-backup of original files with SHA-256 records before applying; auto-rollback on failure; one-click restore to the original Japanese state.
- On-the-fly font subsetting to fit the JP client's font slots.

## 2. Quick Start

1. Fully quit the JP game and launcher (including the background tray process).
2. Double-click the executable to open the GUI.
3. Under the JP Client section, click Auto Detect, or manually enter the JP install directory (`AZUPRO_JP` or `AzurPromiliaJP_Data`).
4. Under Community Sources, click Check for Updates, select the Simplified or Traditional source, then click Download & Install Selected Source.
5. Under Local Language Pack, confirm it is ready, then click Apply to JP Client and follow the prompts.
6. After applying, click Verify Patch or Full Audit; to revert, click the orange Restore Japanese Original button.

Before any game update, click Restore Japanese Original first, then re-apply after the official update completes.

## 3. Interface Overview

The interface follows a game-launcher style: a deep-blue starfield banner with official Azur Promilia Kibo artwork, on blue-gradient cards. The four sections are arranged top-to-bottom in usage order:

| Section | Purpose |
|---|---|
| JP Client | Enter/detect the JP client path; click Check to verify |
| Community Sources | Check for the latest language packs; download and install Simplified or Traditional |
| Local Language Pack | Import an offline pack, verify, extract from a CN client, open the working directory |
| Actions | Apply, verify, audit, restore |

At the bottom are a live progress bar, a collapsible run log, and risk notices.

## 4. Community Language Sources

Two community sources are built in (configured in `config/sources.json`):

| Source ID | Language | Origin |
|---|---|---|
| `tuz1sa_jp2cn` | Simplified Chinese | AzurPromiliaJP2CN (JP-server CN patch, GitHub) |
| `idiotbaka_jp2tc` | Traditional Chinese | AzurPromiliaJP2TC (JP-server TC patch, GitHub) |

The tool only downloads the archive, verifies the SHA-256 provided by the GitHub Release, extracts it, and pulls out the `LanguagePack` — **it never executes any program inside the archive**.

### Updating sources (config-only, no rebuild needed)

To add a source or adjust version rules, edit only `config/sources.json` — the program is untouched. Each source supports:

| Field | Meaning |
|---|---|
| `id` | Unique identifier |
| `name` | Display name in the GUI |
| `language` | `CN` for Simplified / `TC` for Traditional |
| `api_url` / `html_url` | GitHub release API and release page |
| `asset_regex` | Regex to pick the archive from release assets |
| `version_regex` | Regex to extract the version number |
| `pack_dir_hint` | Relative path of `LanguagePack` inside the archive |

If the GitHub API returns 403 (anonymous rate limit: 60 requests/hour), set `personal_access_token` at the top level of the config with a personal access token, or retry later.

## 5. Command Line

Besides the GUI, the exe supports a command line; the main commands provide structured output with `--json`. Replace `APP` with the executable filename:

```
APP                          No arguments: open the GUI
APP sources                   List community sources
APP check-update              Check for updates
APP download <source_id>       Download and install a language pack
APP pack-info                  Show language pack info
APP apply --jp "D:\AZUPRO_JP"  Apply to the JP client
APP verify --jp "D:\AZUPRO_JP" Verify patch integrity
APP audit  --jp "D:\AZUPRO_JP" Full audit
APP restore --jp "D:\AZUPRO_JP" Restore Japanese original
APP import-pack <zip-or-dir>   Import an offline language pack
```

You can also download and apply in one step:

```
APP sync --source tuz1sa_jp2cn --jp "D:\AZUPRO_JP"
```

## 6. Working Directory

The default working directory is the folder containing the executable, where the following are created:

- `LanguagePack/` — the current language pack
- `Backup/` — original backups before applying (**do not delete**)
- `config.json` — remembered paths and settings
- `.downloads/` — download cache

Place the executable in a writable directory (e.g. `D:\LuyueLocalizer\`), not in `C:\Program Files\`.

## 7. Risks

- This tool only localizes the client's visible text and fonts locally; it does **not** bypass anti-cheat, modify game values, or circumvent payments.
- Modifying the client may still violate the game's terms of service; you bear the risk of bans or account restrictions.
- Restore before any game update; the tool does not guarantee permanent compatibility with all future versions.
- Text, fonts, and assets inside the language pack are copyrighted by the original developer/publisher.

## 8. Source & License

This tool is adapted from the open-source project `AzurPromiliaCNPatch` (.NET 8 / WPF, MIT). Only the branding and interface title were changed; the core localization logic and license notice remain intact. The license notice is embedded in the program and can be viewed via the Licenses button in the top-right of the interface.
