# JARVIS MAX — Releases

This repo hosts the public **release downloads** for [JARVIS MAX](https://github.com/aliakbarhyder/JARVIS-MAX), a voice-first AI desktop assistant.

## Download

Grab the installer for your platform from the [latest release](https://github.com/aliakbarhyder/JARVISMAX-releases/releases/latest):

| Platform | File |
|---|---|
| macOS (Apple Silicon) | `JARVIS_*_aarch64.dmg` |
| Windows (x64) | `JARVIS_*_x64-setup.exe` |
| Linux | `JARVIS_*_amd64.AppImage` / `.deb` / `.rpm` |

> [!IMPORTANT]
> **Only download the installer (`.dmg`, `.exe`, `.AppImage`, `.deb`, `.rpm`). The `.zip`, `.tar.gz`, and `.sig` files are auto-update packages — the JARVIS app downloads those itself. You don't need them.**

## Auto-updates

Installed copies of JARVIS check this repo's latest release for updates. The updater files (`latest.json`, `.tar.gz`/`.zip` bundles, `.sig` signatures) must stay published for updates to work — please don't delete them.

## Requirements

- A JARVIS MAX licence
- An AI provider API key (Gemini, OpenRouter, Anthropic, etc.)
- macOS 13.5+ / Windows 10+ / Linux (X11 or Hyprland)

Source code lives in the private [JARVIS-MAX](https://github.com/aliakbarhyder/JARVIS-MAX) repo. Questions or bug reports: open an issue here or contact the maintainer.
