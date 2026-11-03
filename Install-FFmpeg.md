# 🎞️ FFmpeg

Every part of AtcSoft Video Surveillance plays and records video with **FFmpeg 9** (9.0.2), loaded inside the app. CameraWall, the Video Surveillance desktop client and the server all need it.

> 📌 **Installed from the MSI?** Then you are done: the installers include FFmpeg. This page is for building from source, for a machine where FFmpeg went missing, and for using an FFmpeg of your own.

## ✅ What is needed

- **FFmpeg 9**, a *shared* build: its `bin` folder holds the libraries (`avutil-61.dll`, `avcodec-63.dll`, `avformat-63.dll`, `avdevice-63.dll`, `avfilter-12.dll`, `swscale-10.dll`, `swresample-7.dll`) next to `ffmpeg.exe`.
- Exactly version 9: the apps load one major version of each library, so FFmpeg 8 or older is reported and not used.
- The *essentials* and *static* builds contain only `ffmpeg.exe` and do **not** work.

## 🪄 The easy way: let the app install it

When **CameraWall** or the **desktop client** starts without FFmpeg 9, it shows an *FFmpeg Setup* dialog that says what it needs and what it found, and offers to:

- **Install FFmpeg**: downloads the pinned 9.0.2 build (about 100 MB) from the [gyan.dev mirror on GitHub](https://github.com/GyanD/codexffmpeg/releases), checks its SHA-256 and puts it in `%ProgramData%\AtcSoft\ffmpeg\9.0.2\bin`, where every app and the server find it. An FFmpeg you installed yourself is never touched.
- **Use this folder**: takes a folder you name, when it holds FFmpeg 9. The choice is remembered for the whole machine (`%ProgramData%\AtcSoft\ffmpeg\folder.txt`).

The **server** has no dialog. Without FFmpeg 9 it logs what is missing and exits with code 1. Start it once with `--install-ffmpeg` to install it:

```powershell
AtcSoft.Video.Surveillance.Api.exe --install-ffmpeg
```

## 🖐️ By hand

Download a shared FFmpeg 9 build, for example [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) `ffmpeg-9.0.2-full_build-shared` or [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases) `…-win64-gpl-shared-9.0.zip`, and copy everything in its `bin` folder to one of the folders below.

## 🔎 Where the apps look

The first folder whose libraries are all FFmpeg 9 is used:

| # | Folder | Notes |
|---|---|---|
| 1 | The folder the app is configured with | |
| 2 | `ATCSOFT_FFMPEG_PATH` | An environment variable naming a folder |
| 3 | The folder chosen in the set-up dialog | `%ProgramData%\AtcSoft\ffmpeg\folder.txt` |
| 4 | `<app folder>\ffmpeg` | What the installers use |
| 5 | `%ProgramData%\AtcSoft\ffmpeg\9.0.2\bin` | What the set-up dialog and `--install-ffmpeg` install |
| 6 | `%ProgramFiles%\ffmpeg\bin`, `%LOCALAPPDATA%\ffmpeg\bin`, `C:\ffmpeg\bin` | |
| 7 | `<app folder>`, then each folder on `PATH` | |

A folder with another FFmpeg version is reported, not used. The server's live streams run `ffmpeg.exe` from the same folder.
