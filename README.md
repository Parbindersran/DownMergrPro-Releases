<div align="center">
  <img src="assets/app-icon.png" alt="DownMergr Pro App Icon" width="110" height="110" />
  <h1>DownMergr Pro — iOS, iPadOS &amp; Android</h1>
  <p><strong>Dual-Route Wi-Fi + Cellular Boost Downloader (8–256 Threads), Background Media &amp; <code>.m3u8</code> Merger, BitTorrent Client, Shield 2.0 Browser &amp; Pro Universal Media Player</strong></p>
  <p>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.5.8">
      <img src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-v2.5.8%20(.ipa)-0EA5E9?style=for-the-badge&logo=apple&logoColor=white" alt="iOS v2.5.8" />
    </a>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.5.0">
      <img src="https://img.shields.io/badge/Android-v2.5.0%20(.apk)-10B981?style=for-the-badge&logo=android&logoColor=white" alt="Android v2.5.0" />
    </a>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases">
      <img src="https://img.shields.io/github/downloads/Parbindersran/DownMergrPro-Releases/total?style=for-the-badge&color=06B6D4&label=Total%20Downloads" alt="Total Downloads" />
    </a>
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/stargazers">
      <img src="https://img.shields.io/github/stars/Parbindersran/DownMergrPro-Releases?style=for-the-badge&color=F59E0B&label=Stars" alt="GitHub Stars" />
    </a>
    <a href="https://github.com/sponsors/Parbindersran">
      <img src="https://img.shields.io/badge/Sponsor-%E2%99%A5%20GitHub%20Sponsors-EC4899?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" />
    </a>
    <img src="https://img.shields.io/badge/Privacy-100%25%20On--Device-6366F1?style=for-the-badge" alt="100% On-Device" />
  </p>
  <p>
    <a href="https://parbindersran.github.io/DownMergrPro-Releases/"><strong>🌐 Open Web Release Portal</strong></a> ·
    <a href="https://parbindersran.github.io/DownMergrPro-Releases/feedback.html"><strong>💬 Report Bug / Feature Request</strong></a> ·
    <a href="https://github.com/sponsors/Parbindersran"><strong>♥ Sponsor on GitHub</strong></a> ·
    <a href="https://github.com/Parbindersran/DownMergrPro-Releases/releases"><strong>🍎 Releases &amp; Downloads</strong></a> ·
    <a href="https://x.com/parbindersran"><strong>𝕏 Follow @parbindersran</strong></a> ·
    <a href="https://github.com/Parbindersran"><strong>👤 @Parbindersran</strong></a>
  </p>
</div>

> **⭐ Support DownMergr Pro:** Built solo by [**Parbinder Singh Sran (@Parbindersran)**](https://github.com/Parbindersran) with zero ads, zero subscriptions, and 100% on-device privacy. If it speeds up your downloads or saves you time, please consider giving this repo a [**Star on GitHub**](https://github.com/Parbindersran/DownMergrPro-Releases/stargazers)! Have a bug, query, or idea? [**Submit feedback on our portal**](https://parbindersran.github.io/DownMergrPro-Releases/feedback.html).

> **Note:** This public repository hosts releases, GitHub Pages, the AltStore/SideStore `apps.json` feed, and community feedback.

---

## ✨ What's New in iOS / iPadOS `v2.5.8` (Build 33 — iOS 16+ Universal)

- **Always-On Background YouTube (Foreground Tabs, Minimized &amp; Locked) + Web PiP:** Keeps `BrowserView` actively rendered behind solid tab backgrounds (instead of `opacity(0)`), triggers Approach A `AVPlayer` audio immediately on background/lock with synchronous `Origin`/`Referer`/`User-Agent` headers, removes the `0ms` silence gap in Approach B `audioSwap`, extends fallback checkpoints to `11s`, and unlocks `playsInline` / `disablePictureInPicture` on `<video>` tags.
- **Local Video PiP, Corner Window &amp; Zero-Stop AudioSession Fixes:** Replaces the `1×1 @ 0.015` PiP host with a `160×90` host behind the root background, removes premature `0ms` `willResignActive` layer detachment in `AdvancedVideoPlayerView`, adds KVO `isPictureInPicturePossible` observers in both fullscreen &amp; corner overlays, routes VLC (`.mkv`/`.webm`) PiP taps to the Corner Window, prevents `BackgroundKeepAliveManager` / background browser tabs from clobbering local Music or Video `AVAudioSession`, and removes `.longFormAudio` from `VideoPlayerEngine`.
- **Streaming Archive Engine (Crash Fixes):** Rewrites `ArchiveService` to use constant-memory `FileHandle` + `compression_stream` (`256 KB` chunks), ZIP Central Directory + ZIP64 + Data Descriptor parsing, `UUID` entry IDs for `ZipPeekExtractSheet`, and security-scoped access across external archives — eliminating OOM Jetsam kills and `4 GB` `UInt32` overflow traps.

## ✨ What's New in iOS / iPadOS `v2.5.7` (Build 32 — iOS 16+ Universal)

- **True Synchronous PiP &amp; Native `AVPictureInPictureController` Fallback:** Fixes YouTube &amp; web video Picture-in-Picture failing on both manual `▶ PiP • BG` taps and minimize (Approach C) — runs synchronous click-gesture PiP with `webkitpresentationmodechanged` / `enterpictureinpicture` / `leavepictureinpicture` tracking, captures live `video/mp4` + `audio/mp4` streams with WebView cookies/UA/Origin/Referer, and falls back seamlessly to native `VideoPlayerEngine` + `FloatingCornerVideoOverlay` (`AVPictureInPictureController`) if WebKit refuses PiP.
- **No-Flash Auto-PiP &amp; Clean Background Handoff:** Replaces the instant `0ms` `willResignActive` detach with a `280ms` post-`didEnterBackgroundNotification` delay and KVO-observes `isPictureInPicturePossible` so auto-PiP launches smoothly without flashing fullscreen.

## ✨ What's New in iOS / iPadOS `v2.5.6` (Build 31 — iOS 16+ Universal)

- **Settings Selector for Background YouTube (Approach A, B &amp; C):** Choose your preferred YouTube background strategy in **Settings → Shield Browser → YouTube BG Approach**:
  - **Approach A (Screen-Off Audio — AVPlayer):** Captures WebView's live unlocked `audio/mp4` URL (already `poToken` &amp; `n`-signed, with WebView cookies/UA/Origin/Referer) and plays natively in `AVPlayer` with multi-candidate `.failed` failover when minimized or locked.
  - **Approach B (Web `&lt;audio&gt;` Track Swap):** Swaps background playback in-page to a hidden `&lt;audio playsinline&gt;` element when leaving the app, with `AVPlayer` safety net and foreground video sync.
  - **Approach C (Floating PiP + BG Audio):** Pops into floating hardware Picture-in-Picture on minimize, with native `AVPlayer` fallback when screen-locked directly.

## ✨ What's New in iOS / iPadOS `v2.5.5` (Build 30 — iOS 16+ Universal)

- **Always-On Background Music &amp; Control Center / Lock Screen Fix:** Unified `MPRemoteCommandCenter` ownership in `RemoteMediaCommandRouter` (stopping `VideoPlayerEngine` from clearing Music's remote commands), eliminated redundant `AVAudioSession` / `.longFormAudio` resets on minimize, paused heavy background FFT mixer taps cleanly without stopping playback, guarded track-to-track sample rate switches with a background task, and protected Music from background Browser tab auto-pauses.
- **Multi-Stage Background YouTube &amp; Auto-Next:** Expands YouTube background fallback checks (`700ms → 2.2s → 4.5s → 7.5s`) with automatic Next/Previous &amp; track-end continuation when minimized or screen-locked.

## ✨ What's New in iOS / iPadOS `v2.5.4` (Build 29 — iOS 16+ Universal)

- **Always-On Background YouTube (Minimized &amp; Locked):** Fires immediate UIKit `willResignActive` / `didEnterBackground` lifecycle preparation, holds an OS background transition audio bridge so WebKit never gets suspended mid-transition, preserves Lock Screen Now Playing state across transient pauses, and automatically picks up playback via native `AVPlayer` audio fallback if iOS pauses background video — returning cleanly to visual sync on foreground reopen.
- **True Period-Wide Average Speed in Data Meter &amp; Data Details:** `Avg DL` now measures real active download speed across **all** downloads inside the selected window (`Session`, `Today`, `7 Days`, `30 Days`, `Year`, `All Time`) rather than only the last 5-minute rolling samples.

## ✨ What's New in iOS / iPadOS `v2.5.3` (Build 28 — iOS 16+ Universal)

- **Zero-Stutter YouTube Playback &amp; Buffer Fix:** Stopped the browser sniffer from intercepting every YouTube MSE `googlevideo.com` video/audio chunk and firing competing `HEAD` requests while streaming, throttled background DOM rescans during active video playback, switched `AVAudioSession` cleanly to exclusive `.playback` without category flapping, and kept YouTube Mini-Player &amp; PiP on native adaptive MSE streams instead of throttled external URLs.

## ✨ What's New in iOS / iPadOS `v2.5.2` (Build 27 — iOS 16+ Universal)

- **YouTube Background Playback, Auto Mini-Player &amp; Synchronous PiP Fix:** Fixed a JavaScript bridge newline bug inside the WKWebView media observer script that prevented playback detection from initializing — restoring automatic Mini-Player dock pickup when switching tabs or backgrounding, crisp `▶ PiP • BG` Picture-in-Picture resolution, and reliable Lock Screen / screen-off resume.

## ✨ What's New in iOS / iPadOS `v2.5.1` (Build 26 — iOS 16+ Universal)

- **Silent Mode, Background Music &amp; YouTube Playback + PiP Fix:** Fixed `.playback` audio session options so the hardware Silent/Mute switch never suppresses playback, restored WebKit `.mixWithOthers` harmony &amp; `mediaState` Mini-Player / Picture-in-Picture triggers on YouTube, and fixed black video frames when returning from Control Center / App Switcher.
- **Persistent Video Orientation Lock:** Remembers your chosen Lock mode (`Auto / Landscape / Portrait`) so the next video opens locked cleanly in the same orientation, while releasing back to Auto when browsing tabs.
- **`0.1x` Video Speed Precision &amp; `100%` Audio Cap:** Video player `+` / `−` speed steps by **`0.1x`**, and volume swipes &amp; audio levels are strictly capped at **`100%`** without overdrive clipping.
- **Native System-Blended Live Activities &amp; Widgets:** Removed forced dark overlay backings so Lock Screen Live Activity banners and widgets adapt seamlessly to your iPhone Light/Dark/Wallpaper profile.

## ✨ What's New in iOS / iPadOS `v2.5.0` (Build 25 — iOS 16+ Universal)

- **AES-256-GCM Stealth Vault &amp; Multi-Format Archive Explorer:** Seal private files behind Face ID / Touch ID (`CryptoKit` AES-256-GCM `.stealth_vault`), and inspect or extract **ZIP, RAR, 7z, TAR, GZ/TGZ &amp; XZ/TXZ** archives with password prompt support.
- **Cross-Device Wi-Fi LAN Beam &amp; 7-Day Telemetry History:** Discover nearby DownMergr iPhone, iPad &amp; Android devices via `_downmergr._tcp` Bonjour/mDNS to beam files over local Wi-Fi, plus persistent **7-Day Transfer History** charts &amp; Diagnostics storage health cleanup.
- **Bulletproof Background Playback &amp; Cover Art Everywhere:** Interruption-safe Lock Screen playback for YouTube, Music &amp; Video (even while switching to silent apps), real **512-pt `vDSP` FFT Visualizer**, long-audio (`&gt; 10 min`) bookmarks, and YouTube/Music cover art across Mini-Player, Lock Screen, Up Next Queue &amp; Download rows.
- **Easy Webpage Grabs, Multi-Select &amp; SponsorBlock:** Auto-scan webpage Video, Music &amp; Direct Files with codec/size badges and **Download Selected (N)** checkboxes, toggleable **SponsorBlock** auto-skip, &amp; **Default / Private Vault / Work** Browser session profiles.
- **Pro Cinema Gestures, Smart Host Caps &amp; UI Polish:** Configurable video double-tap step (`5s–30s`) &amp; swipe zones, smart per-host thread memory + 1-tap **Refresh** on failed jobs, and clean single-line Settings pickers &amp; edge-faded pill bars.

## ✨ What's New in Android `v2.5.0` (Build 24)

- **1:1 iOS v2.4.1 Visual Parity, Edge Swipe-Back & Safe Exit:** Exact OLED black/slate Liquid Glass surfaces, iOS capsule switches/steppers/rounded-square badges & segmented floating dock; left-edge swipe-back across sub-menus, folders & browser history; plus hardware Back unwinding & **Confirm Exit** on main tab.
- **Stealth Vault (AES-256-GCM), RAR/7z/TAR Explorer & Home NAS (WebDAV):** Hardware-KeyStore AES-256 `.stealth_vault` (`.nomedia`) gated by biometrics/PIN; ZIP/RAR/7z/TAR archive explorer with password-protected `.zip`/`.7z`/`.rar` extraction; and remote WebDAV/NAS browsing/upload/download in Files.
- **Boost Route Failover, 5s Pipe Benchmark, Link Recovery & HLS `.m3u8` -> `.mp4` Muxer:** Automatic Wi-Fi <-> Cellular & mirror failover, expired HTTP `401/403/410` **"Refresh Link in Browser"** recovery, real 5-second Wi-Fi/Cellular/Combined **Test Pipe** Diagnostics benchmark, Rich Social Grabber previews, & offline `.m3u8` MP4 muxer.
- **Pro Music FFT Visualizer, `.lrc` Importer, Tag Editor & Clip Trimmer:** Real PCM `Visualizer` FFT bands, `.lrc` lyrics file importer, extended Music Tag Editor (`Album Artist`, `Track/Disc #`, `Comment`, `Clear Art`), on-device Audio/Video Clip Trimmer, ReplayGain RMS loudness, configurable Audio Crossfade (`0–12s`), movable 4-corner Video PiP, and customizable video seek/swipe gestures.
- **DLNA Smart TV SSDP Cast, LAN Cross-Device Beam, Multi-Day Telemetry & Widget:** Automatic UPnP Smart TV discovery & casting, `_downmergr._tcp` LAN Wi-Fi file beaming between Android & iOS, persistent `Session / Today / 7 Days / 30 Days / Year / All Time` telemetry, & interactive Clipboard **Grab** Home Widget.

## ✨ What's New in iOS / iPadOS `v2.4.1` (Build 24 — iOS 16+ Universal)

- **TrollStore iOS 16 &amp; 17 Support (One Universal IPA):** Lowered deployment target cleanly to **iOS 16.0+**, thin-signed arm64 extensions/frameworks, and guarded iOS 17+ modifiers so one code-signed IPA installs smoothly via **TrollStore** and **AltStore / SideStore**.
- **Native iOS System Files Access &amp; Files Tab Fixes:** Replaced SwiftUI pickers with native `UIDocumentPickerViewController` + `NSFileCoordinator`, added **Open File from System Files…** &amp; **Import Files Here…**, expanded `CFBundleDocumentTypes` (*Open in DownMergr Pro* for videos, music, archives, PDFs &amp; docs), fixed row selection/opening, QuickLook **Done**, and nested subfolder Move.
- **Auto-Sleep / Auto-Close on Finish &amp; Clean Mini-Player Stop:** Added **After Downloads Finish** (`Off / Sleep / Close App`) in Settings, Downloads bar &amp; New Download sheet with a 3s cancelable countdown; closing Mini-Player (`×` / swipe) stops Audio, Video &amp; Browser playback completely.
- **Browser Auth Headers, Link Recovery, Public Trackers &amp; 5s Benchmark:** Capture/edit `Referer`, `Cookie`, `User-Agent` &amp; custom headers; **Re-Grab Fresh Link in Browser** keeping partial chunks; auto-updating public BitTorrent trackers; and a **5-Second Dual-Route Speed Benchmark**.
- **Media Toolbox, Chapters + Smart Skip Intro &amp; Audio Crossfade:** Extract `.m4a` audio or trim video/audio clips on-device; parse embedded chapters &amp; smart auto-hiding Intro/Credits skip; true overlapping equal-power Audio Crossfade (`0s–8s`) &amp; Gapless playback; plus launch-to-close **Session** Data Meter and persistent Home monitor card.

## ✨ What's New in Android `v2.4.0` (Build 23)

- **Material You Dynamic Color (`API 31+`) &amp; Backdrop Blur** — Adaptive wallpaper-derived palettes, optional translucent backdrop blur, tabular telemetry numerals (`tnum`), spring/shimmer progress polish, and tablet/foldable navigation rail + two-pane settings.
- **Home Screen Widget, Quick Settings Tile &amp; App Shortcuts** — Monitor live transfer speed from your launcher, pause/resume from Android's quick tile shade, or jump straight into Paste Link and Private Browser.
- **System `MediaSession`, DoH/Proxy &amp; Night Owl Scheduler** — Rich lock-screen/Bluetooth/Android Auto playback controls, DNS-over-HTTPS presets, HTTP/SOCKS proxy routing, and scheduled overnight download windows.
- **Batch Link Importer, Filename Cleanup &amp; Auto-Clean** — Queue `.txt`/`.m3u` or multi-line link batches in one tap, auto-strip noisy filename tokens, and purge aged finished transfer records on a schedule.
- **Built-In PDF Tools, LAN Smart TV Cast &amp; Dual-Subtitle `.srt` Merger** — Merge PDFs or convert images to PDF offline, cast downloaded media + VTT captions to Wi-Fi Smart TVs via local `206 Partial Content` streaming, and search/merge dual `.srt` subtitle tracks.

## ✨ What's New in `v2.3.0` (iOS, iPadOS &amp; Android — Build 22)

- **Smart Transfers, Completion Audio & Live Activity Metrics:** Adds **Bandwidth Saver** during active media playback (`2 MB/s` background cap), **5 selectable Completion Sound Presets**, and granular **Live Activity** toggles (Wi-Fi + Cellular Speeds, ETA, Transferred MB/GB); upgrades Home **Hybrid Paste & Grab** with artwork thumbnails & one-tap **Audio**, adds **Move to Top Priority**, **Retry + Cookies**, and instant **Torrent file filters** (`All / Videos / Skip All`).
- **4 Selectable Mini-Player Styles, Live `.lrc` Ticker & Settings Preview:** Pick **Floating Glass**, **Compact Pill**, **Vinyl Dock**, or **Waveform Bar** in Settings with live visual preview, synchronized `.lrc` lyrics ticker inside the Mini-Player, playback speed & track sleep badges, and an interactive **Lock/Home Screen Music Widget**.
- **Video Up Next Queue, Dual Subtitles & Auto VTT Scrub Sprites:** Adds a dedicated **Up Next** reorderable Video Studio queue tab, **Dual Bilingual Subtitles** (`+2nd Sub`), automatic background **VTT thumbnail sprite** generation for smooth scrubbing, live **Pinch Zoom %** badge, and per-folder/video speed, dialogue-boost & brightness memory.
- **ReplayGain Loudness, Smart Playlists, CarPlay Drive Dock & Batch Auto-Tag:** Adds on-device **ReplayGain** track normalization, track-count sleep timer (`3T / 5T`), 1-tap **`Artist - Title` Batch Auto-Tagger**, **Smart Mixes** (`Recently Added`, `Most Played`, `Hi-Res Lossless`), an upgraded **Drive Mode** with Up Next queue chips, and live **CarPlay** library auto-refresh.
- **Offline Browser Save, Reader Studio, Tab Groups & Wi-Fi File Portal:** Saves pages offline as **PDF** or **Web Archive** straight into Files; adds **Reader Typography** (`A-`/`A+` & 4 paper themes), pull-to-refresh, double-tap URL bar scroll-to-top, instant search-engine switcher pills, per-site Desktop/Sniffer/Clear Cookies & Shield domain chart, **Browser Tab Groups**, async recursive **Folder Sizes** in Files, and a modernized **Dark Glass Drag-and-Drop Wi-Fi File Portal**.

## ✨ What's New in iOS `v2.2.2` (Build 21)

- **Centered Video Frame, 1-Tap Mini-Player PiP &amp; Web Queue Sync:** Locks unzoomed video centered inside its frame and bounds zoomed panning inside the viewport; adds a direct one-tap **Picture-in-Picture** button on the Mini-Player; and syncs live media titles instantaneously across Next/Back skips and Lock Screen controls.
- **Sideload-Safe iCloud Drive Backup &amp; Frosted Lock Screen Blend:** Backs up &amp; auto-syncs Settings, Data Usage Stats, Browser History &amp; Open Tabs, Bookmarks, Playlists, Favorites &amp; Tags to your chosen **iCloud Drive folder** (works on free 7-day sideloaded certificates); removes Settings Quick Access clutter; and fixes Lock Screen Live Activities &amp; Widgets with translucent frosted system glass + a 1-tap toggle.
- **Hybrid Paste &amp; Grab Bar, Pro Music Tag Editor, Browser Tabs &amp; CarPlay:** Adds an inline **Hybrid Paste &amp; Grab** bar on Home (`1080p / 720p / Audio`), upgrades the **Pro Music Tag Editor** (Cover Art photos/files picker, 1-tap `Artist - Title` smart parse, Album Artist/Year/Track#/Comment, lossless `.m4a`/`.mp4` container write &amp; `.lrc` lyrics editor), adds a scrollable open-tab strip + thumb buttons + URL-bar swipe switching in Browser, and wires **CarPlay** audio browsing + automatic in-car playback resume.

## ✨ What's New in iOS `v2.2.1` (Build 20)

- **Settings Tab Fix, Simple Web Mini-Player &amp; Video Stop/Exit Fix:** Resolved the Settings `List` navigation layout crash, simplified the web video Mini-Player to 4 clean actions (**Prev/-10s, Play/Pause, Next/+10s, &amp; `•••` More Menu**), and decoupled the scrub bar so the **Stop / Exit** button responds cleanly.
- **3 Selectable Video HUDs, Upper/Lower Seek Bar &amp; Time Mode:** Switch between **Cinema Edge**, **Minimal Floating Pill**, and **Pro Studio Deck** HUDs in Settings, pick **Upper Side (Top)** or **Lower Side (Over Controls)** progress bar placement, and select **Remaining (-)**, **Current / Elapsed**, or **Both** right in Settings or by tapping the player clock.

## ✨ What's New in iOS `v2.2.0` (Build 19)

- **🔊 Spatial Multichannel 3D Audio &amp; Pro Studio Sound:** Full multichannel &amp; spatial audio engine support (`Off`, `Spatial Fixed`, `Head-Tracked`, `3D Stereo`) across both Video &amp; Music players with multichannel badges, saveable custom 10-band EQ presets, Preamp Gain (`-6..+6 dB`), L/R Stereo Balance, Mono Audio sum, interactive PCM waveform scrubber, Spinning Turntable Vinyl mode, Car / Drive Mode high-contrast dock, tap-to-seek `.lrc` lines (`±0.2s` offset), &amp; 10-second linear Sleep Timer fade-out.
- **🎬 Reliable Video Tap/Double-Tap HUD, Speed Fix &amp; Pro Controls:** Dedicated SwiftUI touch layer above the video surface guarantees single-tap &amp; double-tap HUD reveal with `« 10s / 10s »` ripple arcs, live edge Brightness/Volume meters, and an explicit **`✕ Stop`** action; fixes multi-speed playback crashes; adds Chapter/Bookmark/A-B timeline pins, `90°` Rotation + Mirror + Picture Filters, paused Frame Step (`◀| / |▶`), Single-Video Repeat, Inline Subtitle `±0.5s` sync, &amp; one-tap `Listen as Audio`.
- **🔗 On-Device Social &amp; Stream Link Resolver + Pass-Through Muxer:** Built-in pure-Swift link resolver in **New Download** auto-detects video pages, extracts multi-resolution HD &amp; Audio-Only `.m4a` options with browser cookie pass-through + optional custom resolver bridge URL, and losslessly muxes adaptive HD A/V streams on-device.
- **✨ Cleaner UI, Corner PiP Resize &amp; Sparkline Control:** Hides inline transfer card sparkline graphs by default (optional Settings toggle), smart-hides zero-count Download filters, adds Corner Window Compact/Large resize &amp; Mute toggle + Mini-Player `Up Next` peek, Browser copied-link quick-go pill, &amp; Settings Identity Hero Card with active app-icon artwork, segmented Storage bar, Quick Shortcuts, &amp; one-tap Accent Swatches.

## ✨ What's New in `v2.1.0` (iOS, iPadOS &amp; Android)

- **🎬 Pro Cinema Video Player HUD &amp; Zero False Spinners:** Full-width accent-filled top scrubber + title bar, top-right PiP, vertical Rotation Lock / A-B Loop / Gear &amp; `+ / Speed / −` stacks, bottom-left Cast &amp; Audio Output picker, clean bottom transport dock with Touch Lock &amp; Aspect cycle, `+90s` Skip Intro, Resume badges, Cue Bookmarks, and stutter-free local playback.
- **⚡ Instant-Start Torrents &amp; Instant `100%` Finish:** Races all trackers in parallel with fast failover + immediate DHT peer lookup on torrent add; eliminates the 15–30s hang at `100%` by skipping unnecessary disk hashes and snapping live speeds immediately to `0 B/s`.
- **📺 Buffer-Free Web Video, Upgraded Background Play &amp; Dedicated Pop-up Button:** Eliminates WebKit playback freeze loops, adds upgraded BG Mini-Player &amp; Lock Screen transport controls, adds a dedicated Pop-up Blocker button + reliable **Open / New Tab** prompt on pop-ups, and enforces strict **Mutual Player Exclusivity** across Music, Video &amp; Browser media.
- **🗂 Clean Home Speeds Card, In-App PDF/Image/Doc Viewer &amp; Duplicate Scanner:** Removes the duplicate second speed bar in Downloads and adds clean **`⌄` / `⌃`** expand/minimize on Home Speeds; tapping any ZIP opens its contents directly, adds native PDF/Image/Doc viewer &amp; SHA-256 Duplicate/Storage Scanner, and defaults notifications/Live Activities to **System Theme Blend**.
- **🕶️ Full Android 1:1 Parity:** Includes all 8 exact `Stealth Mono` (default) + Normal &amp; Dark switchable app icons, Quantum Collider &amp; Dual Highway speed gauges, Standing 10-Band EQ, 8 cover-adaptive Music Visualizers, Liquid Glass + OLED Black toggle, &amp; 120Hz High-Refresh Motion.

## ✨ Highlights from `v2.0.0`, `v1.9.0` &amp; Prior Releases (iOS, iPadOS &amp; Android)

- **⚡ v2.0.0 Highlights:** 120Hz ProMotion smoothness, docked viewport clipping, Quantum Collider &amp; Dual Highway merge animations, QR link/magnet scanner, Wi-Fi Transfer QR, ZIP Peek + SHA-256/MD5 verifier, &amp; **Follow on X (`@parbindersran`)**.

- **🕶️ v1.9.0 Highlights:** Stealth Mono primary icon, OLED Black Liquid Glass, permissive open-source `hBlock` (`MIT`) + `StevenBlack` + `1Hosts Lite` adblocker with Shield Stats, live Archive progress dialog with Minimize &amp; Cancel, accessible Video Player controls, cumulative W/M progress bars, &amp; theme-adaptive notifications/widgets.

## ✨ Highlights from `v1.8.0`, `v1.7.6` &amp; `v1.7.0` (iOS, iPadOS &amp; Android)

- **🎬 v1.7.6 Highlights:** HTML5 SPA stream interception, grouped Media Grabber cards with thumbnail/codec/FPS &amp; filename preview, movable in-app Corner Video Window, interactive Home/Lock Screen Download Widget, 8 cover-adaptive music visualizers, and parallel DHT + 16-peer torrent metadata dialing.

- **⚡ Rock-Solid Pause → Resume Progress & Dual-Route Boost:** Fixed pause/resume checkpoint flooring across HTTP & BitTorrent, added 4-attempt transient chunk recovery, server filename auto-detection (`Content-Disposition` `filename*=` / `filename=`), adaptive Auto Threads (`8–256`), and live W/M speed telemetry.
- **🌐 Modern Browser &amp; Shield 2.0:** Automatic session tab restoration on launch, configurable Homepage (`Start Page`, `Search Engine Home`, `Custom Website`) &amp; 6 selectable Search Engines, **Shield 2.0** (per-site pause, cosmetic ad hiding, cookie banner suppression, URL tracking parameter stripping, live filter sync), **Background Media Playback** with in-page ad skipping, **Clean Reader Mode**, **Find in Page**, and **HLS `.m3u8` Quality Grabber** with one-tap ad-free in-app playback.
- **🎬 Basic-First + Tabbed Studio Audio &amp; Video Players:** Safe-area full-screen Video &amp; Music players with distraction-free basic controls, tabbed Studio drawers (`Audio` / `Subtitles` / `Tools` &amp; `Queue` / `EQ` / `Lyrics` / `Tools`), `Continue Watching` resume shelf, hold-only `2.0x` gesture speed, `Pro Universal` codec engine, Picture-in-Picture, Night Volume Boost (`200%`), and unified Video/Music Mini-Player.
- **🗂 Thumbnails, Folder Color Tags &amp; Recents:** Cached media/photo/PDF thumbnails, 4 view modes &amp; 5 persisted sorts, **Recents** shelf, Folder Color Tags, Archive Zip/Extract tools, Wi-Fi LAN File Server, and **Save to Photos/Gallery &amp; Files/Downloads**.
- **🎨 Polish Across Settings &amp; Navigation:** Quick speed presets (`Max Speed`, `Balanced`, `Battery Saver`), searchable category Settings hub with live visual previews (`6 Tab Bar Styles`, `4 Notification Styles` synced to Progress Bars, `4 Graph Styles`, `7 Music Player Styles`), and Biometric App Lock.

---

## 📸 App Screenshots (iOS / iPadOS)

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

### Direct Downloads
- **iOS / iPadOS (`.ipa` — Latest `v2.4.1`):** Download `DownMergrPro-v2.4.1.ipa` from [v2.4.1 Release](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.4.1) for TrollStore, AltStore, SideStore, or developer certificate signing (previous releases preserved at [v2.3.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.3.0), [v2.2.2](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.2.2), [v2.2.1](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.2.1), [v2.2.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.2.0), [v2.1.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.1.0), [v2.0.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.0.0), [v1.9.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v1.9.0), [v1.8.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v1.8.0), [v1.7.6](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v1.7.6) &amp; [v1.7.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v1.7.0)).
- **Android (`API 24+`, `.apk` — Latest `v2.5.0`):** Download `DownMergrPro-v2.5.0.apk` directly from [v2.5.0 Release](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.5.0) (previous releases at [v2.4.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.4.0), [v2.3.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.3.0), [v2.1.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v2.1.0) &amp; [v1.7.0](https://github.com/Parbindersran/DownMergrPro-Releases/releases/tag/v1.7.0)).

---

## ♥ Sponsor DownMergr Pro &amp; Store Publishing Fund

DownMergr Pro stays **100% free with zero ads, zero trackers, and zero subscriptions**. Sponsorships directly fund official **Google Play ($25)** &amp; **Apple App Store ($99/yr)** publishing (`$124` Store Fund goal). Sponsors can choose to **show their name/handle on the [Community Supporters Wall](https://parbindersran.github.io/DownMergrPro-Releases/#sponsor-section)** or **donate anonymously** via [GitHub Sponsors](https://github.com/sponsors/Parbindersran).

| Tier | Amount | Link |
| --- | --- | --- |
| ☕ **Coffee Supporter** | `$2` (One-Time or Monthly) | [**Sponsor $2 on GitHub ♥**](https://github.com/sponsors/Parbindersran?frequency=one-time&amount=2) |
| ⚡ **Boost Patron** *(Popular)* | `$5` (One-Time or Monthly) | [**Sponsor $5 on GitHub ♥**](https://github.com/sponsors/Parbindersran?frequency=one-time&amount=5) |
| 🚀 **Founder Sponsor** | `$15` (One-Time or Monthly) | [**Sponsor $15 on GitHub ♥**](https://github.com/sponsors/Parbindersran?frequency=one-time&amount=15) |
| ✨ **Custom Amount** | `$1–$500` (Public or Anonymous) | [**Choose Custom Amount on Portal ♥**](https://parbindersran.github.io/DownMergrPro-Releases/#sponsor-section) |
