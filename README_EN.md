# Kindle Paperwhite 2 MessageBoard & Wi-Fi Todo

**English** | [简体中文](README.md)

[![Version](https://img.shields.io/badge/version-v1.0.2-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2011%20%2B%20KOReader-lightgrey.svg)](#deliverables)

![Kindle-PW2-MessageBoard-Todo Preview](assets/preview.svg)

Turn a **Kindle Paperwhite 2 (firmware 5.12.2.2)** into a **Wi-Fi updatable e-ink sleep-screen message board** and a **clickable offline KOReader todo list**:
- **Sleep-Screen Message Board**: Customizable layout (1–30 rows, Windows fonts, 12–120 px, portrait/landscape) pushed over **local Wi-Fi** or **USB storage**, with safe one-click original cover restore.
- **KOReader Offline Clickable Todo Plugin**: Tap items directly on your Kindle to strike through / undo offline; push new todo batches from Windows over local Wi-Fi while preserving all existing items and completion states.

> Split from the original all-in-one repository. Looking for the Kindle DX tools?
> - **Kindle DX Extended Monitor**: [Kindle-DX-Monitor](https://github.com/hanzhongyuan/Kindle-DX-Monitor)
> - **Kindle DX Sleep-Screen Message Board**: [Kindle-DX-MessageBoard](https://github.com/hanzhongyuan/Kindle-DX-MessageBoard)

## Deliverables

| File | Description |
| --- | --- |
| **`KindlePaperwhite2MessageBoard.exe`** | Windows GUI app: edit & preview cover, USB/Wi-Fi cover push & restore, Wi-Fi todo push |
| **`KindlePaperwhite2Todo.zip`** | Reproducible KOReader plugin package (`kindletodo.koplugin`) with tap-to-complete, compact mode, and Wi-Fi inbox |

## Quick Start

1. Download the latest release from **[Releases](https://github.com/hanzhongyuan/Kindle-PW2-MessageBoard-Todo/releases)** (or **Code → Download ZIP**) and extract the full folder.
2. Follow the setup guides (in Chinese):
   - [PW2 Sleep-Screen Message Board Guide (Jailbreak, linkss & Wi-Fi pairing)](docs/PAPERWHITE2_MESSAGEBOARD.zh-CN.md)
   - [PW2 Offline Todo Plugin Guide (KOReader & `KindlePaperwhite2Todo.zip`)](docs/PAPERWHITE2_TODO.zh-CN.md)
3. Keep your PC and awakened Kindle on the same local Wi-Fi (USB unplugged), then use **`KindlePaperwhite2MessageBoard.exe`** to **Wireless Send** covers or **Push Todo** batches (up to 200 items per batch, 300 chars/item, automatic duplicate batch deduplication).

> Note: Wireless features connect strictly over local LAN on explicit user action — no cloud servers, no remote wake, no background daemons.

## Build & Test

```powershell
# Build Windows GUI and KOReader plugin ZIP
.\scripts\build-windows-app.ps1
.\scripts\build-pw2-todo.ps1

# Run Python offline tests
.\.venv\Scripts\python.exe -m unittest discover -s scripts -p 'test_*.py' -v

# Run Windows layout, UI & todo push offline checks
.\scripts\test-messageboard-layout.ps1
```

## License

Released under the [MIT License](LICENSE). Third-party projects (NiLuJe `linkss`, KOReader, Paramiko, Pillow) remain subject to their respective licenses.
