# 🌍 Install Video Surveillance (server and clients)

The Video Surveillance system has three parts:

| Part | What it does | Runs on |
|---|---|---|
| 🖧 **Server** | Connects to the cameras, records around the clock, detects motion, keeps users, sends events and webhooks | One always-on machine |
| 🖥️ **Desktop client** | Live view, recordings, timeline and administration | Windows PCs |
| 🌐 **Web client** | The same in a browser | Any device with a browser |

Install the server once, then as many clients as you like. Just one PC, watching and recording itself? [CameraWall](Install-CameraWall) is simpler.

## 🧭 Platforms

✅ available · 🛠️ possible today for technical users · 🔜 coming (see [platform support](Platform-Support))

| Where | Server | Desktop client | Web client |
|---|---|---|---|
| [🪟 Windows](#-windows) | 🛠️ [build and run it yourself](#-the-server-on-windows-today) · 🔜 installer with a Windows service | ✅ [installer](#%EF%B8%8F-the-desktop-client) | 🛠️ [host it yourself](#-the-web-client-today) |
| [🐳 Docker on Windows: Docker Desktop](#-docker-on-windows) | 🔜 | — | 🔜 served by the server |
| [🐳 Docker on Windows: Docker Engine in WSL2, no Docker Desktop](#-docker-on-windows) | 🔜 | — | 🔜 served by the server |
| [🐳 Docker on Linux](#-docker) | 🔜 | — | 🔜 served by the server |
| [🗄️ UGREEN NAS](#%EF%B8%8F-ugreen-nas) | 🔜 Docker | — | 🔜 |
| [🗄️ Synology NAS](#%EF%B8%8F-synology-nas) | 🔜 Container Manager | — | 🔜 |
| [🗄️ Other NAS and home servers](#%EF%B8%8F-other-nas-and-home-servers) | 🔜 Docker | — | 🔜 |
| [🍎 macOS](#-macos) | 🔜 Docker Desktop | ❌ no native app | 🛠️ any browser |
| 📱 Phones and tablets | — | — | 🛠️ any browser |

**Today** the system runs on **Windows**: the server is built from the source code and started by hand, and the desktop client has an installer. Each section below says what works now on that platform and what is coming.

---

## 🪟 Windows

### 📋 What you need

- **Server machine:** Windows 10 (version 2004 or later), Windows 11 or Windows Server 2019 or later, 64-bit. It should be always on, close to the cameras, and have room for recordings
- **Each client PC:** Windows 10 (version 2004 or later) or Windows 11, 64-bit, with the **[.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)**
- Cameras that stream **RTSP**, **HTTP** or **HTTPS**; USB cameras plugged into the server work too ([USB cameras](USB-Cameras))

### 🖧 The server on Windows today

There is no server installer yet (🔜). Until there is, a technical user builds the server once from the source code.

**1. Build it** on any Windows PC with the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and Git:

```powershell
git clone https://github.com/atc-net-apps/atc-soft-video-surveillance.git
cd atc-soft-video-surveillance
git checkout v1.2.5   # the latest release; leave this out for the newest code
dotnet publish src/AtcSoft.Video.Surveillance.Api -c Release -o C:\AtcSoft\VideoSurveillanceServer
```

Building on another PC than the server? Copy the `C:\AtcSoft\VideoSurveillanceServer` folder over, and install the **[ASP.NET Core Runtime 10 (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)** on the server.

**2. Start it** the first time, in PowerShell:

```powershell
cd C:\AtcSoft\VideoSurveillanceServer
.\AtcSoft.Video.Surveillance.Api.exe --install-ffmpeg --urls http://0.0.0.0:5000
```

- `--install-ffmpeg` downloads FFmpeg 9 (about 100 MB) into `%ProgramData%\AtcSoft\ffmpeg` if the machine doesn't have it yet. Leave it out next time. See [FFmpeg](Install-FFmpeg).
- `--urls http://0.0.0.0:5000` makes the server answer other machines on port 5000. Without it, it listens on this machine only (`http://localhost:5000`).
- To keep the data somewhere other than `%ProgramData%\AtcSoft\VideoSurveillance`, run `$env:Storage__DataPath = "D:\Surveillance"` before starting.

**3. Open the port** for the other PCs on your network, in an administrator PowerShell:

```powershell
New-NetFirewallRule -DisplayName "AtcSoft Video Surveillance" -Direction Inbound -Protocol TCP -LocalPort 5000 -Action Allow -Profile Private,Domain
```

**4. Create the first administrator.** A new server has no users, so it writes a one-time **setup code** to

```
%ProgramData%\AtcSoft\VideoSurveillance\setup-code.txt
```

Only administrators can read that file. Open a client (below) and give it the server's address. It asks for the setup code, a user name and a password; that user becomes the first administrator, and the file is deleted. Add more users and their [roles](Server-Reference#-roles) from the client afterwards.

**5. Start it with Windows.** Until the server can run as a Windows service (🔜), let Task Scheduler start it at boot. In an administrator PowerShell:

```powershell
$folder = "C:\AtcSoft\VideoSurveillanceServer"
$action = New-ScheduledTaskAction -Execute "$folder\AtcSoft.Video.Surveillance.Api.exe" -Argument "--urls http://0.0.0.0:5000" -WorkingDirectory $folder
$trigger = New-ScheduledTaskTrigger -AtStartup
$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest
$settings = New-ScheduledTaskSettingsSet -ExecutionTimeLimit 0 -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1)
Register-ScheduledTask -TaskName "AtcSoft Video Surveillance Server" -Action $action -Trigger $trigger -Principal $principal -Settings $settings
```

A server running as SYSTEM cannot reach network shares. Keep the recordings on a local disk, or run the task as a user that can.

**6. Secure it** before anyone reaches the server from outside your home network:
- use [HTTPS](Server-Reference#-https);
- connect through a VPN or a reverse proxy, not an open port.

Without HTTPS, passwords and tokens cross the network readable.

Behind a reverse proxy, today's server sees every request as coming from the proxy: the [rate limits](Server-Reference#%EF%B8%8F-limits-caching-and-retries), which count per client address, are then shared by all users, so a few wrong passwords from one person can hold up everyone's sign-in for a while. Reading the proxy's forwarded headers is coming, together with a guide for **IIS as a reverse proxy** in front of the Windows service (the company's certificate, port 443, a host name). The server itself is not meant to run inside IIS: IIS stops and recycles the apps it hosts, and recording must not stop.

#### 📁 Where the server keeps things

Everything is in the data folder, `%ProgramData%\AtcSoft\VideoSurveillance` (or `Storage__DataPath`):

| What | File or folder |
|---|---|
| Settings, cameras, webhooks | `settings.json`, `cameras.json`, `webhooks.json` |
| Users and keys (restricted to administrators) | `accounts.json`, `signing.key`, `keys\` |
| The one-time setup code (until the first admin exists) | `setup-code.txt` |
| Recordings and snapshots | `recordings\`, `snapshots\` (the recordings folder can be changed in the settings) |
| Audit log | `audit.log` |
| Logs | Always in the console; also as files in `logs\` when debug logging is on |

Back up the whole folder; you can leave out the recordings.

#### ⬆️ Updating the server

1. Stop it (end the scheduled task).
2. Pull and publish the new version into the same folder.
3. Start it again.

The data folder is not touched.

### 🖥️ The desktop client

1. Install the **[.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)**.
2. From the [latest release](https://github.com/atc-net-apps/atc-soft-video-surveillance/releases/latest), download **`AtcSoft.Video.Surveillance.Installer.msi`** and run it. The default folder is `C:\Program Files\AtcSoft\Video Surveillance`. If SmartScreen warns, choose *More info* → *Run anyway*.
3. Start **AtcSoft Video Surveillance**. It asks for the server: type its address, for example `http://my-server:5000`, and sign in (or create the first administrator with the setup code).

The client remembers the servers you connect to and opens the last one next time. Start it with `--choose-server` to pick again. Its own files are in `%LocalAppData%\AtcSoft\VideoSurveillance`, and its logs are in `%ProgramData%\AtcSoft\VideoSurveillance\logs`.

To update, run the new MSI. Uninstalling keeps the data.

The client looks after itself:

- A live tile whose stream fails starts again by itself after 5, 10, 20 and 40 seconds, then every minute, and at once when the server is back.
- Cameras the grid's page or filter leaves out stop streaming; they take a moment to show a picture when they come into view again.
- After the computer wakes up, or after a silent network drop, the client reconnects within about 45 seconds.
- When the server ends the session (a password reset, a revoked session), the client asks you to sign in again. A client started with `Auth__UserName` and `Auth__Password` signs in again by itself.
- At most three pop-up notifications are shown in ten seconds; every notification is still in the notification history.
- An unexpected error does not close the client: it is written to the log and shown in the status bar.

> ⚠️ Despite its name, the *Video Surveillance* installer does **not** include the server yet; it installs only the desktop client.

### 🌐 The web client today

There is no packaged web client yet (🔜: the server will serve it). Until then, a technical user can build it and put it on any web server:

1. Build it: `dotnet publish src/AtcSoft.Video.Surveillance.Blazor.App -c Release -o C:\AtcSoft\WebClient`
2. In `C:\AtcSoft\WebClient\wwwroot\appsettings.json`, set `ApiBaseAddress` to the server's address, for example `http://my-server:5000`.
3. Serve the `wwwroot` folder with a web server (IIS, nginx, Caddy, …), and have it answer every unknown path with `index.html`.
4. Tell the server which addresses the web client is opened from. Set an environment variable before starting the server, for example `$env:Cors__AllowedOrigins__0 = "http://my-server:8080"`. List every address the web client is opened from (`__0`, `__1`, …).

Live view in the browser loads a player script from the internet (jsDelivr), so the browser needs internet access.

Streams you started in the live view start again by themselves after a camera or the server drops out; a picture that stands still is restarted with the message *The stream stopped. It starts again by itself.* Pages load their data again after the server restarts. The browser remembers which cameras you had playing in each layout: after a reload of the page (or the next time you open it) they start again by themselves. A camera you stop is forgotten. The memory is per browser, and a private window keeps none.

---

## 🐳 Docker

🔜 **Coming.** The server will be published as a Docker image for 64-bit Intel/AMD (`amd64`) and ARM (`arm64`) machines, with the web client inside. That one image covers:
- Docker on Windows, with Docker Desktop or without it (see below);
- Docker Desktop on macOS, Intel and Apple silicon;
- Linux servers;
- every NAS that runs Docker.

What is coming, and in which order, is in [platform support](Platform-Support#-coming).

What it will look like (the repository's `compose.yaml`; the image is not published yet):

```yaml
services:
  video-surveillance:
    image: ghcr.io/atc-net-apps/atc-soft-video-surveillance-server:latest   # not published yet
    restart: unless-stopped
    ports:
      - "8585:8585"                     # the server and its web client at http://<host>:8585
    environment:
      TZ: Europe/Copenhagen             # day folders and the timeline follow the local day
    volumes:
      - video-surveillance-data:/data   # settings, users, keys and the recordings: keep it, back it up

volumes:
  video-surveillance-data:
```

- **The first admin:** the container's log shows the setup code while the server has no user (`docker compose logs video-surveillance`, or the log view of the NAS's Docker app).
- **Recordings on a disk of their own:** mount it, for example `- /volume1/surveillance:/recordings`, and set the recording folder to `/recordings` in the settings. The image runs as user 1654, which must be able to write there.
- **HTTPS:** the compose file has an optional Caddy in front (`--profile https` with `SITE_ADDRESS=` your host name), with a certificate of its own.

The port is 8585, not 5000: Synology uses 5000 for its own web interface, and macOS for AirPlay. If 8585 is taken on your machine, change only the first number, for example `"9585:8585"`.

What the Linux server will and will not do at first:

- ✅ Network cameras (RTSP, HTTP, HTTPS), recording, live view, users and roles, events, webhooks, *Analyse recording*
- ✅ Live motion detection, the activity index, thumbnails and preview pictures
- ❌ USB cameras on the server (Windows only for now)
- ❌ Hardware decoding (the image decodes on the processor)

### 🐳 Docker on Windows

🔜 **Coming**, with a step-by-step guide for each way. The image is a Linux image; on Windows it runs in WSL2 (Windows Subsystem for Linux).

| | With Docker Desktop | Without Docker Desktop (Docker Engine in WSL2) |
|---|---|---|
| Set-up | Install Docker Desktop, then `docker compose up` | `wsl --install` with Ubuntu, Docker Engine from Docker's repository, then `docker compose up` |
| Price | Free for personal use, education, open source and small businesses; paid for larger organisations | Free |
| Records with nobody signed in | No: Docker Desktop starts when you sign in | Yes, with a scheduled task that starts WSL at boot |
| Other PCs reach it | A firewall rule for port 8585 | Windows 11: WSL's mirrored networking and a firewall rule; Windows 10: a port forwarding rule |
| USB cameras, hardware decoding | No | No |

On Windows the [server installer with a Windows service](#-the-server-on-windows-today) (coming) remains the simplest way, and the only one with USB cameras and hardware decoding. Docker is for those who already run Docker, or want the same set-up as on their NAS.

---

## 🗄️ UGREEN NAS

🔜 **Coming with the Docker image.** UGREEN NAS models running UGOS Pro have a *Docker* app. You will:
1. Add the image in the Docker app, or paste the compose file into a *Project*.
2. Give it a shared folder for the data and one for the recordings.
3. Open the web client in a browser.

The models with an Intel processor (the DXP series) handle several cameras, because the server copies each camera's video rather than converting it.

## 🗄️ Synology NAS

🔜 **Coming with the Docker image.** On DSM 7.2 or later, *Container Manager* will run the image: *Project* → paste the compose file. Give it a shared folder for the data and one for the recordings. Container Manager is available on Synology models with an Intel/AMD processor and on some ARM models; check [Synology's list](https://www.synology.com/en-global/dsm/packages/ContainerManager) for yours.

Synology's own *Surveillance Station* is a separate product that needs camera licences. AtcSoft Video Surveillance needs none.

## 🗄️ Other NAS and home servers

🔜 Anything that runs Docker will run the image:
- **QNAP** (Container Station)
- **Unraid**
- **TrueNAS SCALE** (Apps)
- **Proxmox** (in a VM, or an LXC with Docker)
- a **Raspberry Pi 5** or another ARM board with a 64-bit OS
- an old PC with Linux

For a few cameras, any 64-bit machine with 4 GB of memory is enough; disk space for recordings matters more than processor speed.

---

## 🍎 macOS

- **Server:** 🔜 with the Docker image, in Docker Desktop or OrbStack, on Intel and Apple silicon Macs. There is no native macOS server.
- **Client:** the **web client** in Safari, Chrome or Firefox (🛠️ today if you host it yourself, 🔜 once the server serves it). There is no native macOS desktop client, and CameraWall is Windows only.

---

## 🩺 Troubleshooting

| What you see | What to do |
|---|---|
| The server exits right away and the log says FFmpeg 9 is missing | Start it once with `--install-ffmpeg`, or see [FFmpeg](Install-FFmpeg) |
| The client cannot reach the server | Check that the server was started with `--urls http://0.0.0.0:5000` and that port 5000 is open in the firewall. Try `http://<server>:5000/health` in a browser on the client PC |
| The client asks for a setup code you cannot find | Read `setup-code.txt` in the server's data folder as an administrator. It exists only while the server has no users |
| The web client says it cannot reach the server | Check `ApiBaseAddress` in its `appsettings.json`, and that its address is in `Cors__AllowedOrigins` on the server |
| Live view works in the desktop client but not in the browser | The browser needs internet access for the player script |
| Something else | Turn on debug logging in the settings, reproduce the problem, and attach the log from the data folder's `logs` to an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues) |
