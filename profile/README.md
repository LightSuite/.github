<div align="center">
  <img src="assets/icon.png" alt="LightSuite app icon" width="96">
  <h1>LightSuite</h1>
  <p><strong>Tiny native Windows tools. One small app per job.</strong></p>
  <p>Fourteen focused Windows programs written in C and C++ directly against Win32: a music player, file manager, cleaner, task manager, audio toolkit, monitor control, gaming HUD, compressor, video cutter, data diff, converter, transcriber, file previewer and the hub that keeps them updated. Each one is a small standalone exe, with no Electron, no browser runtime and no telemetry.</p>
  <p>
    <a href="https://github.com/LightSuite/LightSuite/releases/latest"><img src="https://img.shields.io/github/v/release/LightSuite/LightSuite?style=flat&label=hub%20release&color=08C" alt="LightSuite hub latest release"></a>
    <img src="https://img.shields.io/badge/Windows%2010%2022H2%20%7C%2011%20x64-4493F8?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 22H2 and Windows 11 x64">
    <img src="https://img.shields.io/badge/license-MIT-08C?style=flat" alt="MIT License">
  </p>
  <p>
    <a href="https://github.com/LightSuite/LightSuite/releases/latest">Download LightSuite</a> ·
    <a href="#apps">Apps</a> ·
    <a href="#why-light">Why Light</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#usage">Usage</a> ·
    <a href="#building-from-source">Build from source</a> ·
    <a href="#notes">Notes</a>
  </p>
</div>

<p align="center">
  <img src="collage.png" alt="The Light family: LightSuite, LightMusic, LightExplorer, LightCleaner, LightTaskMgr, LightAPO, LightAPM, LightMonitor and LightCompressor" width="100%">
</p>

<p align="center">
  <img src="collage-2.png" alt="More Light apps: LightCut, LightDataDiff, LightConvert, LightTranscribe and LightPreview" width="100%">
</p>

## Why Light

Most Windows utilities that look modern today are a browser wearing a trench coat: 100+ MB downloads, hundreds of MB of memory, background update services and the occasional telemetry endpoint. The Light apps draw their own interface natively, ship as small exes, stay quiet in the background and each one does a single job well. You can install just the ones you want, or let the LightSuite hub manage the whole family from one window.

| | Light family | Typical Electron/WebView utility |
| --- | --- | --- |
| Runs a web browser inside | **No** | Yes |
| Footprint with the nine core apps open | **191 MB working set / 217 MB private** | Hundreds of MB per app |
| Installed size of the nine core apps | **~89 MB** | Often larger per app |
| Telemetry or background services | **None** | Often present |
| Each app installable on its own | **Yes** | Rarely |
| Open source | **MIT** | Varies |

<sub>Measured on the same Windows 11 PC after launching the nine core apps (LightSuite, LightMusic, LightExplorer, LightCleaner, LightTaskMgr, LightAPO, LightAPM, LightMonitor and LightCompressor) and letting them settle: 191.4 MB working set and 217.4 MB private memory, 0.65% total CPU and nearly zero disk activity while idle, 36 threads and 2,814 handles. Their nine installed folders add up to about 88.9 MB.</sub>

## Table of contents

- [Why Light](#why-light)
- [Apps](#apps)
- [Common ground](#common-ground)
- [Installation](#installation)
- [Usage](#usage)
- [Building from source](#building-from-source)
- [Notes](#notes)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Apps

<table>
<tr>
<td width="50%" valign="top">

### LightSuite
The hub: one window that installs, updates, uninstalls and monitors every Light app, and mirrors each running app's live controls. Every app also works fully standalone.

[Download LightSuite](https://github.com/LightSuite/LightSuite/releases/latest) · [Repository](https://github.com/LightSuite/LightSuite)

<img src="assets/lightsuite.png" alt="LightSuite hub home page" width="100%" />

</td>
<td width="50%" valign="top">

### LightMusic
YouTube Music, your local library and internet radio in one fast window: playlists, queue, autoplay, global hotkeys, tray quick panel and exportable profiles.

[Download LightMusic](https://github.com/LightSuite/LightMusic/releases/latest) · [Repository](https://github.com/LightSuite/LightMusic)

<img src="assets/lightmusic.png" alt="LightMusic main window" width="100%" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### LightExplorer
A file manager that looks and feels like Windows 11 Explorer: tabs, all views, multi-file previews, details pane, real file operations and a reversible default-manager toggle.

[Download LightExplorer](https://github.com/LightSuite/LightExplorer/releases/latest) · [Repository](https://github.com/LightSuite/LightExplorer)

<img src="assets/lightexplorer.png" alt="LightExplorer folder view" width="100%" />

</td>
<td width="50%" valign="top">

### LightCleaner
Cleaner, scheduler, startup manager and uninstaller in one safe app. Rules are classified by risk, session data stays unless you confirm it, and Optimize and Debloat changes are reversible.

[Download LightCleaner](https://github.com/LightSuite/LightCleaner/releases/latest) · [Repository](https://github.com/LightSuite/LightCleaner)

<img src="assets/lightcleaner.png" alt="LightCleaner clean page" width="100%" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### LightTaskMgr
A fast Windows 11 task manager with processes, performance graphs, services, startup apps, locked-file finder and a tray panel. Honest metrics, no fabricated values.

[Download LightTaskMgr](https://github.com/LightSuite/LightTaskMgr/releases/latest) · [Repository](https://github.com/LightSuite/LightTaskMgr)

<img src="assets/lighttaskmgr.png" alt="LightTaskMgr processes page" width="100%" />

</td>
<td width="50%" valign="top">

### LightAPO
Your whole audio chain in one app: 31-band EQ, presets, per-app mixer, limiter, clip guard, MP3/MP4 recorder and Realtek controls.

[Download LightAPO](https://github.com/LightSuite/LightAPO/releases/latest) · [Repository](https://github.com/LightSuite/LightAPO)

<img src="assets/lightapo.png" alt="LightAPO main window" width="100%" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### LightAPM
A gaming HUD for APM, FPS, temperatures and hardware usage: compact topmost overlay, session history and tray quick panel, reading FPS straight from ETW with no hooks or injection.

[Download LightAPM](https://github.com/LightSuite/LightAPM/releases/latest) · [Repository](https://github.com/LightSuite/LightAPM)

<img src="assets/lightapm.png" alt="LightAPM main window" width="100%" />

</td>
<td width="50%" valign="top">

### LightMonitor
Physical monitor control over DDC/CI (brightness, contrast, RGB gains, color preset, input source) plus a software color layer for what DDC/CI cannot do, with GUI and CLI.

[Download LightMonitor](https://github.com/LightSuite/LightMonitor/releases/latest) · [Repository](https://github.com/LightSuite/LightMonitor)

<img src="assets/lightmonitor.png" alt="LightMonitor main window" width="100%" />

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### LightCompressor
A tiny portable compressor and archive browser for `.lcp`, ZIP, 7z, tar.zst and tar.xz, with extraction and a shell extension. GUI and CLI in one small exe.

[Download LightCompressor](https://github.com/LightSuite/LightCompressor/releases/latest) · [Repository](https://github.com/LightSuite/LightCompressor)

<img src="assets/lightcompressor.png" alt="LightCompressor main window" width="100%" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### LightCut
Cut and join MP4, MOV and M4V videos without re-encoding, including fragmented MP4 recordings, with a keyframe-aware timeline, privacy cleanup and a portable 300 KB exe.

[Download LightCut](https://github.com/LightSuite/LightCut/releases/latest) · [Repository](https://github.com/LightSuite/LightCut)

<img src="assets/lightcut.png" alt="LightCut main window" width="100%" />

</td>
<td width="50%" valign="top">

### LightDataDiff
Compare two CSV files or Excel workbooks by key and see every added, removed and changed cell, with a change map, search and Excel export in one portable exe.

[Download LightDataDiff](https://github.com/LightSuite/LightDataDiff/releases/latest) · [Repository](https://github.com/LightSuite/LightDataDiff)

<img src="assets/lightdatadiff.png" alt="LightDataDiff comparing two price lists" width="100%" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### LightConvert
Convert images, PDFs, documents, spreadsheets, audio, video and archives on your PC, previewing every target format before saving. One portable exe, no network.

[Download LightConvert](https://github.com/LightSuite/LightConvert/releases/latest) · [Repository](https://github.com/LightSuite/LightConvert)

<img src="assets/lightconvert.png" alt="LightConvert main window" width="100%" />

</td>
<td width="50%" valign="top">

### LightTranscribe
Turn links, videos, YouTube lists and folders into Markdown, SRT subtitles and JSONL on your own PC with Whisper on the graphics card or processor.

[Download LightTranscribe](https://github.com/LightSuite/LightTranscribe/releases/latest) · [Repository](https://github.com/LightSuite/LightTranscribe)

<img src="assets/lighttranscribe.png" alt="LightTranscribe main window" width="100%" />

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### LightPreview
Select a file in Explorer and press Space to preview photos, PDFs, audio, video, text and more, with a thumbnail grid, slideshow, trimming and quick annotations.

[Download LightPreview](https://github.com/LightSuite/LightPreview/releases/latest) · [Repository](https://github.com/LightSuite/LightPreview)

<img src="assets/lightpreview.png" alt="LightPreview showing a landscape photo" width="100%" />

</td>
</tr>
</table>

## Common ground

- **One app, one job:** each program is a standalone Win32 exe. Install, move or remove it without touching the rest.
- **Native, not wrapped:** C and C++ compiled directly against Win32; no WinUI, no Electron, no WebView runtime.
- **Works together, never required:** the hub talks to running apps over a local file bus (LightLink). Close the hub and everything keeps working.
- **Quiet by default:** no telemetry, no background services, no account. Network access happens only when you ask for an update, a download, radio or YouTube.
- **Portable or installed:** most apps ship as a portable zip and an all-users setup with SHA-256 sidecars, for Windows 10 22H2 and Windows 11 x64.

## Installation

The easiest path is the [LightSuite hub](https://github.com/LightSuite/LightSuite/releases/latest): install it, pick the apps you want and let it download, verify and update them. Each app also publishes its own setup and portable zip on its Releases page (linked above), so you can install any piece on its own.

<details>
<summary><b>Per-app installers</b></summary>

Every repository releases a setup executable and a portable zip with `.sha256` sidecars. Setup installs for all users where needed (LightExplorer installs per user without admin), and uninstall is handled from Windows Settings. Settings live in your user profile and are removed only when you tick the option or pass `--remove-data` where supported.

</details>

## Usage

| To… | Do this |
| --- | --- |
| **Install or update the family** | Open **LightSuite**, pick an app and press **Install** or **Update**. It checks the `.sha256` sidecar before running anything. |
| **Control a running app from the hub** | Open the app's page in LightSuite; its tray controls are mirrored there and sent over LightLink. |
| **Use an app on its own** | Run it from the Start menu or the portable folder. No hub is required. |
| **Start quietly** | LightSuite and most apps start minimized to the tray (for example `LightSuite.exe --minimized`); closing a window hides to the tray. |
| **Run a quick control** | Single-click a tray icon for the quick panel, double-click for the full window. |
| **Remove an app** | Uninstall it from Windows Settings or from its page in LightSuite. Other apps stay untouched. |

## Building from source

Each repository builds itself from source with MinGW-w64 (LightAPO uses MSVC, LightMonitor is plain C). Every app README has the exact commands for its own build, tests and windowless harness; all of them follow the same gate (`scripts\build.bat`) and print `BUILD_OK` on success.

## Notes

- LightSuite is the only app that talks to GitHub for release metadata and downloads; the other apps check for updates only when you ask them to.
- LightCleaner and LightTaskMgr request administrator rights because their core features need them; LightAPO, LightMonitor and LightExplorer install or run without admin for normal use.
- Everything is developed in an isolated DEV build (`*-DEV.exe` / `--dev`) with blocked system side effects, so the test harness never touches your real files, registry or running apps.
- Windows 10 22H2 and Windows 11 x64 are the supported targets. The apps are unofficial native clients and can be affected by changes in Windows or third-party services (YouTube, radio directories, monitor firmware).

## Contributing

Found a bug or have an idea? Open an issue on the affected repository. Screenshots and the exact error message help a lot.

## License

Free and open source under the [MIT License](https://github.com/LightSuite/LightSuite/blob/main/LICENSE). Built by **Daniel Khadour**.

## Acknowledgements

- Winapp2.ini rules in LightCleaner are maintained by [MoscaDotTo/Winapp2](https://github.com/MoscaDotTo/Winapp2) (CC-BY-SA-4.0); LightCleaner's Optimize tweaks were informed by ExplorerTune, WinUtil and Winhance.
- LightAPM's ETW FPS counter, LightAPO's APO/DSP pipeline, LightCompressor's in-process codecs and the rest of the family are built on Windows' own Win32, DirectWrite, WIC, WASAPI and shell APIs.
- Icons follow the Windows 11 Fluent look with system fonts; no third-party UI framework is bundled.
