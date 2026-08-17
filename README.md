# AI Response Comparator — Releases

This repository distributes signed Windows installers for [AI Response Comparator](https://www.jameslilwall.com), a desktop app for comparing answers from multiple AI providers against one prompt. It does not contain source code.

Each [release](../../releases) includes:

- `AI Response Comparator_<version>_x64-setup.exe` — NSIS installer (recommended)
- `AI Response Comparator_<version>_x64_en-US.msi` — MSI installer
- `.sig` files — minisign signatures verified by the app's built-in auto-updater
- `latest.json` — the update manifest the app checks against

Download and run the `.exe` to install or update manually. If you already have the app installed, it checks for updates automatically on launch.

---

Created by James Lilwall — [www.jameslilwall.com](https://www.jameslilwall.com)
