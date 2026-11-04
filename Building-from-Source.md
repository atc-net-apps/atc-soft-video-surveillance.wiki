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
```

## 📦 Build and try the server MSI

The MSI packs whatever is in `publish-server`, so publish again after every change, or the MSI installs the server from before it. In an ordinary PowerShell (no administrator rights needed to build), from the repository folder:

```powershell
# 1. The server, self-contained, as the release publishes it
Remove-Item publish-server -Recurse -Force -ErrorAction SilentlyContinue
dotnet publish src/AtcSoft.Video.Surveillance.Api -c Release -r win-x64 --self-contained true -o publish-server

# 2. FFmpeg 9 next to it: the service stops without it. Taken from where the apps install it
#    (run one of them once, or the server with --install-ffmpeg, if the folder is not there)
$ffmpeg = Get-ChildItem "$env:ProgramData\AtcSoft\ffmpeg" -Directory | Sort-Object Name -Descending | Select-Object -First 1
New-Item -ItemType Directory publish-server\ffmpeg -Force | Out-Null
Copy-Item "$($ffmpeg.FullName)\bin\*.dll", "$($ffmpeg.FullName)\bin\ffmpeg.exe" publish-server\ffmpeg\

# 3. The MSI, in setup\AtcSoft.Video.Surveillance.Server.Installer\bin\Release
dotnet build setup/AtcSoft.Video.Surveillance.Server.Installer/AtcSoft.Video.Surveillance.Server.Installer.wixproj -c Release -p:PublishDir="$PWD/publish-server"
```

Install it by double-clicking it; Windows asks for administrator rights (a UAC prompt), as for any program installed for all users. An installed server is upgraded in place, and its data folder (`%ProgramData%\AtcSoft\VideoSurveillance`) is kept. Then check:

1. The last page has **Open AtcSoft Video Surveillance in the browser** ticked; *Finish* opens `http://localhost:8585`.
2. A server without users asks for the first admin's user name and password, with no setup code: the browser runs on the server itself.
3. From another PC, `http://<this-pc>:8585` answers (the MSI opened the port for private and domain networks), and before the first admin exists it asks for the setup code too.
4. The service `AtcSoftVideoSurveillance` runs (`Get-Service AtcSoftVideoSurveillance`), and again after a restart of the PC.
5. A forgotten password, in a PowerShell started with *Run as administrator*: `& "C:\Program Files\AtcSoft\Video Surveillance Server\AtcSoft.Video.Surveillance.Api.exe" --reset-password <user>` stops the service, prints a new password and starts the service again.
6. Uninstalling (*Settings* > *Apps*) removes the service and the firewall rules and keeps the data folder.

To start over with no users, stop the service in a PowerShell started with *Run as administrator* and move `accounts.json` and `accounts.json.bak` out of the data folder; the next start makes a new setup code. Pull requests build the MSI the same way and install, check and uninstall it unattended on a Windows runner (`pr-validation.yml`); the installer's pages and the browser are seen only by hand.

> [!IMPORTANT]
> **🔑 Administrator rights.** A program you start by double-clicking, or a PowerShell opened the usual way, runs *without* them even when your account is an administrator; Windows then answers "Access is denied" or "Cannot open service". Start PowerShell or Notepad with right-click > *Run as administrator* (the title bar says *Administrator*) for:
>
> | What | Why |
> |---|---|
> | Installing, upgrading or uninstalling the MSI | It installs a service and firewall rules for the whole PC (Windows asks by itself) |
> | `Stop-Service`, `Start-Service`, `Restart-Service AtcSoftVideoSurveillance` | Only administrators may control a service (`Get-Service` works without) |
> | Reading `setup-code.txt`, `accounts.json` or `signing.key` in the data folder | The server keeps its secrets from the PC's other users |
> | Moving `accounts.json` aside to start over | The same |
> | `--reset-password <user>` | It reads the users and stops and starts the service |
>
> Not needed: building, publishing, `dotnet test`, opening `http://localhost:8585`, or creating the first admin in the browser on the server.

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

💡 The repository also has tools for improving the product: **Motion Lab** and **Detection Review** under `tools/`, for tuning motion detection and checking its boxes on real recordings. See [Developer tools](Developer-Tools).

- [Architecture](Architecture)
- [Developer tools](Developer-Tools)
- [Motion detection storybook](Motion-Detection-Storybook)
- [24/7 soak test](Soak-Test)
- The project's working rules are in [`CLAUDE.md`](https://github.com/atc-net-apps/atc-soft-video-surveillance/blob/main/CLAUDE.md)
