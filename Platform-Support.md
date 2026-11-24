# 🧭 Platform Support

What runs where today, and what is coming. The goal: install it on whatever you have.

✅ available · 🛠️ possible today for technical users · 🔜 coming · ❌ not planned

## ✅ Today

| | 🪟 Windows | 🐧 Linux | 🍎 macOS | 🗄️ NAS (UGREEN, Synology, …) | 📱 Phone / tablet |
|---|---|---|---|---|---|
| **CameraWall** | ✅ [installer](Install-CameraWall) | ❌ | ❌ | ❌ | ❌ |
| **Server** | ✅ [installer](Install-Video-Surveillance#-the-server-on-windows) (a Windows service), or [Docker](Install-Docker-Windows) | ✅ [Docker](Install-Docker) | ✅ [Docker Desktop](Install-Docker#-macos) | ✅ [Docker](Install-Docker#%EF%B8%8F-ugreen-nas) | — |
| **Desktop client** | ✅ [installer](Install-Video-Surveillance#%EF%B8%8F-the-desktop-client) | ❌ | ❌ | — | — |
| **Web client** | ✅ [browser](Install-Video-Surveillance#-the-web-client) | ✅ browser | ✅ browser | — | ✅ browser |

- **The installers** are for 64-bit Windows 10 (version 2004 or later) and Windows 11 on Intel/AMD; the server installer also for Windows Server 2019 and later. CameraWall and the desktop client need the [.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0); the server installer needs nothing else.
- **The Docker image** (`ghcr.io/atc-net-apps/atc-soft-video-surveillance-server`) is for 64-bit Intel/AMD (`amd64`) and ARM (`arm64`), with the web client and FFmpeg inside.
- **The web client** comes with the server: `http://<server>:8585` in any browser. A zip for hosting it elsewhere is in each release.

What only the Windows server has: **USB cameras** and **hardware decoding**. The server in Docker reads network cameras and decodes on the processor.

## 🔜 Coming

1. **Step-by-step guides checked on real devices**: UGREEN (UGOS Pro, Docker), Synology (DSM 7.2+, Container Manager), then QNAP, Unraid and TrueNAS SCALE. The [Docker guide](Install-Docker) has the steps today; they have not been followed on each device yet.
2. **[Docker on Windows](Install-Docker-Windows) checked on real PCs**: with Docker Desktop, and without it (Docker Engine in WSL2, recording with nobody signed in). The guide has the steps today; they have not been followed from start to end yet.
3. **[IIS in front of the server](Install-IIS) checked on a Windows Server**. The guide and the `web.config` in each release are there today.
4. **Hardware decoding in Docker** (VAAPI, for Intel NAS and mini PCs), when the processor's work shows on a real NAS.

Not planned: native macOS or Linux versions of CameraWall and the desktop client. On those systems, the web client is the way in.

## 📷 What each platform needs from the cameras

The same everywhere: cameras that stream **RTSP**, **HTTP** or **HTTPS** on your network. **USB** cameras work on Windows only (in CameraWall, or plugged into a Windows server); see [USB cameras](USB-Cameras).

Missing your platform? Tell us in an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues).
