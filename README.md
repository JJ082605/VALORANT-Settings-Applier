<div align="center">

# VALORANT Settings Applier

**VALORANT Settings Applier: copy your settings from one Riot account to another on the same Windows PC.**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![CustomTkinter](https://img.shields.io/badge/GUI-CustomTkinter-1F6AA5)
![Windows](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white)
![PyInstaller](https://img.shields.io/badge/build-PyInstaller-4B8BBE)
![CI](https://github.com/JJ082605/VALORANT-Settings-Applier/actions/workflows/ci.yml/badge.svg)

</div>

A small desktop app that copies your VALORANT settings (sensitivity, crosshair, keybinds, HUD) from one Riot account to another. Capture a profile on one account, switch accounts, and apply it.

**It never asks for your Riot password.** It uses the Riot Client that's already open and signed in on your PC, through the client's local lockfile.

## ✨ Features

- **Capture**: save the signed-in account's settings as a named profile.
- **Apply**: copy a profile onto the current account. The current settings are backed up first, and the app reads them back afterwards to check that the change worked.
- **Restore last backup**: undo the last apply for this account.
- **Account check**: before each step it re-checks who is signed in, and stops if the account changed since you clicked Refresh.
- **VALORANT running warning**: asks you to close the game before applying, since it may overwrite the new settings.
- **No password, no secrets on disk**: the lockfile password and tokens stay in memory and are removed from the log.

## ⚙️ How it works

```
 Riot Client (running, signed in)
   │ writes %LOCALAPPDATA%\Riot Games\Riot Client\Config\lockfile
   │         (local port + random per-session password)
   ▼
 riot_client.py ── reads lockfile ──► https://127.0.0.1:<port>
   │                                   • who is signed in
   │                                   • short-lived sign-in token
   ▼
 preferences.py ── token ──► player-preferences-euc1.pp.sgp.pvp.net
                              (read / save account settings, like the game does)
```

The lockfile password only works for connections from your own PC (`127.0.0.1`) and is **not** your Riot password. All network code is in two small files you can check yourself:

- [`riot_client.py`](src/valo_settings/riot_client.py) reads the lockfile and the signed-in account.
- [`preferences.py`](src/valo_settings/preferences.py) reads and writes settings.

Requests skip any system proxy, so the lockfile password and tokens never pass through one.

### Usage

1. Sign in to account A in the Riot Client and click **Capture**. This saves A's settings as a named profile.
2. Switch to account B in the Riot Client and click **Refresh**.
3. Select the profile and click **Apply**.
4. Changed your mind? Click **Restore last backup**.

## ⚠ Caveats

- This uses **unofficial, undocumented** Riot Client endpoints, the same ones other open-source settings tools use. Riot could change or block them at any time. Use at your own risk, and see Riot's Terms of Service.
- Close VALORANT before applying, or the game may overwrite the new settings.
- Graphics and video settings are stored on your PC, not your account, so they're already shared between accounts and aren't touched.
- Windows only, because VALORANT is Windows only.

## 🚀 Getting started

### Install

Download `ValoSettings.exe` from [Releases](../../releases) and run it.

Some antivirus programs flag PyInstaller-built `.exe` files by mistake. If you'd rather not trust the download, build it yourself (below).

The `.exe` isn't code-signed, so Windows may warn you:
- **"Windows protected your PC"** (SmartScreen): click **More info → Run anyway**.
- **"An Application Control policy has blocked this file"** or the app silently won't open: **Smart App Control** is on. It blocks all unsigned apps, and there's no per-app exception. Run from source instead (below).

### Build from source

Requires Python 3.11+ with Tk.

```bash
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
python -m valo_settings          # run
pytest -q                        # tests (run anywhere, no Riot Client needed)
pyinstaller --onefile --windowed --name ValoSettings --collect-data customtkinter --paths src scripts/launcher.py
```

The `.exe` is written to `dist/`. CI runs the tests on Windows and Ubuntu (Python 3.11 and 3.12) and builds the `.exe` for tagged releases.

### Checking the endpoints

`python scripts/probe.py` (with the Riot Client signed in) prints which local endpoints respond, without changing anything.

### Where data is stored

`%APPDATA%\ValoSettings\`
- `profiles\<name>.json`: your saved profiles
- `backups\<account-id>\`: automatic backups, newest 10 per account
- `log.txt`

## 📁 Project layout

```
VALORANT-Settings-Applier/
├── src/valo_settings/
│   ├── __main__.py         # entry point (python -m valo_settings)
│   ├── app.py              # CustomTkinter window: Capture / Apply / Restore
│   ├── applier.py          # capture, apply, restore flow (no UI, testable)
│   ├── riot_client.py      # lockfile reader + signed-in account lookup
│   ├── preferences.py      # read/save settings on Riot's settings server
│   ├── profiles.py         # profile and backup files
│   ├── paths.py            # %APPDATA%\ValoSettings data folder
│   ├── logging_setup.py    # file log with secret redaction
│   └── errors.py           # user-facing error types
├── scripts/
│   ├── launcher.py         # PyInstaller entry script
│   └── probe.py            # read-only endpoint check
├── tests/                  # pytest suite with a sample settings fixture
├── docs/                   # release checklist, design spec and plan
├── .github/workflows/ci.yml  # tests + .exe build/release
└── pyproject.toml
```
