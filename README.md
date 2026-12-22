# SpotArc Downloads

This repository holds **only the finished install files**. The application
source lives in a private repository — there is no code here.

## Download the latest

| Platform | File | Direct link |
| --- | --- | --- |
| Android | **APK** 0.10.4 (debug-signed, sideload it) | [`SpotArc-latest.apk`](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/download/mobile-latest/SpotArc-latest.apk) |
| iPhone / iPad | **IPA** 0.10.4 (unsigned — sign with eSign, AltStore or Sideloadly) | [`SpotArc-latest-unsigned.ipa`](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/download/mobile-latest/SpotArc-latest-unsigned.ipa) |
| Windows | **Portable ZIP** 0.9.31 (unzip and run `SpotArc\SpotArc.exe`) | [`SpotArc-0.9.31-win64.zip`](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/download/windows-latest/SpotArc-0.9.31-win64.zip) |
| Windows | **Installer** 0.9.31 | [`SpotArc-Setup-0.9.31-win64.exe`](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/download/windows-latest/SpotArc-Setup-0.9.31-win64.exe) |

> GitHub's page shows the files under **Assets** on each release. If a release
> page looks empty, click **Assets** to expand the list, or use the direct
> links above.

## What's new in 0.10.4 mobile

* **Real built-in browser:** the Browser tab opens a native SpotArc browser with its own Back / Forward / Home / Reload toolbar, address bar, **Download this page** and **Close** buttons above a dedicated WebView. There is no injected pop-up bar and no top "SpotArc" app bar. The start page has Google search and quick starts to the supported sites.
* **Honest DRM messages:** SpotArc only reports DRM when a manifest or yt-dlp actually proves it. Sites like Tubi are checked like any page and show their real result or error instead of a made-up DRM warning.
* **Notifications:** Android and iOS notifications for finished downloads, failed downloads, saved imports and new versions - including banners while the app is open.
* **Background import:** files picked from the device copy into `Library/Imported` in the background and notify when ready.
* **Much faster downloads:** direct movies use 32 parallel connections on phones, 1 MiB chunks and a dedicated range-download pool; yt-dlp/aria2c run 16-way fragments. The total stays the real, locked size.
* **Full iOS parity:** the same browser, notifications, background import, share sheet, picture-in-picture, inline video, WebView gestures and update checks as Android.
* **0.10.4 polish:** the browser hides the keyboard as soon as you navigate; Back/Forward arrows stay visible and dim when unavailable; plain web pages show the real "not a video or audio file" message with no irrelevant Best Quality button; the browser status clears when moving to another page; closing the browser refreshes Library and Downloads immediately; local addresses show in the address bar and can be probed.

## What's new in 0.10.3 mobile

* Native browser section with its own toolbar and WebView (no injected bar, no top app bar).
* DRM is only reported from real evidence; Tubi and other sites show real results/errors.
* Notifications for finished/failed downloads, imports and updates; background import.
* 32-way direct downloads and 16-way fragments.
* Full iOS parity. Superseded by 0.10.4 polish.

## What's new in 0.10.2 mobile

* **Probe fix:** plain web pages (like https://example.com/) are no longer offered as "Original quality" video when yt-dlp cannot read the page. Direct video/audio links (including extension-less octet-stream files) still work, and pages with an embedded video now report the real media size.
* **Everything from 0.10.1:** own browser with Google search and quality sheet (Best Quality + CC subtitles toggle), locked download totals, 16-way maniac-speed direct downloads, folders / favorites / select / import, CC captions, picture-in-picture, notifications and update banner, Android Share target, new SpotArc orbit logo, "Made by Jace" in Settings.
* **0.10.1 fixes:** document picker no longer crashes on return; files copy in the background into Library/Imported; iPhone's "Event loop stopped before Future completed." crash is fixed.

## What's new in 0.10.1 mobile

* **Fixed:** download totals ("of 1.2 GB") are now the real, locked size and never change; downloads stuck at 100% after closing the app are marked Interrupted; iPhone's "Event loop stopped before Future completed." crash is fixed.
* **Maniac speed:** 16 parallel byte ranges on phones (24 on desktop), 512 KiB reads, `.part` files appear in the Library only when complete.
* **Own browser:** floating SpotArc bar with its own Google search box; Download opens a quality sheet with every available quality, a big **Best Quality** button, and a **Download subtitles (CC)** toggle. One movie per page instead of a pile of segment links.
* **Library:** folders, favorites (star in the search bar or on cards), Select mode with Select all / Move / Share / Delete, and import your own videos/audio from the device.
* **Player:** CC captions, picture-in-picture, polished controls.
* **Notifications and updates:** Android notifications for finished downloads, imports and new versions; Settings shows an update card, "Made by Jace" and the version.
* **Android Share target:** share a link from Chrome/Google to SpotArc to open it in the SpotArc browser; share videos/audio to save them to your Library.
* **New logo:** green orbit arc around a play triangle, with smooth splash/header animations.
* **0.10.1 fix:** the Android document picker no longer crashes on return, picked files copy in the background, and plain web pages are no longer offered as downloadable videos.

## What's new in 0.9.43 mobile

* **Browser lives in the bottom bar.** Songs, Movies, **Browser**, Library,
  Downloads. The globe button at the top is gone, and More no longer has
  "Open browser".
* **Google-first browser.** Tapping Browser and pressing Open (or Enter)
  with an empty box goes straight to google.com; searches use Google, and the
  Google quick-start chip sits first. Any site or video page still gets the
  SpotArc bar with Download buttons for the media it finds.
* **Stock Android title bar removed.** The teal "SpotArc" ActionBar and its
  "About" overflow are gone (Material 3 NoActionBar theme); the status bar and
  splash screen blend into the app's `#080b11` background. The redundant
  "About" group is also gone from Settings.
* **Updates install in place.** 0.9.42 and 0.9.43 keep the same signing key as
  0.9.41, so they install straight over the previous version and keep your
  Library and settings.

## What's new in 0.9.41 mobile / 0.9.31 Windows

Movie downloads are faster and much lighter. Direct single-file links
(Goojara, scene hosts, TV/movie pages) are fetched as parallel byte ranges —
eight connections on the phone, sixteen on Windows — and each range streams
straight into its place in the finished file:

* On a host that throttles every connection to 2 MB/s, a 120 MB movie now
  arrives at about 12.6 MB/s (10 seconds) on the phone instead of 2 MB/s
  (a full minute).
* Peak memory for that download falls from 165 MiB to 18 MiB, so big movies no
  longer risk running the phone out of memory.
* Progress is reported four times a second by the downloader and always
  finishes at 100%; **Cancel** stops on the next 256 KiB instead of waiting for
  a whole range.
* The file is written to disk once; hosts that do not support byte ranges now
  download in one clean stream instead of failing.

Android 0.9.41 fixes app updates: the build now re-signs the APK with one
long-lived key and fails if the signer does not match, so every build from
0.9.41 onward installs straight over the last one and keeps your Library and
settings. Because 0.9.39 and 0.9.40 accidentally shipped with one-off keys,
uninstall the app once before installing 0.9.41 if you have 0.9.40 or older.

## Versioned releases

| Release | What it is |
| --- | --- |
| [mobile-latest](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-latest) | Newest Android APK + iOS IPA (currently 0.10.4) |
| [mobile-v0.10.4](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.10.4) | Real built-in browser, honest DRM, notifications, background import, 32-way speed, iOS parity + browser polish |
| [mobile-v0.10.3](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.10.3) | Real built-in browser, honest DRM, notifications, background import, 32-way speed, iOS parity (superseded by 0.10.4) |
| [mobile-v0.10.2](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.10.2) | Probe fix: plain web pages rejected; embedded video pages report real media size (includes all 0.10.1 fixes) |
| [mobile-v0.10.1](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.10.1) | Own browser + quality picker, locked totals, folders/favorites/import, CC, PiP, notifications, share target, new logo |
| [mobile-v0.10.0](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.10.0) | First 0.10.0 build (superseded by 0.10.1) |
| [mobile-v0.9.43](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.43) | Browser in the bottom bar, Google-first, no stock Android title bar |
| [mobile-v0.9.42](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.42) | Browser in the bottom bar, Google search |
| [mobile-v0.9.41](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.41) | Stable Android signing key, faster movie downloads |
| [mobile-v0.9.40](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.40) | Faster, leaner movie downloads |
| [mobile-v0.9.39](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.39) | Fixed Android signing key, Download page fallback |
| [mobile-v0.9.38](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.38) | SpotArc Browser: Download page fallback |
| [mobile-v0.9.37](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.37) | SpotArc Browser with the media bar |
| [mobile-v0.9.36](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.36) | Custom Library player |
| [mobile-v0.9.35](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.35) | Phone UI, Library downloads, Goojara |
| [windows-latest](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/windows-latest) | Newest Windows ZIP + installer (currently 0.9.31) |
| [v0.9.31](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/v0.9.31) | Windows: faster, leaner movie downloads |
| [v0.9.30](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/v0.9.30) | Windows 0.9.30 |

All releases: <https://github.com/jacekleinser-cell/SpotArc-Downloads/releases>

## Install notes

* **Android** — enable "Install unknown apps" for your browser or file manager,
  then open the APK. From 0.9.41 onward every build uses the same signing key,
  so updates install straight over the old app and keep your Library. A phone
  still on 0.9.40 or earlier needs one uninstall first.
* **iPhone / iPad** — the IPA is unsigned. Sign it with eSign, AltStore or
  Sideloadly using your own Apple ID before installing.
* **Windows** — the portable ZIP needs no install; the setup EXE is a normal
  installer. Windows may show a SmartScreen prompt because the build is not
  code-signed; choose "More info → Run anyway".
