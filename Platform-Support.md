# 🧭 Platform Support

What runs where today, and what is coming. The goal: install it on whatever you have.

✅ available · 🛠️ possible today for technical users · 🔜 coming · ❌ not planned

## Today

| | 🪟 Windows | 🐧 Linux | 🍎 macOS | 🗄️ NAS (UGREEN, Synology, …) | 📱 Phone / tablet |
|---|---|---|---|---|---|
| **CameraWall** | ✅ [installer](Install-CameraWall) | ❌ | ❌ | ❌ | ❌ |
| **Server** | 🛠️ [build and run it](Install-Video-Surveillance#-the-server-on-windows-today) | 🔜 Docker | 🔜 Docker Desktop | 🔜 Docker | — |
| **Desktop client** | ✅ [installer](Install-Video-Surveillance#%EF%B8%8F-the-desktop-client) | ❌ | ❌ | — | — |
| **Web client** | 🛠️ [host it yourself](Install-Video-Surveillance#-the-web-client-today) | 🛠️ browser | 🛠️ browser | — | 🛠️ browser |

Both installers are for 64-bit Windows 10 (version 2004 or later) and Windows 11 on Intel/AMD, and both need the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0).

## Coming

In the order it is planned (the [roadmap](https://github.com/atc-net-apps/atc-soft-video-surveillance/blob/main/plans/roadmap.md) has the details):

1. **The web client served by the server**: open `http://<server>:5000` in any browser, phone included, with nothing else to host or update.
2. **A server installer for Windows**: the server as a Windows service that starts with Windows, with the firewall opened, in the release next to the other installers.
3. **The server on Linux**, published as **one Docker image** (the server with its web client) for `amd64` and `arm64`, with motion detection, thumbnails and preview pictures from the first release. It covers Docker Desktop on macOS (Intel and Apple silicon) and Windows, Linux servers, and every NAS that runs Docker.
4. **Step-by-step Docker, macOS and NAS guides**, checked on real devices: UGREEN (UGOS Pro, Docker), Synology (DSM 7.2+, Container Manager), then QNAP, Unraid and TrueNAS SCALE.

Not planned: native macOS or Linux versions of CameraWall and the desktop client. On those systems, the web client is the way in.

## What each platform needs from the cameras

The same everywhere: cameras that stream **RTSP**, **HTTP** or **HTTPS** on your network. **USB** cameras work on Windows only (in CameraWall, or plugged into a Windows server); see [USB cameras](USB-Cameras).

Missing your platform? Tell us in an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues).
