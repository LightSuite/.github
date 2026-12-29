<h1 align="center">LightSuite</h1>
<p align="center"><strong>Tiny native Windows tools, one per job.</strong></p>
<p align="center">
  <img src="collage.png" alt="The Light family: LightSuite, LightAPM, LightAPO, LightMonitor, LightMusic, LightCleaner, LightTaskMgr, LightExplorer and LightCompressor" width="1000">
</p>

## The apps

- **[LightAPM](https://github.com/LightSuite/LightAPM)** — APM counter with a customizable FPS and hardware overlay for gaming, straight from ETW present events. No injection, no hooks.
- **[LightAPO](https://github.com/LightSuite/LightAPO)** — System-wide audio in one app: 31-band EQ, presets, per-app mixer, output limiter, clip guard and an MP3/MP4 recorder.
- **[LightMonitor](https://github.com/LightSuite/LightMonitor)** — Physical-monitor control over DDC/CI (brightness, contrast, RGB gain, presets, input) plus a software color layer, GUI and CLI.
- **[LightMusic](https://github.com/LightSuite/LightMusic)** — Lightweight native player for your local library, YouTube songs/playlists and internet radio.
- **[LightCleaner](https://github.com/LightSuite/LightCleaner)** — Safe, fast cleaner, scheduler, startup manager and uninstaller with the bundled Winapp2 rules. Session data is never touched unless you say so.
- **[LightTaskMgr](https://github.com/LightSuite/LightTaskMgr)** — Fast native Windows 11 task manager with Task Manager parity, live performance graphs, a tray panel and LightCleaner/LightSuite integration.
- **[LightSuite](https://github.com/LightSuite/LightSuite)** — The hub: installs, updates, uninstalls and monitors LightAPM, LightAPO, LightMonitor, LightMusic, LightCleaner, LightTaskMgr and LightExplorer from one window, with live tray panels. Every app also works fully standalone.
- **LightExplorer** *(private preview)* — Ultra-light native Windows 11 file manager with tabs, all views, preview/details panes and real file operations.
- **LightCompressor** *(private preview)* — Tiny portable Win32 file compressor (`.lcp`, ZIP, 7z, tar.zst/tar.xz) with archive browsing, extraction and a shell extension.

## Common ground

- One small native Win32 program per job — no Electron, no runtime, no service left behind.
- Windows 10 22H2 / Windows 11 x64. Portable build or all-users setup, your choice.
- Settings stay in your user profile; nothing phones home.
- MIT licensed. Created by **Daniel Khadour**.

Grab the latest build from each app's Releases page — or let the [hub](https://github.com/LightSuite/LightSuite/releases/latest) handle it.
