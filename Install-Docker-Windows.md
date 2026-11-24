# 🪟 Docker on Windows

The server's image is a Linux image. On Windows it runs in WSL2 (Windows Subsystem for Linux), either through **Docker Desktop** or with **Docker Engine installed in WSL2** yourself.

On a Windows PC, the [server installer](Install-Video-Surveillance#-the-server-on-windows) is simpler, and the only way to use **USB cameras** and **hardware decoding**. Docker on Windows is for those who already run Docker, or want the same set-up as on their NAS.

| | With Docker Desktop | Without Docker Desktop (Docker Engine in WSL2) |
|---|---|---|
| Set-up | Install Docker Desktop, then `docker compose up -d` | `wsl --install` with Ubuntu, Docker Engine from Docker's repository, then `docker compose up -d` |
| Price | Free for personal use, education, open source and small businesses; paid for larger organisations | Free |
| Records with nobody signed in | No: Docker Desktop starts when you sign in, and stops when you sign out | Possible, with a scheduled task (see below) |
| Other PCs reach it | A firewall rule for port 8585 | Windows 11 22H2 or later: mirrored networking and a firewall rule. Windows 10: a port forwarding rule |
| USB cameras, hardware decoding | No | No |

> 📝 These steps have not been followed from start to end on a clean PC yet. Tell us in an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues) if something differs.

---

## 🐳 With Docker Desktop

**1. Install Docker Desktop** from [docker.com](https://www.docker.com/products/docker-desktop/). It turns on WSL2 if needed. In Docker Desktop's *Settings* → *General*, tick **Start Docker Desktop when you sign in to your computer**.

**2. Start the server.** Make a folder, for example `C:\VideoSurveillance`, with the `compose.yaml` from [Install with Docker](Install-Docker#-start-it) in it. In a PowerShell in that folder:

```powershell
docker compose up -d
docker compose logs video-surveillance   # shows the setup code for the first admin
```

**3. Create the first admin.** Open `http://localhost:8585`, type the setup code from the log, and choose the first admin's user name and password.

**4. Let other PCs in.** If Windows asks whether Docker Desktop may communicate on networks, allow it on **private** networks. Otherwise add a rule in a PowerShell started with *Run as administrator*:

```powershell
New-NetFirewallRule -DisplayName "AtcSoft Video Surveillance (Docker)" -Direction Inbound `
  -Protocol TCP -LocalPort 8585 -Profile Private,Domain -Action Allow
```

Then open `http://<pc>:8585` from another device. Windows must call the network *Private*.

**Recordings.** Keep them on the named volume from `compose.yaml`: it lives inside WSL's disk and is fast. A Windows folder (`- D:\Recordings:/recordings`) works too, but every write crosses from Linux into Windows, which is slower with many cameras.

**What to know:** Docker Desktop runs only while someone is signed in to Windows. When you sign out, the server stops and records nothing until the next sign-in. For a PC that should record around the clock, use the [server installer](Install-Video-Surveillance#-the-server-on-windows), or Docker Engine in WSL2 below.

---

## 🐧 Without Docker Desktop: Docker Engine in WSL2

For a PC or a Windows Server that should run the image around the clock, without Docker Desktop's licence.

**1. Install WSL2 and Ubuntu.** In a PowerShell started with *Run as administrator*:

```powershell
wsl --install -d Ubuntu
```

Restart if asked, then open *Ubuntu* from the Start menu and choose a Linux user name and password.

**2. Turn on systemd** (current Ubuntu has it on already). In Ubuntu, `/etc/wsl.conf` must contain:

```ini
[boot]
systemd=true
```

Edit it with `sudo nano /etc/wsl.conf`, then restart WSL from PowerShell with `wsl --shutdown`.

**3. Install Docker Engine** in Ubuntu, from Docker's own repository: follow [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/). Then let your Linux user run it without `sudo`:

```bash
sudo usermod -aG docker $USER
```

Close Ubuntu and open it again.

**4. Start the server.** In Ubuntu, make a folder with the `compose.yaml` from [Install with Docker](Install-Docker#-start-it) in it, and:

```bash
mkdir -p ~/video-surveillance && cd ~/video-surveillance
nano compose.yaml                         # paste the file
docker compose up -d
docker compose logs video-surveillance   # the setup code for the first admin
```

Open `http://localhost:8585` in a browser on the PC, and create the first admin with the setup code.

**5. Let other PCs in.** It depends on the Windows version.

**Windows 11 (22H2 or later): mirrored networking.** WSL then uses the PC's own address. Create `%UserProfile%\.wslconfig` with:

```ini
[wsl2]
networkingMode=mirrored
```

Then, in a PowerShell started with *Run as administrator*, allow the port through WSL's firewall, and restart WSL:

```powershell
New-NetFirewallHyperVRule -Name "AtcSoftVideoSurveillance" -DisplayName "AtcSoft Video Surveillance" `
  -Direction Inbound -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -Protocol TCP -LocalPorts 8585
wsl --shutdown
```

**Windows 10: a port forwarding rule.** WSL has an address of its own there, and it can change when WSL restarts. In a PowerShell started with *Run as administrator*:

```powershell
$wsl = (wsl hostname -I).Trim().Split(' ')[0]
netsh interface portproxy add v4tov4 listenport=8585 listenaddress=0.0.0.0 connectport=8585 connectaddress=$wsl
New-NetFirewallRule -DisplayName "AtcSoft Video Surveillance (WSL)" -Direction Inbound `
  -Protocol TCP -LocalPort 8585 -Profile Private,Domain -Action Allow
```

Run the first two lines again after WSL has restarted (`netsh interface portproxy show v4tov4` shows the rule).

**6. Keep it running with nobody signed in.** WSL stops a distribution nobody uses, and stops WSL when the user who started it signs out. A scheduled task can start Ubuntu at boot and keep it running. In *Task Scheduler*, create a task:

- *General:* run as the Windows user who installed Ubuntu, **Run whether user is logged on or not**.
- *Triggers:* **At startup**.
- *Actions:* start `wsl.exe` with the arguments `-d Ubuntu --exec sleep infinity`.
- *Settings:* untick **Stop the task if it runs longer than**.

Docker Engine starts with Ubuntu (systemd), and the container starts with Docker (`restart: unless-stopped`).

> 📝 Whether WSL keeps running from such a task after the user signs out has not been checked yet. Until it is, check after a restart, with nobody signed in, that `http://<pc>:8585/health` answers from another device.

**Recordings.** Keep them on the named volume, or in a folder inside Ubuntu: both are on WSL's own disk, and fast. A Windows folder (`/mnt/d/recordings`) works, but is slower. WSL's disk grows with the recordings and does not shrink by itself; keep an eye on the drive it lives on.

**Update, back up, remove:** as on any Docker host, see [Install with Docker](Install-Docker#-update).

---

## 🩺 Troubleshooting

| What you see | What to do |
|---|---|
| `http://localhost:8585` works, but not from another PC | Check that Windows calls the network *Private*, and the firewall rule above. With Docker Engine in WSL2: the mirrored networking or the port forwarding rule |
| Docker Engine in WSL2: other PCs reach it until WSL restarts (Windows 10) | WSL got a new address: run the port forwarding lines again |
| Nothing was recorded overnight | With Docker Desktop: someone signed out. With Docker Engine in WSL2: check the scheduled task's history |
| `docker` asks for `sudo` in Ubuntu | Run `sudo usermod -aG docker $USER`, then close and open Ubuntu again |
| Anything else | See [Install with Docker](Install-Docker#-troubleshooting) |

Rancher Desktop and Podman Desktop run the same image through WSL2 too; they have not been tried.
