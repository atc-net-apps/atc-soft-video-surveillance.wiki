# 🔨 Building from Source

For developers. To *use* the apps, install them instead: [CameraWall](Install-CameraWall) or the [Video Surveillance system](Install-Video-Surveillance).

## 📋 Prerequisites

- Windows 10 or 11 (the desktop apps are WPF; the server and the web client build anywhere .NET runs)
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- FFmpeg 9 shared libraries: see [FFmpeg](Install-FFmpeg); the apps offer to install them on first start

## 🛠️ Build and run

```bash
git clone https://github.com/atc-net-apps/atc-soft-video-surveillance.git
cd atc-soft-video-surveillance
dotnet build

# CameraWall
dotnet run --project src/AtcSoft.Video.Surveillance.CameraWall.Wpf.App

# The server, the web client and the desktop client together, with the Aspire dashboard
dotnet run --project src/AtcSoft.Video.Surveillance.Aspire

# The server alone, with its web client at http://localhost:8585 and the API reference at /api-reference
dotnet run --project src/AtcSoft.Video.Surveillance.Api

# The server in Docker (Linux), as compose.yaml runs it; the arm64 image builds on an x64 PC without emulation
docker compose up -d --build
docker buildx build --platform linux/arm64 -t atc-soft-video-surveillance-server:arm64 --load .

# The server MSI, from a self-contained publish
dotnet publish src/AtcSoft.Video.Surveillance.Api -c Release -r win-x64 --self-contained true -o publish-server
dotnet build setup/AtcSoft.Video.Surveillance.Server.Installer/AtcSoft.Video.Surveillance.Server.Installer.wixproj -c Release -p:PublishDir=$PWD/publish-server
```

## 🧪 Tests

```bash
dotnet test

# The engine and server tests on Linux, with the pinned FFmpeg 9 (as pull requests run them)
docker build -f docker/tests.Dockerfile -t atc-soft-video-surveillance-tests .
docker run --rm atc-soft-video-surveillance-tests
```

The server builds for `net10.0-windows` on Windows and for `net10.0` elsewhere; a test that checks something only Windows has (file access lists, drive letters, the graphics card) skips there.

The end-to-end smoke tests start the real apps and need a desktop; they run only with `ATCSOFT_E2E=1`. See [End-to-end smoke tests](E2E-Smoke-Tests).

## 📚 More for developers

- [Architecture](Architecture)
- [Motion detection storybook](Motion-Detection-Storybook)
- [24/7 soak test](Soak-Test)
- The project's working rules are in [`CLAUDE.md`](https://github.com/atc-net-apps/atc-soft-video-surveillance/blob/main/CLAUDE.md)
