<p align="center">
  <img src="docs/logo.svg" width="620" alt="Recycle Tray">
</p>

**The Windows Recycle Bin, right in your system tray.**

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/) [![Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square)](https://www.microsoft.com/windows/) [![Latest release](https://img.shields.io/github/v/release/Sanceilaks/recycle-tray-rs?style=flat-square)](https://github.com/Sanceilaks/recycle-tray-rs/releases/latest) [![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal.svg)](https://github.com/Sanceilaks/made-in-russia-badge)

[Download](#download) · [Usage](#usage) · [Start with Windows](#start-with-windows) · [Build from source](#build-from-source)

A small Rust reimplementation of [recycle-tray](https://github.com/isc30/recycle-tray). Keep the Recycle Bin accessible without keeping an icon on your desktop.

<p align="center">
  <img src="./assets/prev.png" alt="Recycle Tray screenshot" />
</p>

## Features

- Adds a Recycle Bin icon to the system tray.
- Opens the Recycle Bin in Windows Explorer.
- Empties the Recycle Bin from the tray menu.
- Exits directly from the tray menu.

**Platform:** Windows only. The published release targets x86_64 Windows (MSVC).

## Download

1. Open the [latest release](https://github.com/Sanceilaks/recycle-tray-rs/releases/latest).
2. Download the Windows ZIP archive and extract it.
3. Launch `recycle-tray-rs.exe`.

## Usage

Right-click the tray icon to access its menu:

| Action | Description |
| --- | --- |
| Open | Open the Recycle Bin in Explorer. |
| Empty | Permanently empty the Recycle Bin without confirmation. |
| Exit | Close Recycle Tray. |

> [!CAUTION]
> The **Empty** action does not show a confirmation dialog.

## Start with Windows

1. Press **Win + R**.
2. Enter `shell:startup` and press Enter.
3. Create a shortcut to `recycle-tray-rs.exe` in the folder that opens.

## Build from source

On Windows, with the Rust MSVC toolchain and its required build tools installed:

```powershell
git clone https://github.com/Sanceilaks/recycle-tray-rs.git
cd recycle-tray-rs
cargo build --locked --release
.\target\release\recycle-tray-rs.exe
```

## Credits

Inspired by [isc30/recycle-tray](https://github.com/isc30/recycle-tray), reimplemented in Rust.
