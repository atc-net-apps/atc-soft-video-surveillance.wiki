# 🌍 Install Video Surveillance (server and clients)

The Video Surveillance system has three parts:

| Part | What it does | Runs on |
|---|---|---|
| 🖧 **Server** | Connects to the cameras, records around the clock, detects motion, keeps users, sends events and webhooks | One always-on machine: a Windows PC, a NAS, a Linux server or a Mac |
| 🌐 **Web client** | Live view, recordings, timeline and administration in a browser. The server serves it itself | Any device with a browser, phone included |
| 🖥️ **Desktop client** | The same as a Windows app | Windows PCs |

Install the server once, then watch from as many browsers and PCs as you like. Just one PC, watching and recording itself? [CameraWall](Install-CameraWall) is simpler.

## 🧭 Pick Where the Server Runs

✅ available · 🛠️ possible today for technical users · 🔜 coming (see [platform support](Platform-Support))

| Where | Server | How |
|---|---|---|
| 🪟 Windows PC or Windows Server | ✅ installer, as a Windows service | [The server on Windows](#-the-server-on-windows) |
| 🗄️ UGREEN, Synology or another NAS | ✅ Docker image | [Docker on a NAS](Install-Docker#%EF%B8%8F-ugreen-nas) |
| 🐧 Linux server, Raspberry Pi 5 | ✅ Docker image | [Install with Docker](Install-Docker) |
| 🍎 Mac | ✅ Docker image in Docker Desktop | [Docker on macOS](Install-Docker#-macos) |
| 🐳 Windows with Docker | ✅ Docker image | [Docker on Windows](Install-Docker-Windows) |

Then watch from the **web client** at `http://<server>:8585` in any browser, and, on Windows PCs, the **[desktop client](#%EF%B8%8F-the-desktop-client)**.

Only the server on Windows has **USB cameras** and **hardware decoding**. Everywhere else the server reads network cameras and decodes on the processor.

---

## 🪟 Windows

### 📋 What you need

- **The server:** Windows 10 (version 2004 or later), Windows 11 or Windows Server 2019 or later, 64-bit. It should be always on, close to the cameras, and have room for recordings. It needs nothing else: .NET and FFmpeg are inside the installer.
- **Each desktop client PC:** Windows 10 (version 2004 or later) or Windows 11, 64-bit, with the **[.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0)**.
- Cameras that stream **RTSP**, **HTTP** or **HTTPS**. USB cameras plugged into the server work too ([USB cameras](USB-Cameras)).

### 🖧 The server on Windows

**1. Install it.** From the [latest release](https://github.com/atc-net-apps/atc-soft-video-surveillance/releases/latest), download **`AtcSoft.Video.Surveillance.Server.Installer.msi`** and run it. If SmartScreen warns, choose *More info* → *Run anyway*.

The installer:
- installs the server in `C:\Program Files\AtcSoft\Video Surveillance Server` as the Windows service **AtcSoft Video Surveillance Server**, which starts with Windows and again after a crash;
- runs it under its own account, `NT SERVICE\AtcSoftVideoSurveillance`, with no password and only the rights it is given;
- listens on port **8585** and opens that port in the firewall for private and domain networks;
- adds a Start menu link to the web client.

For another port, install from a PowerShell: `msiexec /i AtcSoft.Video.Surveillance.Server.Installer.msi PORT=9000`.

**2. Create the first administrator.** The installer's last page opens `http://localhost:8585` in a browser on the server. Choose a user name and a password: that user becomes the first administrator. There is no default user or password.

Creating the first administrator from another PC? Then the web client also asks for a one-time **setup code**. Read it on the server, in a PowerShell started with *Run as administrator*:

```powershell
Get-Content $env:ProgramData\AtcSoft\VideoSurveillance\setup-code.txt
```

**3. Add the cameras** in the web client, and more users with their [roles](Server-Reference#-roles).

**4. Open it from other devices** at `http://<server>:8585`. If they can't reach it, check that Windows calls the network *Private*: the installer opens the port for private and domain networks only.

**5. Secure it** before anyone reaches the server from outside your home network:
- connect through a VPN, or a reverse proxy with HTTPS, never an open port;
- see [HTTPS](Server-Reference#-https) and [behind a reverse proxy](Server-Reference#-behind-a-reverse-proxy).

Without HTTPS, passwords and tokens cross the network readable.

#### 🌐 IIS in front of the server

On a Windows server that already runs IIS (the company's certificate, port 443, a host name), IIS can sit in front of the service as a reverse proxy. Each release has **`AtcSoft.Video.Surveillance.IIS.web.config`** for it, which needs IIS's *URL Rewrite* and *Application Request Routing*. See [behind a reverse proxy](Server-Reference#-behind-a-reverse-proxy). The server itself never runs inside IIS: IIS stops and recycles the apps it hosts, and recording must not stop. Step by step: **[IIS in front of the server](Install-IIS)**.

#### 📁 Where the server keeps things

Everything is in the data folder, `%ProgramData%\AtcSoft\VideoSurveillance`:

| What | File or folder |
|---|---|
| Settings, cameras, webhooks | `settings.json`, `cameras.json`, `webhooks.json` |
| Users and keys (restricted to administrators and the service) | `accounts.json`, `signing.key`, `keys\` |
| The one-time setup code (until the first admin exists) | `setup-code.txt` |
| Recordings and snapshots | `recordings\`, `snapshots\` (the recordings folder can be changed in the settings) |
| Audit log | `audit.log` |
| Logs | `logs\`, kept for seven days |

Back up the whole folder; you can leave out the recordings. Keep `keys\` and `signing.key`: without them, every camera password has to be typed again.

**Recordings on a network share:** the service's account reaches a share as the computer (`DOMAIN\PC$`). Give the computer write access to the share, or run the service as a named user (*Services* → *Log On*) and give that user the data folder.

#### ⬆️ Updating and uninstalling

- **Update:** download the new MSI and run it. It replaces the old version and keeps the data folder. The port is not remembered: if you installed with `PORT=`, give it again.
- **Uninstall:** remove *AtcSoft Video Surveillance Server* in *Settings* → *Apps*. The service and the firewall rules are removed; the data folder is **kept**.
- **A server you built and ran by hand before:** install the MSI over it. It keeps the data folder and gives the service's account the files, the secrets included.

### 🖥️ The desktop client

1. Install the **[.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0)**.
2. From the [latest release](https://github.com/atc-net-apps/atc-soft-video-surveillance/releases/latest), download **`AtcSoft.Video.Surveillance.Client.Installer.msi`** and run it. The default folder is `C:\Program Files\AtcSoft\Video Surveillance`. If SmartScreen warns, choose *More info* → *Run anyway*.
3. Start **AtcSoft Video Surveillance**. It asks for the server: type its address, for example `http://my-server:8585`, and sign in (or create the first administrator with the setup code).

The client remembers the servers you connect to and opens the last one next time. Start it with `--choose-server` to pick again. Its own files are in `%LocalAppData%\AtcSoft\VideoSurveillance`, and its logs are in `%ProgramData%\AtcSoft\VideoSurveillance\logs`.

To update, run the new MSI. Uninstalling keeps the data.

The client looks after itself:

- A live tile whose stream fails starts again by itself after 5, 10, 20 and 40 seconds, then every minute, and at once when the server is back.
- Cameras the grid's page or filter leaves out stop streaming; they take a moment to show a picture when they come into view again.
- After the computer wakes up, or after a silent network drop, the client reconnects within about 45 seconds.
- When the server ends the session (a password reset, a revoked session), the client asks you to sign in again. A client started with `Auth__UserName` and `Auth__Password` signs in again by itself.
- At most three pop-up notifications are shown in ten seconds; every notification is still in the notification history.
- An unexpected error does not close the client: it is written to the log and shown in the status bar.

---

## 🌐 The Web Client

The server serves the web client itself: open `http://<server>:8585` in Edge, Chrome, Firefox or Safari, on a PC, a Mac, a tablet or a phone. There is nothing to install, and a new server brings its new web client. Live view needs no internet access: the player is part of the web client.

Streams you started in the live view start again by themselves after a camera or the server drops out; a picture that stands still is restarted with the message *The stream stopped. It starts again by itself.* Pages load their data again after the server restarts. The browser remembers which cameras you had playing in each layout: after a reload of the page (or the next time you open it) they start again by themselves. A camera you stop is forgotten. The memory is per browser, and a private window keeps none.

**Hosting the web client somewhere else** (another web server, another host name): each release has **`AtcSoft.Video.Surveillance.WebClient-<version>.zip`** with the web client's files and a `README.txt`. Set `ApiBaseAddress` in its `appsettings.json` to the server's address, and allow the web client's address on the server with `Cors__AllowedOrigins__0`. See [web client and API reference](Server-Reference#-web-client-and-api-reference).

---

## 🐳 Docker, Linux, NAS and macOS

The server is published as one Docker image for `amd64` and `arm64`, with the web client inside. [Install with Docker](Install-Docker) takes you through it: the compose file, the first admin, the recordings folder, HTTPS, updating and backing up, and the steps for UGREEN and Synology NAS, other NAS and home servers, macOS, and Docker on Windows.

---

## 🩺 Troubleshooting

| What you see | What to do |
|---|---|
| The browser or the client can't reach the server | Try `http://<server>:8585/health` on the client PC: it answers `"status": "ok"`. If it doesn't, check that the service *AtcSoft Video Surveillance Server* is running, and that Windows calls the network *Private* (the firewall rule is for private and domain networks) |
| The client asks for a setup code you can't find | Read `setup-code.txt` in the server's data folder as an administrator. It exists only while the server has no users. On the server itself, `http://localhost:8585` needs no code |
| The only administrator forgot the password | See [a forgotten password](Server-Reference#-a-forgotten-password) |
| The desktop client doesn't start, or says "You must install .NET" | Install the [.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0) |
| A web client hosted elsewhere can't reach the server | Check `ApiBaseAddress` in its `appsettings.json`, and that its address is in `Cors__AllowedOrigins` on the server |
| Something else | Turn on debug logging in the settings, reproduce the problem, and attach the log from the data folder's `logs` to an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues) |
