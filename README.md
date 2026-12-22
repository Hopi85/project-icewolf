<div align="center">

<img src="setup/assets/logo512.png" alt="Icewolf logo" width="150">

# Project Icewolf

**A private, fast and debloated browser with a frost-blue look.**<br>
Built on the LibreWolf engine. No telemetry, no AI, no accounts, no clutter.

![Platform: Windows](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-1f6feb)
![Engine: LibreWolf](https://img.shields.io/badge/engine-LibreWolf-3d8bfd)
![License: MPL 2.0](https://img.shields.io/badge/license-MPL%202.0-0b3d91)
![Telemetry: none](https://img.shields.io/badge/telemetry-none-2ea043)

**[⬇ Download the latest version](../../releases/latest)**

<sub>Want a video downloader built in? Check out the <a href="https://github.com/Hopi85/project-icewolf-getem"><b>Getem Edition</b></a>.</sub>

</div>

---

## ❄ Why Icewolf?

Most browsers send usage data home, push accounts and AI features, and fill the start page with news and sponsored tiles. Icewolf takes the privacy-focused **LibreWolf** browser and strips it down even further:

| | |
|---|---|
| 🔒 **Zero telemetry** | Built out of the engine by LibreWolf and locked off a second time by Icewolf. |
| 🧹 **Debloated** | No AI, no Mozilla account or Sync, no password manager, no translation, no Pocket, no promos. |
| 🛡 **Ad & tracker blocking** | uBlock Origin built in, strict tracking protection, HTTPS-only, encrypted DNS. |
| 🔍 **DuckDuckGo** | Default search, straight from the address bar. |
| 🧊 **Empty start page** | Just the Icewolf logo. No shortcuts, sponsors, news or ads. |
| 🌙 **Dark mode** | One click in the main menu. |
| 🔥 **Forget button** | A flame in the toolbar wipes your recent browsing data. |
| 💼 **Portable version** | Runs from any folder or USB stick, no installation needed. |
| 🔄 **Automatic updates** | New LibreWolf security updates are checked, verified and installed automatically. |

---

## ⬇ Download & install

Go to **[Releases](../../releases/latest)** and pick one:

| File | For |
|---|---|
| `IcewolfSetup-v<version>.exe` | **Installer**: installs Icewolf with a Start menu entry and automatic updates. |
| `IcewolfPortable-v<version>.zip` | **Portable**: extract anywhere and start `Icewolf.exe`. Nothing is installed. |

> **"Windows protected your PC"?** The setup isn't code-signed (a certificate costs money), so Windows warns about it. Click **More info → Run anyway**. On PCs with Windows 11 *Smart App Control* switched on, unsigned programs are blocked outright and Icewolf can't run there until it has a code-signing certificate. Each file has a `.sha256` checksum so you can check that your download wasn't altered.

**Import your bookmarks** from Chrome, Edge, Brave, Opera or Vivaldi: *Settings → General → Import browser data*.

---

## 🎬 Looking for a video downloader? Get the Getem Edition

**[Project Icewolf – Getem Edition](https://github.com/Hopi85/project-icewolf-getem)** is the same Icewolf browser with **Getem** built in, a video search and download tool.

| | |
|---|---|
| <img src="https://img.shields.io/badge/G-e3242b?style=flat" height="20" alt="G"> **One-click button** | On a video page (YouTube, TikTok, …), click the red **G** in the toolbar and the video goes straight into Getem's download queue. |
| 📑 **Getem in a tab** | Search and manage your downloads inside an Icewolf tab, no extra window needed. |
| 💾 **Same choices** | Installer or portable version, with all the privacy and debloat features of this repository. |
| 🐍 **Requirement** | Python 3.11+ (Getem sets up its download components on first start). |

This repository stays the **plain browser**, without any download tool. Pick whichever fits you:

| | Project Icewolf | Getem Edition |
|---|:---:|:---:|
| Private, debloated browser | ✅ | ✅ |
| uBlock Origin, DuckDuckGo, empty start page | ✅ | ✅ |
| Installer & portable version | ✅ | ✅ |
| Built-in video downloader (Getem) | – | ✅ |
| Needs Python | – | only for Getem |

**[➜ Go to the Getem Edition](https://github.com/Hopi85/project-icewolf-getem)**

---

## 🧹 What's removed

| Area | Status |
|---|---|
| Telemetry | Removed by LibreWolf and locked off by Icewolf (Glean, studies, crash reports, region lookup, attribution) |
| Mozilla account / Sync | Removed: disabled, locked and hidden |
| Password manager & autofill | Removed: disabled, locked and hidden |
| AI | Removed: chatbot, link previews, smart tab groups, AI history search, Google Lens |
| Start page & new tab | Empty except for the Icewolf logo |
| Translation, "More tools", default-browser prompt | Removed and hidden |
| Other bloat | Firefox View, Pocket, screenshots, shopping checker, Reader View, promos, push notifications, autostart |
| Branding | Icewolf everywhere: window, taskbar, About, Settings and Windows prompts |

Telemetry, ads and AI settings are **locked**, so updates can't bring them back. Everything else can be changed in the settings, and your choice is kept.

---

## 🛡 Privacy & security

- **Blocking:** uBlock Origin (with malware and phishing lists) plus strict tracking protection.
- **Connections:** HTTPS-only mode, encrypted DNS (Quad9), no WebRTC IP leaks, TLS 1.2+.
- **Hardening:** strict certificate pinning, no JavaScript in PDFs, add-ons injected by other programs are blocked.
- **Fingerprinting:** Firefox's fingerprinting protection is on. LibreWolf's stricter "resist fingerprinting" mode is off, because it breaks dark mode and time zones.
- **Verified engine:** every build and every update checks LibreWolf's OpenPGP signature over the complete package (including the browser's own program code in `omni.ja`), the checksum, the announced version, and the Windows signature of every program file. LibreWolf's main key is built in; only keys approved by it are accepted. If anything doesn't match, nothing is installed. Note: `icewolf.exe` itself is a rebranded copy of LibreWolf's signed `librewolf.exe`, so it carries no signature (Windows may warn about it, see the note on the setup above).
- **Updates that arrive:** the installed version prepares updates in the background, even while the browser is open, and installs them within seconds after you close it. Icewolf shows a bar when an update is waiting, and warns if updates keep failing.
- **Phishing and malware protection:** encrypted DNS goes to Quad9, which blocks known dangerous websites. If Quad9 can't be reached, your normal DNS is used, so the browser keeps working on networks that block it; *Strict protection* in the Icewolf settings switches that off.
- **Deliberate trade-offs (inherited from LibreWolf):** Google Safe Browsing is off. It can't be switched on, because LibreWolf has no access key for Google's service. Certificate revocation is checked with CRLite instead of OCSP (OCSP tells the certificate authority which sites you visit).
- **The only connections left:** engine updates (including LibreWolf's public key from keys.openpgp.org), uBlock filter lists, security blocklists and encrypted DNS. None of them sends browsing or usage data.

---

## 💡 Good to know

- **The most useful switches** are in *Settings → About Icewolf*: check for updates, stay signed in, protected video, notifications, strict protection and default browser. The page opens once after the installation.
- **Logged out after closing?** Cookies are deleted when Icewolf closes. Switch on *Stay signed in to websites* there.
- **Your own `librewolf.overrides.cfg` is not used.** Icewolf's settings are part of its program files, and LibreWolf's per-user overrides file is switched off: Icewolf runs its own browser scripts with full rights, and that file would run the same way, so any program on the PC could have used it to change the browser. Change settings in the browser or in `about:config` instead.
- **Netflix / Spotify don't play?** Switch on *Play protected video* there (it downloads Google's Widevine component), wait a few minutes and restart Icewolf.
- **A 3D site or game doesn't load?** WebGL is off for privacy. Set `webgl.disabled` to `false` in `about:config`.
- **Pin to taskbar:** open the Start menu, right-click **Icewolf**, choose **Pin to taskbar**.

---

## 🔧 Build it yourself

No extra software needed, only Windows' built-in tools:

1. Download this repository (**Code → Download ZIP**) and extract it.
2. Double-click **`Build-Icewolf-Setup.bat`**.
3. The `dist` folder opens with the installer and the portable version.

The build downloads the newest signed LibreWolf release from LibreWolf's official servers and **stops unless** the checksum matches and every program file is validly signed by LibreWolf's publisher (or, for Microsoft's C++ runtime files, by Microsoft). The installer checks the signatures again on each PC. If something fails, `build-log.txt` explains why.

GitHub also builds Icewolf automatically every week and for every version tag (`v1.0`, `v1.1`, …), see [`.github/workflows`](.github/workflows).

<details>
<summary>Project layout</summary>

| Path | Contents |
|---|---|
| `build.ps1`, `Build-Icewolf-Setup.bat` | Build script and one-click starter |
| `setup/` | Installer, portable launcher and updater (C#) |
| `icewolf/config/` | Browser settings: defaults, policies, locked prefs, theme (`userChrome.css`, `userContent.css`) |
| `icewolf/branding/`, `setup/assets/` | Logo and artwork |

</details>

---

## 📜 License & credits

- **Project Icewolf** is licensed under the **[Mozilla Public License 2.0](LICENSE)**.
- **Browser engine:** [LibreWolf](https://librewolf.net), based on Mozilla Firefox (MPL 2.0). The release files contain LibreWolf's signed program files. Source code: <https://codeberg.org/librewolf>.
- **Ad blocker:** uBlock Origin (GPLv3), bundled by LibreWolf.

Icewolf is an independent project and not affiliated with LibreWolf or Mozilla. Firefox is a trademark of the Mozilla Foundation.

---

<div align="center">

## ☕ Support the project

If you like Icewolf and want to support its development, you can buy me a coffee:

<a href='https://ko-fi.com/H0K72BCG8V' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi6.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

</div>
