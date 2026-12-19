<div align="center">

# Wenyin Community

**Open-source localization · Cross-platform builds · Automated releases**

[![ZedG](https://img.shields.io/github/v/release/WenYin-Community/ZedG?style=flat-square&label=ZedG)](https://github.com/WenYin-Community/ZedG/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/WenYin-Community/ZedG/total?style=flat-square)](https://github.com/WenYin-Community/ZedG/releases)
[![Stars](https://img.shields.io/github/stars/WenYin-Community/ZedG?style=flat-square)](https://github.com/WenYin-Community/ZedG/stargazers)
[![License](https://img.shields.io/github/license/WenYin-Community/ZedG?style=flat-square)](https://github.com/WenYin-Community/ZedG/blob/main/LICENSE)

</div>

## 🚀 Featured

### [ZedG — Simplified Chinese build of Zed](https://github.com/WenYin-Community/ZedG)

A localized build of the Zed editor with a fully automated AI translation pipeline, continuously rebuilt from upstream releases for Windows, Linux, and macOS.

- 📦 [Download the latest release](https://github.com/WenYin-Community/ZedG/releases/latest)
- 📖 [Installation guide](https://github.com/WenYin-Community/ZedG#download--install)
- 🤝 [Contributors welcome](https://github.com/WenYin-Community/ZedG#招募共同维护者) — join the organization for push access

## 📦 Packaging & Distribution

| Repository | Purpose |
|---|---|
| [scoop-zedg](https://github.com/WenYin-Community/scoop-zedg) | Windows Scoop bucket |
| [homebrew-zedg](https://github.com/WenYin-Community/homebrew-zedg) | macOS Homebrew tap |
| [zed-globalization](https://github.com/WenYin-Community/zed-globalization) | AUR / COPR packaging source |
| [hokeshi-pkgs](https://github.com/WenYin-Community/hokeshi-pkgs) | Personal RPM & Pacman package repository |
| [xapps](https://github.com/WenYin-Community/xapps) | Single-package deb / rpm / AppImage builds for superlight, velocitty and unfold (amd64 + arm64; per-project releases, daily upstream tag checks) |

## 🛠 Other Projects

**Linux & Fedora tools**

- **[fedora-copa](https://github.com/WenYin-Community/fedora-copa)** — A Copr package assistant for the Fedora / DNF5 ecosystem, with a paru/yay-like search and install experience.
- **[isomaster](https://github.com/WenYin-Community/isomaster)** — Graphical CD/ISO image editor for Linux and BSD.
- **[rh-anaconda-installer](https://github.com/WenYin-Community/rh-anaconda-installer)** — Anaconda installer packages and build tooling for Fedora and RHEL-based distributions.
- **[discuz-410](https://github.com/WenYin-Community/discuz-410)** — Community-maintained Discuz! fork updated for modern PHP environments.
- **[discuz-2.5-sp1-php85](https://github.com/WenYin-Community/discuz-2.5-sp1-php85)** — Classic Discuz! 2.5F SP1 BBS ported to PHP 8.5 + MySQL 5.7.

**Localization & translation**

- **[NsCDE](https://github.com/WenYin-Community/NsCDE)** — Simplified Chinese localization of the NsCDE desktop environment.
- **[sourcebans180](https://github.com/WenYin-Community/sourcebans180)** — Chinese-localized SourceBans++ web theme built on Microsoft Fluent Design.
- **[Sourcemod-Plugins-Chinese](https://github.com/WenYin-Community/Sourcemod-Plugins-Chinese)** — SourceMod plugins for Chinese language support.
- **[Index-Translate](https://github.com/WenYin-Community/Index-Translate)** — Full project copy with a Cloudflare Workers translation proxy (API-key auth + SSE streaming).

**Themes & desktop**

- **[Ocean-P6](https://github.com/WenYin-Community/Ocean-P6)** — Ocean-themed SDDM login theme for KDE Plasma 6.
- **[Lavanda-kde-theme](https://github.com/WenYin-Community/Lavanda-kde-theme)** — Clean and concise KDE Plasma 6 theme.
- **[Lavanda-gtk-theme](https://github.com/WenYin-Community/Lavanda-gtk-theme)** — Elegant GTK 2/3/4 and GNOME Shell theme.

**Wayland & system**

- **[NsCDE-Wayland](https://github.com/WenYin-Community/NsCDE-Wayland)** — Run the original FvwmScript NsCDE ecosystem unmodified on the stock labwc compositor (Wayland-native, no Xwayland, no fork).
- **[open-vm-tools-wayland](https://github.com/WenYin-Community/open-vm-tools-wayland)** — open-vm-tools branch with a native Wayland backend (copy/paste, drag & drop, file transfer).
- **[wayfire](https://github.com/WenYin-Community/wayfire)** — Mirror of the modular, extensible Wayland compositor.
- **[networkmgr](https://github.com/WenYin-Community/networkmgr)** — Mirror of the Python GTK3 network manager for FreeBSD / GhostBSD.

**Developer tools**

- **[zed-sync](https://github.com/WenYin-Community/zed-sync)** — Bidirectional Zed settings and extension-list sync for GitHub Gist and WebDAV, with a native Tauri window and platform installers.
- **[deveco-code-linux](https://github.com/WenYin-Community/deveco-code-linux)** — Linux x64 build of DevEco Code for HarmonyOS development with the official Command Line Tools.
- **[dsh-purge](https://github.com/WenYin-Community/dsh-purge)** — Community mirror preserving branches, tags and full history after upstream removal.

**Web & templates**

- **[wenyin-community.github.io](https://github.com/WenYin-Community/wenyin-community.github.io)** — Official community website, built with Bootstrap 5 with bilingual support.
- **[hexo-template](https://github.com/WenYin-Community/hexo-template)** — Clean and customizable Hexo blog template.

## ⚡ Quick Install (ZedG)

**Windows (Scoop)**

```powershell
scoop bucket add zedg https://github.com/WenYin-Community/scoop-zedg
scoop install zedg
```

**macOS (Homebrew, Apple Silicon)**

```bash
brew tap WenYin-Community/zedg
brew install --cask zedg
```

**Arch Linux (AUR)**

```bash
yay -S zedg
```

**Fedora / RHEL (COPR)**

```bash
sudo dnf copr enable ruojiner/zedg
sudo dnf install zedg
```

## 🌐 About

- Website: [wenyinos.com](https://wenyinos.com)
- Email: [admin@wenyinos.com](mailto:admin@wenyinos.com)

---

<div align="center">
<sub>Automation that makes open source work better for Chinese users.</sub>
</div>
