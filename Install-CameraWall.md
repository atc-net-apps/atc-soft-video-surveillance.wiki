# 🖥️ Install CameraWall

CameraWall is one Windows app that connects straight to your cameras: live view in a grid, recording, motion detection, timeline and snapshots. No server needed.

> 💡 Want to record on one machine and watch from others, or from a Mac or a phone? Then you want the [Video Surveillance system](Install-Video-Surveillance) instead.

## 🧭 Platforms

| Platform | Status | How |
|---|---|---|
| 🪟 Windows 11, Windows 10 (version 2004 or later), x64 | ✅ Available | [The installer](#-windows) |
| 🪟 Windows on ARM (Snapdragon) | ❓ Not tested | The x64 installer may run under emulation; video acceleration is untested |
| 🍎 macOS | ❌ Not planned as a native app | Use the [Video Surveillance web client](Install-Video-Surveillance#-the-web-client), with the server [in Docker Desktop](Install-Docker#-macos) or on another machine; running Windows in a virtual machine (Parallels, UTM) is untested |
| 🐧 Linux | ❌ Not planned as a native app | Use the [Video Surveillance system](Install-Video-Surveillance): its server [runs in Docker](Install-Docker) |
| 🗄️ NAS (UGREEN, Synology, …) | ❌ CameraWall is a desktop app | A NAS runs the [Video Surveillance server in Docker](Install-Docker#%EF%B8%8F-ugreen-nas) |

## 🪟 Windows

### 📋 1. What you need

- Windows 10 (version 2004 or later) or Windows 11, 64-bit (x64)
- The **[.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0)**: on the download page pick *.NET Desktop Runtime 11*, *Windows*, *x64*. Without it the app does not start.
- Administrator rights to install (the app is installed for every user of the PC)
- Cameras that stream **RTSP**, **HTTP** or **HTTPS** on your network, or a **USB** webcam

FFmpeg, which the app plays and records video with, is included in the installer.

### 📥 2. Download

From the [latest release](https://github.com/atc-net-apps/atc-soft-video-surveillance/releases/latest), download **`AtcSoft.Video.Surveillance.CameraWall.Installer.msi`**.

### 📦 3. Install

1. Run the MSI. If Windows SmartScreen warns about an unknown publisher, choose *More info* → *Run anyway*.
2. Accept the license and pick the folder (default `C:\Program Files\AtcSoft\Camera Wall`).
3. Finish. A *AtcSoft Camera Wall* shortcut is on the desktop and in the Start menu.

### 🚀 4. First start

1. Start **AtcSoft Camera Wall**.
2. On the **Cameras** tab, choose **Add Camera**. Type the camera's address, or find it on the dialog's **Find camera** tab (the network scanner, or a search for ONVIF cameras), fill in the user name and password, and press **Test Connection**.
3. Save. The camera appears in the grid. Add the rest the same way.
4. On the **Layouts** tab, keep the cameras in named layouts and pick one to start with.

From here, see the [settings reference](Settings-Reference) for recording, motion detection and everything else, [motion detection](Motion-Detection) to record only when something happens, and [USB cameras](USB-Cameras) for webcams.

### 📁 Where things are kept

| What | Where |
|---|---|
| The program | `C:\Program Files\AtcSoft\Camera Wall\` |
| Cameras, layouts and settings | `%ProgramData%\AtcSoft\CameraWall\cameras.json`, `settings.json` |
| Recordings and thumbnails | `%ProgramData%\AtcSoft\CameraWall\recordings\` (changeable in the settings) |
| Snapshots and timelapse pictures | `%ProgramData%\AtcSoft\CameraWall\snapshots\` (changeable) |
| Logs (when debug logging is on) | `%ProgramData%\AtcSoft\CameraWall\logs\` |
| When each camera was online, and when the app ran (for the [timeline](Timeline)) | `%ProgramData%\AtcSoft\CameraWall\availability\` |
| Window size and place, per user | `%LocalAppData%\AtcSoft\CameraWall\` |

If `cameras.json` or `settings.json` cannot be read when the app starts (locked by a backup or virus scanner for more than 10 seconds, or damaged), CameraWall copies it to `<file>.unreadable-<time>`, uses the backup `<file>.bak`, and writes it to the log. A file it can neither read nor copy is not saved over until the app starts again with it readable, so your cameras are never replaced by an empty list.

Camera passwords are stored encrypted for the machine. To keep everything in another folder, set the environment variable `ATCSOFT_DATA_PATH` to it before the app starts.

Mind the disk: recordings fill it. The [disk space guard](Disk-Space-Guard) deletes the oldest recordings first to keep space free, and the media clean-up removes recordings older than the retention you set (30 days by default).

### 🔴 Recording without a break

A camera that records keeps recording until you stop it or close the app:

- **While you look around:** the recordings browser, full screen, the settings and other dialogs do not stop or pause a recording.
- **Across layouts:** a recording camera that the shown layout leaves out records on without a tile, and its tile takes it back when it is shown again. A camera that records on motion is watched whether a layout shows it or not, also one that has never been in a layout since the app started: its motion is recorded all the same. Swapping or reordering tiles keeps each camera's recording with that camera.
- **When a camera drops out:** the stream is opened again by itself, and the recording goes on in a new file as soon as pictures arrive. This also works for a camera that no layout shows (it is tried again after 5 s, then less often, up to every 2 minutes). A camera that sends nothing for about 20 s counts as dropped, even if its connection stays open.
- **When Windows locks, or you connect by remote desktop:** recordings go on in the same file. A camera whose graphics device was lost (a driver update or reset) gets a new player by itself, and its recording goes on in a new file.
- **When writing fails or the disk is full:** the recording stops for a moment and starts again by itself (after 30 s, then less often, up to every 5 minutes).
- **When something goes wrong in the app:** the error is written to the log, a short message is shown, and the app goes on recording. Only after more than five errors within a minute does CameraWall restart itself.

For a long unattended run, turn on [diagnostics](Diagnostics): the log then shows every drop, reconnect and new file.

### ⬆️ Updating

CameraWall checks GitHub for new versions (*Help* → *Check for Updates*). Download the new MSI and run it: it replaces the old version and keeps your cameras, settings and recordings.

### 🗑️ Uninstalling

Remove *AtcSoft Camera Wall* in *Settings* → *Apps*. Your data in `%ProgramData%\AtcSoft\CameraWall` is **kept**; delete the folder yourself to remove recordings and settings too.

## 🩺 Troubleshooting

| What you see | What to do |
|---|---|
| Nothing happens, or "You must install .NET" | Install the [.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0) |
| An *FFmpeg Setup* dialog | The app did not find FFmpeg 9 next to it. Choose *Install FFmpeg*, or see [FFmpeg](Install-FFmpeg) |
| A camera stays *Connecting* or *Connection failed* | Open the camera's address in VLC to check it; check the user name, password, port and path; try TCP as the RTSP transport |
| The PC gets slow with many cameras | Lower the video quality per camera, turn on hardware acceleration, or analyse motion at a smaller resolution (see the [settings reference](Settings-Reference)) |
| Something else | Turn on debug logging (*Settings* → *Advanced*), reproduce it, and attach the log from `%ProgramData%\AtcSoft\CameraWall\logs` to an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues) |
