<div align="center">
  <img src="assets/app-icon.png" alt="DownMergr Pro App Icon" width="110" height="110" />
  <h1>DownMergr Pro — iOS, iPadOS &amp; Android</h1>
  <p><strong>Dual-Route Wi-Fi + Cellular Boost Downloader (8–256 Threads), Background Media &amp; <code>.m3u8</code> Merger, BitTorrent Client, Shield Browser &amp; All-Format Media Player</strong></p>
  <p>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases">
      <img src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-v1.6.1%20(.ipa)-0EA5E9?style=for-the-badge&logo=apple&logoColor=white" alt="iOS v1.6.1" />
    </a>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases">
      <img src="https://img.shields.io/badge/Android%20%2F%20iOS-v1.0.1%20(.apk%20%2F%20.ipa)-10B981?style=for-the-badge&logo=android&logoColor=white" alt="Android v1.0.1" />
    </a>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases">
      <img src="https://img.shields.io/github/downloads/Parbindersran/DownMergrPro-Releases/total?style=for-the-badge&color=06B6D4&label=Total%20Downloads" alt="Total Downloads" />
    </a>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/stargazers">
      <img src="https://img.shields.io/github/stars/Parbindersran/DownMergrPro-Releases?style=for-the-badge&color=F59E0B&label=Stars" alt="GitHub Stars" />
    </a>
    <img src="https://img.shields.io/badge/Privacy-100%25%20On--Device-6366F1?style=for-the-badge" alt="100% On-Device" />
  </p>
  <p>
    <a href="https://parbindersran.github.io/DownMergrPro-Releases/"><strong>🌐 Open Web Release Portal</strong></a> ·
    <a href="https://parbindersran.github.io/DownMergrPro-Releases/feedback.html"><strong>💬 Report Bug / Feature Request</strong></a> ·
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases"><strong>🍎 Releases &amp; Downloads</strong></a> ·
    <a href="https://github.com/Parbindersran"><strong>👤 @Parbindersran</strong></a>
  </p>
</div>

> **⭐ Support DownMergr Pro:** Built solo by [**Parbinder Singh Sran (@Parbindersran)**](https://github.com/Parbindersran) with zero ads, zero subscriptions, and 100% on-device privacy. If it speeds up your downloads or saves you time, please consider giving this repo a [**Star on GitHub**](https://github.com/Parbindersran/DownMergrPro-Releases/stargazers)! Have a bug, query, or idea? [**Submit feedback on our portal**](https://parbindersran.github.io/DownMergrPro-Releases/feedback.html).

> **Note:** This public repository hosts releases, GitHub Pages, the AltStore/SideStore `apps.json` feed, and community feedback. Application source code is maintained privately.

---

## ✨ Key Features

- **⚡ Server Filename Auto-Buffer, Adaptive Auto Threads & Integrity:** Automatic `HEAD` → `Range: bytes=0-0` filename detection (`Content-Disposition` `filename*=` / `filename=` + redirects) right inside the New Download menu, `Auto` threads default + `429`/`503` backoff, strict `206`/EOF validation, inline Boost thread-lane peek, interactive starter launcher, and silent Delete with **Delete Data** vs **Keep File** prompts.
- **🌙 True Background Media & Safari Magnet Fix:** Background `URLSession`, `.m3u8` / DASH background segment merging (`AVAssetDownloadURLSession` + `BGTaskScheduler`), Keep Screen Awake toggle, and upgraded **Safari Helper** Web Extension (`magnet:` link interception + cold-start URL sheet launch, fetch/XHR sniffer & batch popup).
- **🧲 Pure-Swift BitTorrent & Magnets (`TorrentEngine`):** Built-in DHT/PEX/LSD swarm downloads, BEP-9 magnet metadata prefetch, live **Swarm Inspector**, `.torrent` file tree picking, sequential piece streaming, custom trackers & seeding controls.
- **🛡 Fixed Shield Blocker Browser & OLED Dark-Page:** Third-party `url-filter` WebKit rules + fast O(1) native host-set blocking, live filter-list update progress, **OLED Dark-Page Mode** CSS toggle, 1-tap **Clear Cookies & Site Data**, header forwarding (`Cookie`, `User-Agent`, `Referer`), and `.m3u8` / DASH sniffer.
- **🎵 7 Music Styles, Dual Video/Music Mini-Player & Dolby/HDR VLC Player:** Hybrid `AVPlayer` + `MobileVLCKit` (`MKV`, `Dolby`/`EAC3`/`AC3`, `DTS`, `HDR`), Night Volume Boost (`200%`), hold-only `2.0x` speed + auto-fading Lock pill, unified Video & Music `MiniPlayerBar` with Minimize button & source swap pill, `.lrc`/`.srt`/`.ass` controls, live PCM audio spectrum, and Crossfade DSP presets.
- **🗂 Per-File Thumbnails, 4 View Modes, 5 Sorts & Breadcrumbs:** Cached thumbnails across Videos/Audio/Images/PDFs, **List / Compact / 2-Col Grid / 3-Col Gallery** + **Date / Name / Size / Kind / Extension** persisted sorting, type filter chips, tappable folder breadcrumbs, **NEW** badges, `ZIP`/`7z`/`RAR`/`TAR.GZ` archives, Wi-Fi File Server, Visual Storage Breakdown, and **1-Tap JSON Backup & Restore**.
- **🎨 Category-Wise Settings, 6 Tab Styles & Previews:** Apple-Settings category hub with live previews for all Themes, Accents, **6 Tab Bar Styles** (`Floating Glass`, `Dynamic Island`, `Edge Dock`, `Gradient`, `Minimal Dots`, `Spatial Bubble`), **4 Notification Styles** synced to your Download Progress Bar, and **8 App Icons (4 Normal + 4 Dark)**.

---

## 📸 App Screenshots (`v1.5.0` — iOS / iPadOS)

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/screenshots/01-downloads-home.png" width="240" alt="Downloads & Dual-Route Wi-Fi + Mobile Boost" /><br/><sub><strong>Home &amp; Dual-Route Boost</strong><br/>Quick Actions, Live W+M Merge &amp; Files NEW Badge</sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/02-transfer-inspector.png" width="240" alt="Detailed Transfer Inspector" /><br/><sub><strong>Transfer Inspector</strong><br/>16 Thread Lanes, Throughput Graph &amp; W/M Split</sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/03-add-boost-sheet.png" width="240" alt="New Boost & Magnet Sheet" /><br/><sub><strong>Auto-Open Magnet &amp; Pre-Flight</strong><br/>Threads (8–256), Sequential Toggle &amp; Free Space Check</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="assets/screenshots/04-audio-player-glass.png" width="240" alt="Full-Screen Liquid Glass Audio Player" /><br/><sub><strong>Full-Screen Glass Player</strong><br/>Safe Cover-Art Layout, Seekable Bar &amp; Clean Transport</sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/05-files-folders.png" width="240" alt="Direct Files & Folders Manager" /><br/><sub><strong>Files, Torrents &amp; NEW Badges</strong><br/>Tap-to-Open .torrent, Folder Drill-Down &amp; Quick Play</sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/06-settings-glass.png" width="240" alt="Category-Wise Settings Hub" /><br/><sub><strong>Category-Wise Settings Hub</strong><br/>Live Visual Previews, Backup &amp; Storage Breakdown</sub></td>
  </tr>
</table>

---

## 📲 Installation (iOS / iPadOS &amp; Android)

### AltStore / SideStore Source URL (iOS 17+ / iPadOS 17+)
Paste this URL in **AltStore** or **SideStore** (`Sources → +`):
```text
https://raw.githubusercontent.com/Parbindersran/DownMergrPro-Releases/main/apps.json
```

### Sideload Options
- **TrollStore / Paid Developer Certificate:** Install the signed `.ipa` directly from [GitHub Releases](https://github.com/Parbindersran/DownMergrPro-Releases/releases) with full `group.com.parbindersran.DownMergr` App Group, `DownMergrShareExtension`, `DownMergrSafariExtension`, `BGTaskScheduler`, and `ActivityKit` Live Activities support.
- **Android (`API 29+`, `arm64-v8a` / `x86_64`):** Native `.apk` builds are published alongside iOS `.ipa` releases on the [Releases page](https://github.com/Parbindersran/DownMergrPro-Releases/releases).