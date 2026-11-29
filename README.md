# Glass OS

**A liquid-glass home screen for Android TV — native, smooth, built from scratch.**

🌐 **Website: [glass-os-dmr.web.app](https://glass-os-dmr.web.app)** · ⬇️ **[Download the latest APK (5.1.1)](../../releases/latest)**

Glass OS replaces the stock Android TV launcher with a translucent "liquid glass" interface inspired by iOS 26, visionOS and tvOS. It is fully native (no WebView): every glass panel is pre-rendered once and each frame only moves images, so it stays fluid even on a budget TV.

![Glass OS home screen](screenshots/home-v5.jpg)

## What's new in 5.1

- **A real glass lens in the dock** — the selected app sits under a lens that actually refracts what is behind it: flat in the middle, bending the neighbouring icons at the edge, with light from the top left, Fresnel shine and exact colour dispersion. It squeezes when you press OK.
- **Dark or light icons** — Settings → *Icons and theme*: dark icons on graphite, or the original app colours with clearer glass.
- **Sharper everything** — icons and dock rendered at 2×.

![The dock with the glass lens](screenshots/home-v51.jpg)

## 5.0

- **Cinematic start-up** — a drop of glass becomes a pill, then the whole screen.
- **Morphing** — panels grow out of the tile you selected and melt back into it.
- **Parallax** and light reflections that run along the glass edges.
- **Glass themes** — auto, light or dark.
- **New wallpapers** — Dolomites, Northern Lights, Lake Braies.
- **Photo screensaver** with a slow Ken Burns zoom.
- **Continue watching** row (on TVs that share it).

| Northern Lights | Dolomites |
|---|---|
| ![Northern Lights](screenshots/aurora.jpg) | ![Dolomites](screenshots/dolomites.jpg) |

## 4.0

- **All-new search** — glass keyboard, apps and results as you type, or type from your phone.
- **Smoother** — fades all the way, instant return to Home.
- **Smarter alerts** — goal alerts only when someone actually scores.
- **Lots of fixes** — screensaver, apps not opening, PIN, widgets.

| Search | What's new |
|---|---|
| ![Search](screenshots/search.jpg) | ![What's new](screenshots/whats-new.jpg) |

## Features

- **Liquid glass everywhere** — real background refraction on every panel and a glass lens that slides between apps with spring physics.
- **Glass clock with depth** — like the iPhone lock screen, the city skyline stands in front of the time.
- **Widgets** — weather, calendar, rain in the next 12 hours, temperature; in Pro, six slots picked from 24 options (F1, MotoGP, ATP, WTA, Serie A, Premier League, LaLiga, Champions League, NBA, NFL, NHL, MLB, PGA golf, UFC and more).
- **Control Center** — volume, Bluetooth, Wi-Fi, picture, performance mode and HDMI inputs in one panel.
- **Profiles** — "Who's watching?", with an optional PIN.
- **Music player** — cover art and synced lyrics for what's playing.
- **Phone remote** — scan the QR code and your phone becomes a remote and keyboard.
- **Auto updates** — new versions download by themselves; one OK on the remote installs them.

| Depth effect | Control Center |
|---|---|
| ![The skyline stands in front of the clock](screenshots/home-newyork.jpg) | ![Control Center](screenshots/control-center.jpg) |

| Pick your widgets (Pro) | Champions League |
|---|---|
| ![Widget settings](screenshots/widgets-settings.jpg) | ![Champions League](screenshots/champions-league.jpg) |

![Who's watching](screenshots/profiles.jpg)

## Free and Pro

| | Free | Pro |
|---|---|---|
| Liquid-glass home, clock, dock, Control Center, search | ✓ | ✓ |
| Weather, rain, temperature, calendar widgets | ✓ | ✓ |
| Sports widgets and custom layout | | ✓ |
| More wallpapers, alerts, extra profiles, phone remote, statistics | | ✓ |
| Price | 0 € | 4.99 € one time — coming soon on Google Play |

No ads, no subscription.

## Install

1. Download `GlassOS.apk` from the [website](https://glass-os-dmr.web.app) or from [Releases](../../releases/latest).
2. Install it on an Android TV / Google TV (Android 6+) with "Install unknown apps" enabled (for example with the free *Downloader* app), or via `adb install`.
3. Open Glass OS and pick your profile.

Optional, via adb, so Glass OS can show the music player and alerts over other apps:
```
adb shell appops set it.damore.glasstv SYSTEM_ALERT_WINDOW allow
adb shell cmd notification allow_listener it.damore.glasstv/it.damore.glasstv.MediaListener
```

## Tech

Native Java: one custom View drawn on a hardware-accelerated Canvas, glass panels pre-rendered into bitmaps, spring animations on the Choreographer. The dock lens is a mesh (`drawVertices`) over a 2× snapshot of the dock, with per-vertex Fresnel and RGB dispersion. Tuned frame by frame on a real budget TCL TV: the dock runs at the panel's full refresh rate with no dropped frames.

Made by **Lorenzo Damore**.
