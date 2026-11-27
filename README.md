# ONE Launcher — Releases

Official binary releases and installers for **ONE Launcher**, a modern Minecraft launcher built by **REDSOUTH Studio** with Tauri v2, React, TypeScript, and Rust.

> This repository hosts compiled releases and installers for Windows and Linux.

---

## Download

Go to the [**Releases**](https://github.com/REDSOUTH/one-launcher-releases/releases/latest) page and download the package for your system:

### Windows (x64)
- **Installer (`.exe`)**: `*-setup.exe` *(Recommended)*
- **MSI Installer (`.msi`)**: `*.msi`
- **Portable (`.zip`)**: `*_windows-portable.zip` (extract and run `one-launcher.exe`, no installation required)

> **Note:** On first launch, Windows SmartScreen may show a warning because the executable is not yet code-signed. Click **More info → Run anyway** to proceed.

### Linux (x64)
- **AppImage**: `*.AppImage` (`chmod +x *.AppImage` and run)
- **Debian / Ubuntu**: `*.deb`
- **Fedora / RHEL**: `*.rpm`
- **Portable (`.zip`)**: `*_linux-portable.zip`

---

## Features

- **Multi-Loader Support**: Vanilla, Fabric, Quilt, Forge (legacy & modern), and NeoForge with automatic Java runtime management (Temurin / custom Java).
- **Accounts**: Microsoft, **REDSOUTH Account** (with `authlib-injector`), and Local/Offline profiles.
- **Skins (Wardrobe)**: Interactive 3D skin & cape viewer (`skin3d`), local per-account skin library, and direct syncing for Microsoft and REDSOUTH accounts.
- **Instance Customization**: 200 built-in Minecraft block icons with gradient backgrounds or custom PC images.
- **Content Browser**: Search, install, and update mods, shaders, and resource packs from Modrinth and CurseForge.
- **Discord Rich Presence**: Optional launcher and in-game status integration.

---

## Reporting Issues

If you encounter a bug or crash during the Beta, please open an [Issue](https://github.com/REDSOUTH/one-launcher-releases/issues) in this repository and attach your launcher logs from:
- **Windows**: `%APPDATA%\one-launcher\logs\`
- **Linux**: `~/.local/share/one-launcher/logs/`

---

## Credits & Acknowledgments

- **Isometric Mini Blocks** by [7eventy7](https://github.com/7eventy7/isometric-mini-blocks) — [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- **LightyLauncherLib** by [Hamadi](https://github.com/Lighty-Launcher/LightyLauncherLib) — MIT License
- **authlib-injector** by [yushijinhun](https://github.com/yushijinhun/authlib-injector)
- **skin3d** & **Three.js**
- **Tauri**, **React**, **Tailwind CSS**, **Radix UI**, **Lucide Icons**

*Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.*
