# 🐳 Install the Server with Docker

The Video Surveillance server is published as one Docker image for 64-bit Intel/AMD (`amd64`) and ARM (`arm64`), with the web client and FFmpeg inside:

```
ghcr.io/atc-net-apps/atc-soft-video-surveillance-server
```

It runs on a NAS, a Linux server, a Mac with Docker Desktop and Windows with Docker. On a Windows PC, the [server installer](Install-Video-Surveillance#-the-server-on-windows) is simpler, and the only way to use USB cameras and hardware decoding.

| Tag | What you get |
|---|---|
| `latest` | The newest release |
| `1.7` | The newest `1.7.x`: fixes, nothing new |
| `1.7.0` | Exactly that release |

## 📋 What You Need

- Docker with Compose, on a 64-bit machine (`amd64` or `arm64`). `uname -m` says `x86_64` or `aarch64`.
- For a few cameras, 4 GB of memory is enough. Disk space for the recordings matters more than processor speed: the server copies each camera's video as it comes, it doesn't convert it.
- Cameras that stream **RTSP**, **HTTP** or **HTTPS** on your network.

What the server in Docker does and doesn't do:

- ✅ Network cameras, recording, live view, users and roles, events, webhooks, *Analyse recording*
- ✅ Live motion detection, the activity index, thumbnails and preview pictures
- ❌ USB cameras (Windows only, with the [server installer](Install-Video-Surveillance#-the-server-on-windows))
- ❌ Hardware decoding: the image decodes on the processor

## 🚀 Start It

Make a folder with this `compose.yaml` in it (or paste it into your NAS's Docker app, see below):

```yaml
services:
  video-surveillance:
    image: ghcr.io/atc-net-apps/atc-soft-video-surveillance-server:latest
    container_name: video-surveillance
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

Then:

```bash
docker compose up -d
docker compose logs video-surveillance   # shows the setup code for the first admin
```

The repository's [`compose.yaml`](https://github.com/atc-net-apps/atc-soft-video-surveillance/blob/main/compose.yaml) is the same, with an optional HTTPS proxy (see [HTTPS](#-https)). It also has a `build: .` line for building the image from a clone: leave that line out when you paste it into a NAS's Docker app.

The port is 8585, not 5000: Synology uses 5000 for its own web interface, and macOS for AirPlay. If 8585 is taken on your machine, change only the first number, for example `"9585:8585"`.

## 👑 Create the First Admin

1. Read the **setup code** in the container's log: `docker compose logs video-surveillance`, or the log view of the NAS's Docker app. The server writes it there at each start while it has no user.
2. Open `http://<host>:8585` in a browser.
3. Type the setup code, and choose the first admin's user name and password.

There is no default user or password. Add more users and their [roles](Server-Reference#-roles) afterwards. A forgotten password is reset on the server: see [a forgotten password](Server-Reference#-a-forgotten-password).

Then add the cameras in the web client, or in the [desktop client](Install-Video-Surveillance#%EF%B8%8F-the-desktop-client) on a Windows PC.

## 💾 Recordings on a Disk of Their Own

By default the recordings go into `/data`, inside the volume. To put them on a disk or shared folder of their own:

1. Mount it in `compose.yaml`:

   ```yaml
       volumes:
         - video-surveillance-data:/data
         - /volume1/surveillance:/recordings
   ```

2. In the web client, under *Settings*, set the recording folder to `/recordings`.

The image runs as user **1654** (`app`). That user must be able to write to a mounted folder. On a NAS, either give the folder to user 1654, or run the container as a NAS user that owns the folder: `user: "1026:100"` (its ids from `id <name>` on the NAS). With `user:` set, mount a folder that user owns for `/data` too: the named volume belongs to user 1654.

## 🔒 HTTPS

Without HTTPS, passwords and tokens cross the network readable. Keep the server on your home network, and reach it from outside through a VPN or a reverse proxy with HTTPS, never through an open port.

The repository's `compose.yaml` has [Caddy](https://caddyserver.com/) in front, with a certificate of its own:

```bash
SITE_ADDRESS=surveillance.example.com docker compose --profile https up -d
```

Caddy gets a Let's Encrypt certificate for a public name, and makes its own for a local one. For another proxy, or a path under an existing site (`https://nas.example/surveillance/`), see [behind a reverse proxy](Server-Reference#-behind-a-reverse-proxy).

## 🔎 Find Cameras with ONVIF

The camera dialog can find the ONVIF cameras on the network ([Sub-streams and ONVIF](Sub-Streams-and-ONVIF)). In Docker, the server can search only with the host's network: the search is a multicast message that does not leave a container on its own network. In `compose.yaml`, put `network_mode: host` in place of the service's `ports` and `networks` (the file has the line, commented out). It is meant for a Linux host or a NAS (not yet checked with Docker Desktop on Windows or macOS), and it does not go with the HTTPS profile.

Without it, **Read from camera** works all the same: type the camera's address, user and password, and its streams are filled in.

## ✅ Check That It Works

- `http://<host>:8585/health` answers `"status": "ok"`, and Docker shows the container as healthy.
- The web client shows your cameras, and a camera with recording on writes files into the recording folder.

## 🔄 Update

```bash
docker compose pull
docker compose up -d
```

Or "update" or "rebuild" the project in the NAS's Docker app. The data in `/data` and the recordings are kept. To choose when you move to a new minor version, use the `1.7` tag instead of `latest`.

## 💾 Back Up

Back up `/data`. It holds the settings, the cameras, the users and the **keys**: `keys/` decrypts the camera passwords and `signing.key` keeps everyone signed in, so a restored backup without them asks for every camera password again. The recordings can be left out of the backup.

A named volume lives inside Docker's own folder, which NAS backup tools often skip. To back it up like any other folder, mount a folder owned by the container's user instead: `- /volume1/docker/video-surveillance:/data`.

## 🗑️ Remove

```bash
docker compose down        # stops and removes the container; the volume and the recordings are kept
```

`docker compose down -v` also deletes the `/data` volume: the settings, the users and the keys. Only do that when you're sure.

---

## 🗄️ UGREEN NAS

UGREEN NAS models running UGOS Pro have a *Docker* app:

1. In *Docker* → *Project*, create a project and paste the `compose.yaml` above.
2. Change the recordings folder to a shared folder, as in [recordings on a disk of their own](#-recordings-on-a-disk-of-their-own), and give its user write access.
3. Start the project, read the setup code in the container's log, and open `http://<nas>:8585`.

The models with an Intel processor (the DXP series) handle several cameras, because the server copies each camera's video rather than converting it.

> 📝 These steps have not been checked on a UGREEN NAS yet. Tell us in an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues) if something differs.

## 🗄️ Synology NAS

On DSM 7.2 or later, *Container Manager* runs the image:

1. In *Container Manager* → *Project*, create a project and paste the `compose.yaml` above. Port 8585 doesn't clash with DSM's own 5000/5001.
2. Point the recordings at a shared folder, as in [recordings on a disk of their own](#-recordings-on-a-disk-of-their-own).
3. Start the project, read the setup code in the container's log, and open `http://<nas>:8585`.

Container Manager is available on Synology models with an Intel/AMD processor and on some ARM models; check [Synology's list](https://www.synology.com/en-global/dsm/packages/ContainerManager) for yours. Synology's own *Surveillance Station* is a separate product that needs camera licences. AtcSoft Video Surveillance needs none.

> 📝 These steps have not been checked on a Synology NAS yet. Tell us in an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues) if something differs.

## 🗄️ Other NAS and Home Servers

Anything that runs Docker runs the image, with the same `compose.yaml`:

- **QNAP** (Container Station)
- **Unraid**
- **TrueNAS SCALE** (Apps)
- **Proxmox** (in a VM, or an LXC with Docker)
- a **Raspberry Pi 5** or another ARM board with a 64-bit OS
- an old PC with Linux

None of these has been checked yet.

## 🍎 macOS

Docker Desktop (or OrbStack) runs the image on Intel and Apple silicon Macs; an Apple silicon Mac gets the `arm64` image by itself.

- Keep the recordings on the named volume: a folder shared from macOS is slow for constant writes.
- Turn on *Prevent automatic sleeping* (System Settings → Energy): a sleeping Mac records nothing.
- USB cameras and hardware decoding don't reach containers on macOS.

There is no native macOS server. Watch from the web client in Safari, Chrome or Firefox.

## 🪟 Docker on Windows

The image is a Linux image: on Windows it runs in WSL2 (Windows Subsystem for Linux). The [server installer](Install-Video-Surveillance#-the-server-on-windows) remains the simplest way on Windows. Docker is for those who already run Docker, or want the same set-up as on their NAS.

| | With Docker Desktop | Without Docker Desktop (Docker Engine in WSL2) |
|---|---|---|
| Set-up | Install Docker Desktop, then `docker compose up -d` | `wsl --install` with Ubuntu, Docker Engine from Docker's repository, systemd on in `/etc/wsl.conf`, then `docker compose up -d` |
| Price | Free for personal use, education, open source and small businesses; paid for larger organisations | Free |
| Records with nobody signed in | No: Docker Desktop starts when you sign in | Yes, with a scheduled task that starts WSL at boot |
| Other PCs reach it | A firewall rule for port 8585 | Windows 11: WSL's mirrored networking and a firewall rule; Windows 10: a port forwarding rule |
| USB cameras, hardware decoding | No | No |

Both ways step by step: **[Docker on Windows](Install-Docker-Windows)**.

## 🩺 Troubleshooting

| What you see | What to do |
|---|---|
| `docker compose up` says `denied` or `unauthorized` | Check the image name: `ghcr.io/atc-net-apps/atc-soft-video-surveillance-server` |
| The container restarts, and the log says it can't write to `/data` or `/recordings` | The folder isn't writable by the container's user (1654, or the one in `user:`). See [recordings on a disk of their own](#-recordings-on-a-disk-of-their-own) |
| No setup code in the log | The server already has a user. Sign in, or [reset a password](Server-Reference#-a-forgotten-password) |
| The browser can't reach `http://<host>:8585` | Check that the container is running and healthy, and that the host's firewall lets port 8585 in |
| Times in the recordings are off by hours | Set `TZ` to your time zone |
| Something else | Turn on debug logging in the settings, reproduce it, and attach `docker compose logs video-surveillance` to an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues) |
