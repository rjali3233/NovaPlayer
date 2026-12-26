<div align="center">

# NovaPlayer

**A modern, privacy-focused Android video player engineered with Jetpack Compose and Media3.**

[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B%20(API%2026%2B)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Target SDK](https://img.shields.io/badge/Target%20SDK-Android%2014%20(API%2034)-1D4ED8?style=for-the-badge)](https://developer.android.com)
[![Version](https://img.shields.io/badge/Version-0.2%20(Build%202)-6366F1?style=for-the-badge)](https://github.com/rjali3233/NovaPlayer/releases)
[![Repository](https://img.shields.io/badge/GitHub-rjali3233%2FNovaPlayer-181717?style=for-the-badge&logo=github)](https://github.com/rjali3233/NovaPlayer)

</div>

---

## Overview

**NovaPlayer** is an Android media player built for local, network, and streaming video playback. Designed around a dark-first Material 3 interface, it combines hardware-accelerated Media3 (ExoPlayer) playback with fine-grained audio/subtitle controls, responsive touch gestures, folder-aware "Up Next" queuing, network storage browsing (SMB, SFTP, WebDAV, FTP/FTPS), Google Cast support, offline downloads, and an encrypted Private Library vault.

---

## Key Features

### Video Playback Capabilities
- **Media3 / ExoPlayer Engine:** Supports local device videos, SAF-selected files, external `content://` / `file://` intents, and network streams (`HTTP`/`HTTPS`, `HLS .m3u8`, `MPEG-DASH .mpd`).
- **Decoder & Buffering Controls:** Configurable hardware/software decoder modes with automatic fallback, per-video decoder memory, and adaptive buffering profiles (*Auto*, *Low Latency*, *Balanced*, *Stable*, *High Buffer*).
- **Stream Quality & Resolution Selector:** Resolution and bitrate capping with Data Saver and cellular data saver modes, plus an optional stream diagnostics overlay.
- **Aspect Ratio & Display Modes:** *Fit*, *Fill*, and additional aspect modes, orientation controls, Picture-in-Picture (PiP) with auto-PiP support, and external display presentation support.
- **Video Quality & Enhancement:** Real-time OpenGL video display adjustments (brightness, contrast, saturation, gamma, hue, color temperature, RGB gains, sharpness, highlights/shadows) with presets, SDR-to-HDR styling, auto HDR bypass, and frame-rate matching options.
- **Playback Speed & Continuity:** Variable playback speed with per-video speed memory, background audio playback, media notification controls, headphone disconnect pause, sleep timer with audio fade, and automatic resume position tracking.
- **Frame Explorer, Capture & Trimming:** Frame-by-frame explorer, screenshot capture (PNG, JPEG, WebP) with optional subtitle burn-in and contact sheet layouts, and built-in video trim/export.

### Audio Track & Subtitle Support
- **Multi-Track Audio:** Switch between embedded audio tracks with preferred language auto-selection.
- **Real-Time Audio Processing:** Built-in equalizer with presets, bass boost, loudness enhancer, channel routing (*Original*, *Stereo*, *Mono*, *Left*, *Right*), L/R stereo balance, and pitch preservation during speed changes.
- **Comprehensive Subtitle Formats:** Supports `SRT`, `VTT`, `ASS/SSA`, `TTML`, and `MicroDVD` with original ASS styling preservation.
- **Dual Subtitles & Custom Styling:** Display primary and secondary subtitles simultaneously with customizable font size, family, colors, outline, shadow, background opacity, line spacing, and vertical placement.
- **Online Subtitle Search & Translation:** Integrated search/download for OpenSubtitles and SubDL (using user-supplied API keys over HTTPS), plus subtitle translation via LibreTranslate, Google Cloud Translation, DeepL, or offline on-device models.

### Gesture Controls
- **Vertical Swipes:** Left/right edge-separated brightness and volume controls (with option to swap sides).
- **Horizontal Swipe:** Precision seek gesture with live timestamp/frame preview.
- **Double-Tap Seek:** Left/right tap zones with configurable skip intervals and timeout.
- **Long-Press Speed Boost:** Press and hold for temporary speed boost (e.g., 2.0x).
- **Pinch-to-Zoom & Pan:** Smooth zoom and pan across the video surface, plus haptic feedback and a player lock mode to prevent accidental touches.

### Smart Video Library & Folder Navigation
- **MediaStore & Folder Browsing:** Automatic media scanning with grid/list views, density options, sorting, `.nomedia` respect, hidden file toggle, and multi-select batch actions.
- **Movie & TV Series Library:** Automatic filename parsing, TV season/episode grouping, smart collections, custom collections, and optional user-configured TMDB metadata & poster caching.
- **Search, Favorites & Watch History:** Fast library search with resolution, duration, watched-status, and format filters, alongside Continue Watching, Favorites, and Watch History management.
- **Duplicate Detection & Storage Analytics:** Identify duplicate media files and inspect device/cache storage usage.
- **Encrypted Private Vault:** Import sensitive videos into an isolated Private Library encrypted with Android Keystore `AES-256-GCM`, protected by a PBKDF2-hashed PIN (with brute-force lockout), optional biometric unlock, auto-lock timer, and automatic exclusion from backups and normal search.

### Up Next & Queue Management
- **Watch Page "Up Next":** Displays sibling videos from the same folder and active queue directly beneath the player with sorting options.
- **Autoplay & Completion Behavior:** Configurable end-of-video actions (*Play Next*, *Stop*, *Repeat One*, *Repeat All*), shuffle, and persistent playback queues.
- **Playlists & Smart Playlists:** Create, sort, and manage custom playlists with cover support and smart playlists.

### Network Storage, Streaming, Casting & Downloads
- **Network Storage Browser:** Stream and browse files over **SMB** (SMBv2/v3), **SFTP** (with TOFU host-key verification), **WebDAV** (HTTP/HTTPS), and **FTP/FTPS** with Keystore-encrypted credentials.
- **Network URL Streaming:** Play direct/HLS/DASH URLs with encrypted custom HTTP headers (`Authorization`, `Cookie`, etc.) and cross-host redirect header stripping.
- **Google Cast:** Cast local, downloaded, or network media to Cast-enabled devices with an authenticated local media cast server and subtitle serving.
- **Offline Downloads:** Background Media3 download service supporting Wi-Fi-only or cellular modes, concurrent download limits, pause/resume, and storage selection.

### Customization & Settings
- **Curated Dark Themes:** Five built-in dark palettes — *Midnight Obsidian*, *Graphite Dark*, *AMOLED Black*, *Arctic Blue*, and *Slate Cinema* — plus *Dark*, *AMOLED*, and *Follow system* modes.
- **Custom Accent Colors:** Preset and custom accent colors with automatic WCAG contrast correction.
- **Player Controls Editor:** Choose *Standard*, *Compact*, or *Minimal* layouts, adjust control size, opacity, progress bar visibility, tool strip order, and auto-hide timeout with a live preview.
- **Organized Settings:** Dedicated sections for General, Playback, Gestures, Subtitles, Audio, Decoder & Network, Downloads, Library & Vault, Casting & Continuity, Capture & Export, Appearance, and Diagnostics.

---

## Android Compatibility

| Requirement | Specification |
|---|---|
| **Minimum Android Version** | Android 8.0 Oreo (API Level 26) |
| **Target Android Version** | Android 14 (API Level 34) |
| **Permissions Used** | Media video access (`READ_MEDIA_VIDEO` / `READ_MEDIA_VISUAL_USER_SELECTED` on Android 13–14+, `READ_EXTERNAL_STORAGE` on Android ≤ 12), Internet & Network/Wi-Fi state, Foreground Service (media playback & data sync), Notifications (`POST_NOTIFICATIONS`), Boot Completed (for persistent scheduled downloads) |

---

## Installation & APK Download

### APK Download
Official release builds are published on the GitHub Releases page:

- **Releases:** [github.com/rjali3233/NovaPlayer/releases](https://github.com/rjali3233/NovaPlayer/releases)

*(If no release binary is currently published for your build, check the Releases tab for the latest available APK.)*

### Installation Instructions
1. Download the latest `NovaPlayer` `.apk` file from the [Releases](https://github.com/rjali3233/NovaPlayer/releases) page on your Android device.
2. Open the downloaded `.apk` from your notifications or file manager.
3. If prompted, allow installation from unknown sources for your browser or file manager in Android Settings.
4. Tap **Install** and launch **NovaPlayer**.
5. Grant media access permission when prompted (or open individual files anytime via the system file picker).

---

## Screenshot Gallery

| | | | |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/1798275786057.jpg" alt="NovaPlayer Screenshot 1" width="220" /> | <img src="screenshots/1798275938654.jpg" alt="NovaPlayer Screenshot 2" width="220" /> | <img src="screenshots/1798275949009.jpg" alt="NovaPlayer Screenshot 3" width="220" /> | <img src="screenshots/1798275960072.jpg" alt="NovaPlayer Screenshot 4" width="220" /> |
| <img src="screenshots/1798276283740.jpg" alt="NovaPlayer Screenshot 5" width="220" /> | <img src="screenshots/1798276393080.jpg" alt="NovaPlayer Screenshot 6" width="220" /> | <img src="screenshots/1798276473939.jpg" alt="NovaPlayer Screenshot 7" width="220" /> | <img src="screenshots/1798276760995.jpg" alt="NovaPlayer Screenshot 8" width="220" /> |

---

## Version Information

- **Current Version:** `0.2` (`versionCode: 2`)
- **Package ID:** `com.novaplayer.app`
- **Minimum SDK:** `26` (Android 8.0)
- **Target SDK:** `34` (Android 14)

---

## Feedback & Bug Reporting

Found a bug, playback issue, or feature suggestion? Please open an issue on GitHub:

- **Issue Tracker:** [github.com/rjali3233/NovaPlayer/issues](https://github.com/rjali3233/NovaPlayer/issues)

When reporting a bug, please include:
- Your device model and Android version
- NovaPlayer version (`0.2`)
- Media format/source type (local file, SMB/SFTP/WebDAV, HLS/DASH stream, Cast, etc.)
- Clear steps to reproduce the issue

---

## Future Roadmap

- Physical device validation across diverse Android screen sizes, tablets, and Android TV/external displays
- Additional playback performance optimizations and startup tuning
- Expanded visual polish and accessibility refinements
- Release notes updates alongside tagged releases

---

## Copyright

Copyright © 2026 NovaPlayer (`rjali3233`). All rights reserved.

This repository and its contents are proprietary. No license is granted to copy, modify, redistribute, or use the software or assets without explicit permission from the copyright holder.
