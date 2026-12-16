# SpotArc Downloads

This repository holds **only the finished install files**. The application
source lives in a private repository — there is no code here.

## Download the latest

| Platform | File | Direct link |
| --- | --- | --- |
| Android | **APK** (debug-signed, sideload it) | [`SpotArc-latest.apk`](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/download/mobile-latest/SpotArc-latest.apk) |
| iPhone / iPad | **IPA** (unsigned — sign with eSign, AltStore or Sideloadly) | [`SpotArc-latest-unsigned.ipa`](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/download/mobile-latest/SpotArc-latest-unsigned.ipa) |
| Windows | **Portable ZIP** (unzip and run `SpotArc\SpotArc.exe`) | [`SpotArc-0.9.30-win64.zip`](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/download/windows-latest/SpotArc-0.9.30-win64.zip) |
| Windows | **Installer** | [`SpotArc-Setup-0.9.30-win64.exe`](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/download/windows-latest/SpotArc-Setup-0.9.30-win64.exe) |

> GitHub's page shows the files under **Assets** on each release. If a release
> page looks empty, click **Assets** to expand the list, or use the direct
> links above.

## Versioned releases

| Release | What it is |
| --- | --- |
| [mobile-latest](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-latest) | Newest Android APK + iOS IPA |
| [mobile-v0.9.37](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.37) | SpotArc Browser, the SpotArc player (this build) |
| [mobile-v0.9.36](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.36) | Custom Library player |
| [mobile-v0.9.35](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/mobile-v0.9.35) | Phone UI, Library downloads, Goojara |
| [windows-latest](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/windows-latest) | Newest Windows ZIP + installer |
| [v0.9.30](https://github.com/jacekleinser-cell/SpotArc-Downloads/releases/tag/v0.9.30) | Windows 0.9.30 |

All releases: <https://github.com/jacekleinser-cell/SpotArc-Downloads/releases>

## Install notes

* **Android** — enable "Install unknown apps" for your browser or file manager,
  then open the APK. It is debug-signed, so uninstall the previous SpotArc
  before installing a new build (the signing key changes between CI builds).
* **iPhone / iPad** — the IPA is unsigned. Sign it with eSign, AltStore or
  Sideloadly using your own Apple ID before installing.
* **Windows** — the portable ZIP needs no install; the setup EXE is a normal
  installer. Windows may show a SmartScreen prompt because the build is not
  code-signed; choose "More info → Run anyway".
