<p align="center">
  <img src="assets/banner.png" alt="LarpGram — One network. Every screen." width="100%">
</p>

<h1 align="center">LarpGram</h1>

<p align="center">
  <strong>One network. Every screen.</strong><br>
  Chats, groups, channels, media, and calls — all on the official LarpGram servers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-public%20beta-ff7a18?style=flat-square" alt="Status: public beta">
  <a href="https://github.com/d0-pamine/LarpGram-desktop-client/releases/latest"><img src="https://img.shields.io/github/v/release/d0-pamine/LarpGram-desktop-client?style=flat-square&amp;label=Windows&amp;color=0078D6&amp;logo=windows&amp;logoColor=white" alt="Latest Windows release"></a>
  <a href="https://github.com/d0-pamine/LarpGram-android-client/releases/latest"><img src="https://img.shields.io/github/v/release/d0-pamine/LarpGram-android-client?style=flat-square&amp;label=Android&amp;color=22c55e&amp;logo=android&amp;logoColor=white" alt="Latest Android release"></a>
  <a href="http://217.18.90.81:2401"><img src="https://img.shields.io/badge/official%20server-online-0ea5e9?style=flat-square" alt="Official server online"></a>
  <a href="https://github.com/d0-pamine/LarpGram-desktop-client"><img src="https://img.shields.io/badge/source-desktop%20open%20source-8b5cf6?style=flat-square&amp;logo=github&amp;logoColor=white" alt="LarpGram for Desktop source code is open source"></a>
</p>

LarpGram is a fast, familiar messenger for private chats, communities, media, and calls. **Windows and Android are available today** — macOS, Linux, and iOS are on the way.

> [!IMPORTANT]
> **LarpGram is in public beta.** Expect rough edges and features that change between releases. **LarpGram for Desktop is open source** under GPL v3; LarpGram for Android and the server will be open-sourced after the beta ends.

---

## Download

Every official build is published through GitHub Releases. **Windows and Android are available now** — macOS, Linux, and iOS will appear here as soon as they ship.

<p align="center">
  <a href="https://github.com/d0-pamine/LarpGram-desktop-client/releases/latest"><img src="https://img.shields.io/github/v/release/d0-pamine/LarpGram-desktop-client?style=for-the-badge&amp;label=Download%20Windows&amp;labelColor=0b1024&amp;color=0078D6&amp;logo=windows&amp;logoColor=white" alt="Download LarpGram for Windows"></a>
  <img src="https://img.shields.io/badge/macOS-soon-1f2937?style=for-the-badge&amp;labelColor=0b1024&amp;logo=apple&amp;logoColor=white" alt="LarpGram for macOS — coming soon">
  <img src="https://img.shields.io/badge/Linux-soon-D97706?style=for-the-badge&amp;labelColor=0b1024&amp;logo=linux&amp;logoColor=white" alt="LarpGram for Linux — coming soon">
  <a href="https://github.com/d0-pamine/LarpGram-android-client/releases/latest"><img src="https://img.shields.io/github/v/release/d0-pamine/LarpGram-android-client?style=for-the-badge&amp;label=Download%20Android&amp;labelColor=0b1024&amp;color=22c55e&amp;logo=android&amp;logoColor=white" alt="Download LarpGram for Android"></a>
  <img src="https://img.shields.io/badge/iOS-soon-334155?style=for-the-badge&amp;labelColor=0b1024&amp;logo=apple&amp;logoColor=white" alt="LarpGram for iOS — coming soon">
</p>

| Platform | Status | Build | Requirements |
| :--- | :--- | :--- | :--- |
| **Windows** | **Available — v0.1.0** | [Installer](https://github.com/d0-pamine/LarpGram-desktop-client/releases/download/v0.1.0/LarpGram-setup-x64.exe) · [Portable `.exe`](https://github.com/d0-pamine/LarpGram-desktop-client/releases/download/v0.1.0/LarpGram.exe) · [SHA256SUMS](https://github.com/d0-pamine/LarpGram-desktop-client/releases/download/v0.1.0/SHA256SUMS) · [Release notes](https://github.com/d0-pamine/LarpGram-desktop-client/releases/tag/v0.1.0) | Windows 10/11 x64 · per-user installer (no admin) or portable · installer ~63 MB, portable ~269 MB |
| **macOS** | Coming soon | Universal `.dmg` and `.zip` | Apple Silicon and Intel |
| **Linux** | Coming soon | `.deb`, `.rpm`, portable binary, and `.tar.gz` | Modern x64 distro · glibc 2.28+ · GTK 3 |
| **Android** | **Available — v0.1.1** | [LarpGram.apk](https://github.com/d0-pamine/LarpGram-android-client/releases/download/v0.1.1/LarpGram.apk) · [SHA256SUMS](https://github.com/d0-pamine/LarpGram-android-client/releases/download/v0.1.1/SHA256SUMS) · [Release notes](https://github.com/d0-pamine/LarpGram-android-client/releases/tag/v0.1.1) | Android 6.0+ · universal APK for arm64-v8a, armeabi-v7a, x86, and x86_64 · ~95 MB |
| **iOS** | In development | iPhone and iPad app | Requirements to be announced |

macOS, Linux, and iOS builds are not public yet. Watch this repository to be notified as each one ships.

> [!CAUTION]
> Download LarpGram only from the links in this README and from the official [LarpGram-desktop-client releases](https://github.com/d0-pamine/LarpGram-desktop-client/releases) and [LarpGram-android-client releases](https://github.com/d0-pamine/LarpGram-android-client/releases). Avoid mirrors, repacks, and modified installers or APKs.

## Verify your download

Each release publishes a `SHA256SUMS` file next to its downloads. Download it from the same release as the file you are checking, then compare:

**Windows (PowerShell)**

```powershell
Get-FileHash .\LarpGram-setup-x64.exe -Algorithm SHA256
Get-FileHash .\LarpGram.exe -Algorithm SHA256
```

**Android (PowerShell)**

```powershell
Get-FileHash .\LarpGram.apk -Algorithm SHA256
```

**macOS**

```bash
shasum -a 256 LarpGram.apk
```

**Linux**

```bash
sha256sum --ignore-missing --check SHA256SUMS
```

The Linux command expects the downloaded files and `SHA256SUMS` to be in the same folder. For **Windows v0.1.0**, the checksum file contains:

```text
2e1596b5b4926d55750373f246356a2b95bba93a5872ea6dcef12f4e55245d7a  LarpGram-setup-x64.exe
bf1811d4dc2c15e980693b0044846f3158c5cabfa8a76c81a9609bb1d1341742  LarpGram.exe
```

For **Android v0.1.1**, it contains:

```text
bbf22d5eea793c37d5a80a4634c1d6a3d7059e14148821a9c6523248ffd0623c  LarpGram.apk
```

If your hash does not match, delete the download and get it again from the official release.

## Install on Windows

1. Download [LarpGram-setup-x64.exe](https://github.com/d0-pamine/LarpGram-desktop-client/releases/download/v0.1.0/LarpGram-setup-x64.exe) — the recommended installer — or the portable [LarpGram.exe](https://github.com/d0-pamine/LarpGram-desktop-client/releases/download/v0.1.0/LarpGram.exe), plus [SHA256SUMS](https://github.com/d0-pamine/LarpGram-desktop-client/releases/download/v0.1.0/SHA256SUMS) from [v0.1.0](https://github.com/d0-pamine/LarpGram-desktop-client/releases/tag/v0.1.0).
2. Check the file's SHA-256 using the commands above.
3. Run the installer. It installs LarpGram for your Windows user only (no admin rights) and adds Start menu and desktop shortcuts; if you already use the portable `LarpGram.exe`, it offers to copy your accounts and settings over. To use the portable build instead, put `LarpGram.exe` in its own folder and run it.
4. Open LarpGram, choose **LarpGram Server**, and sign in or create an account. The official server is already built in — there is no address to type.

Neither Windows file is code-signed yet, so SmartScreen may show *Windows protected your PC*: click **More info → Run anyway**. Only continue if you downloaded the file from an official link and its SHA-256 matches. Once installed, LarpGram checks official GitHub Releases for updates and offers **Update LarpGram** in Advanced settings.

## Install on Android

1. Download [LarpGram.apk](https://github.com/d0-pamine/LarpGram-android-client/releases/download/v0.1.1/LarpGram.apk) and [SHA256SUMS](https://github.com/d0-pamine/LarpGram-android-client/releases/download/v0.1.1/SHA256SUMS) from v0.1.1.
2. Check the APK's SHA-256 using the commands above.
3. Open the APK on a phone running Android 6.0 or newer. If Android asks, allow your browser or file manager to install unknown apps, then tap **Install**.
4. Open LarpGram, choose **LarpGram Server**, and sign in or create an account. The official server is already built in — there is no address to type.

Once installed, LarpGram checks official GitHub Releases for updates and lets you know when a newer APK is available.

## Features

| Feature | What you get |
| :--- | :--- |
| 💬 **Private chats, groups & channels** | One-to-one conversations, supergroups, broadcast channels, replies, edits, reactions, and read receipts. |
| 🧵 **Forums & topics** | Organized community discussions with topics, replies, and linked discussion groups. |
| 📸 **Media & files** | Photos, videos, documents, stickers, GIFs, reactions, and link previews. |
| 📞 **Calls & live streams** | Private and group calls, scheduled video chats, and RTMP live streaming on the server's SFU/TURN stack. |
| 🤖 **Bots & mini apps** | Bots, inline helpers, mini apps, and a Bot API gateway for building on top of LarpGram. |
| 🌐 **Translation & AI compose** | Translate messages in place and polish or rewrite drafts with AI-assisted compose when enabled. |
| ✨ **Larpmium & LarpGram Stars** | LarpGram's own premium tier and virtual stars, built for the official LarpGram servers. |
| 🗂 **Folders, links & sync** | Chat folders, pinned dialogs, drafts, public username pages, and `oprag://` links that open inside the app. |
| 🪪 **Identity & verification** | Email-based sign-up, passkey sign-in, collectible usernames, and verification marks. |

## The official LarpGram servers

LarpGram runs on the official LarpGram servers. The official server is built into every official app: choose **LarpGram Server** on the welcome screen, then sign in or create an account — there is no address to type.

- **Official server:** `217.18.90.81:2398`
- **Official website:** [217.18.90.81:2401](http://217.18.90.81:2401)
- **App links:** `oprag://`

## Beta and source code

LarpGram is in **public beta**: it is ready for everyday use, but expect rough edges, occasional service hiccups, and features that may change between releases. Your feedback shapes what comes next.

**LarpGram for Desktop is open source now** — read, audit, and build it at [d0-pamine/LarpGram-desktop-client](https://github.com/d0-pamine/LarpGram-desktop-client) under GPL v3. LarpGram for Android and the server remain closed source during the beta and are planned to be open-sourced once it ends. This repository stays the public hub for LarpGram; it contains this README and the artwork in `assets/`.

- **Found a bug or have an idea?** [Open an issue](https://github.com/d0-pamine/LarpGram/issues/new) — include your platform, app version, and steps to reproduce.
- **Looking for a Windows build or the desktop source?** Downloads, release notes, and the source live in [LarpGram-desktop-client](https://github.com/d0-pamine/LarpGram-desktop-client).
- **Looking for an Android build?** Downloads and release notes live in [LarpGram-android-client releases](https://github.com/d0-pamine/LarpGram-android-client/releases).

## FAQ

<details>
<summary><b>When will LarpGram be available for macOS, Linux, and iOS?</b></summary>

Windows and Android have public builds today. macOS, Linux, and iOS are still in development, and there is no release date to share yet. As each build ships, its row in the [download table](#download) will change to **Available** with direct links and checksums. Watch this repository to catch the announcement.

</details>

<details>
<summary><b>Is LarpGram open source?</b></summary>

LarpGram for Desktop is open source now under GPL v3 at [LarpGram-desktop-client](https://github.com/d0-pamine/LarpGram-desktop-client). LarpGram for Android and the server remain closed source during the beta and are planned to be open-sourced once the beta ends. See [Licenses and notices](#licenses-and-notices) for the open-source components already used in the apps and server.

</details>

<details>
<summary><b>How do I update LarpGram on Windows?</b></summary>

The desktop client checks official GitHub Releases and offers an **Update LarpGram** button in Advanced settings when a newer version is available. You can also download the latest installer or portable `LarpGram.exe` from [LarpGram-desktop-client releases](https://github.com/d0-pamine/LarpGram-desktop-client/releases) and install it over your existing copy; your chats stay in place.

</details>

<details>
<summary><b>Why does Windows SmartScreen warn me?</b></summary>

LarpGram for Windows is not code-signed yet, so SmartScreen may say *Windows protected your PC*. Click **More info → Run anyway** — but only if you downloaded the file from an official link and its SHA-256 matches.

</details>

<details>
<summary><b>How do I update LarpGram on Android?</b></summary>

The app checks official GitHub Releases and prompts you when a newer version is available. You can also come back to the [Android releases](https://github.com/d0-pamine/LarpGram-android-client/releases) page and install the newest APK over your existing copy; your chats stay in place.

</details>

<details>
<summary><b>Why does Android warn me before installing?</b></summary>

LarpGram for Android is installed directly from an APK rather than from an app store, so Android asks you to allow installs from your browser or file manager. That is normal for sideloaded apps. Only continue if you downloaded the file from an official link and its SHA-256 matches.

</details>

<details>
<summary><b>How do I report a bug or request a feature?</b></summary>

Open an issue on GitHub: use [LarpGram issues](https://github.com/d0-pamine/LarpGram/issues/new) for general feedback, [LarpGram-desktop-client issues](https://github.com/d0-pamine/LarpGram-desktop-client/issues/new) for Windows bugs, or [LarpGram-android-client issues](https://github.com/d0-pamine/LarpGram-android-client/issues/new) for Android-specific bugs. Include your platform, app version, what you expected, what happened, and the steps to reproduce it. Screenshots or logs help a lot.

</details>

## Part of LarpGram

- 🌍 **Website:** [larpgram.ir](http://larpgram.ir)
- 📦 **Desktop releases & source:** [d0-pamine/LarpGram-desktop-client](https://github.com/d0-pamine/LarpGram-desktop-client)
- 📦 **Android releases:** [d0-pamine/LarpGram-android-client](https://github.com/d0-pamine/LarpGram-android-client/releases)
- 🐞 **Issues & feedback:** [d0-pamine/LarpGram/issues](https://github.com/d0-pamine/LarpGram/issues)
- 🏢 **GitHub:** [@d0-pamine](https://github.com/d0-pamine)

## Licenses and notices

LarpGram is built on open-source foundations and keeps the required copyright and license notices. The license terms below apply to the LarpGram software; this repository contains only the README and brand artwork.

| Component | License | Notices |
| :--- | :--- | :--- |
| **LarpGram for Desktop** | GNU GPL v3 with the OpenSSL exception ([GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)) | Based on Telegram Desktop. Copyright, license, and third-party notices are retained. |
| **LarpGram for Android** | GNU GPL v2 or later ([GPL v2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)) | Based on Telegram for Android. Copyright and license notices are retained. |
| **LarpGram Server** | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) | Attribution and license notices are retained. |

<details>
<summary><b>Third-party components</b></summary>

The LarpGram desktop client includes the following open-source components, each under its own license:

- Qt 6 — LGPL (slightly patched)
- OpenSSL 3 — Apache License 2.0
- WebRTC (`tg_owt`) — New BSD License
- FFmpeg — LGPL
- OpenAL Soft — LGPL
- Opus — BSD License
- zlib — zlib License
- LZMA SDK and liblzma — public domain
- Google Breakpad — BSD-style License
- Google Crashpad — Apache License 2.0
- GYP — BSD License
- CMake — New BSD License
- Ninja — Apache License 2.0
- Hunspell — LGPL
- Gumbo — Apache License 2.0
- litehtml — BSD 3-Clause License
- twidget — BSD 3-Clause License
- Nova — Mozilla Public License 2.0
- Microsoft GSL — MIT License
- Range-v3 — Boost Software License
- xxHash — BSD License
- zxcvbn-c — MIT License
- QR Code generator (nayuki) — MIT License
- Open Sans — Apache License 2.0
- Vazirmatn — SIL Open Font License 1.1
- Emoji alpha codes (EmojiOne) — MIT License
- FrequencyWords by Hermit Dave — CC BY-SA 4.0

Android builds and server packages include additional open-source libraries; their notices are retained with the corresponding release.

</details>

---

<p align="center">
  <a href="http://217.18.90.81:2401"><b>Website</b></a> ·
  <a href="https://github.com/d0-pamine/LarpGram-desktop-client/releases/latest"><b>Download for Windows</b></a> ·
  <a href="https://github.com/d0-pamine/LarpGram-android-client/releases/latest"><b>Download for Android</b></a> ·
  <a href="https://github.com/d0-pamine/LarpGram/issues"><b>Report an issue</b></a>
</p>

<p align="center"><sub>⭐ If LarpGram is useful to you, a star on this repository helps a lot.</sub></p>
