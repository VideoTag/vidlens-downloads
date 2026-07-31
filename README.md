# Vidlens Downloader

Desktop companion for **[vidlens.net](https://vidlens.net)** — saves a video and its
subtitles to your computer so you can annotate and review them offline.

## [⬇ Download the latest release](https://github.com/VideoTag/vidlens-downloads/releases/latest)

| Platform | File |
|---|---|
| Windows 10/11 | `.exe` installer |
| macOS 10.15+ | `.dmg` |
| Linux | `.AppImage` or `.deb` |

Verify your download against the `SHA256SUMS.txt` published with each release.

## What it does

Paste a link, pick a quality, get the video — plus subtitles if you want them.
A web page cannot fetch protected video streams; a desktop app can. It wraps the
public-domain **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** engine, which supports
over a thousand sites and is fetched on first run, checksum-verified before it ever runs.

- Runs entirely on your machine — no account, no telemetry, nothing uploaded
- About 1.8 MB installed: it uses the system WebView rather than bundling a browser
- Does not break DRM, and never will

## First launch

These builds are **not code-signed yet**, so your system will warn you once:

- **Windows**: *More info → Run anyway*
- **macOS**: right-click the app → *Open* → *Open*

## Please download responsibly

Many platforms — YouTube included — restrict downloading in their terms of service.
Use this only for material you have the right to keep: your own uploads,
Creative-Commons works, content you have permission for, or where the platform allows
offline copies. You are responsible for what you download.

## Source

This repository hosts **installers only**. The application source is not public.
Issues and feature requests are welcome here.
