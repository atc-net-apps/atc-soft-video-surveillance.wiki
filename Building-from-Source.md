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

# The server alone
dotnet run --project src/AtcSoft.Video.Surveillance.Api
```

## 🧪 Tests

```bash
dotnet test
```

The end-to-end smoke tests start the real apps and need a desktop; they run only with `ATCSOFT_E2E=1`. See [End-to-end smoke tests](E2E-Smoke-Tests).

## 📚 More for developers

- [Architecture](Architecture)
- [Motion detection storybook](Motion-Detection-Storybook)
- [24/7 soak test](Soak-Test)
- The project's working rules are in [`CLAUDE.md`](https://github.com/atc-net-apps/atc-soft-video-surveillance/blob/main/CLAUDE.md)
