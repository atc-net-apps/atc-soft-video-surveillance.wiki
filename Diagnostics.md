# 🩺 Diagnostics

For a long test run of **CameraWall**: the app records what happened, on what machine, so a problem found days later can be traced, and runs on different PCs can be compared.

## ▶️ Turn it on

*Settings* → *Advanced* → *Logging* → **Diagnostics for a long test run**, then restart CameraWall. The log folder is set right below it (`%ProgramData%\AtcSoft\CameraWall\logs` by default).

Turn it off again after the run: it writes more to the disk than ordinary logging.

## 📁 What it writes

| File | What |
|---|---|
| `camera-wall-{date}.log` | Everything at trace level, with the time zone and the thread on each line. A new file each day, and when one reaches 100 MB; **31 days** are kept |
| `diagnostics\system-report-{date-time}.txt` | Written at each start, see below |
| `diagnostics\health-{date}.csv` | A sample of the app every minute |
| `diagnostics\recordings-{date}.csv` | A sample of each running recording every minute |

### 📋 The system report

At each start, so every log can be read against the machine and the version that wrote it:

- **Application:** name, **version with the git commit**, folder, .NET version, process, garbage collector, culture and time zone
- **Operating system:** Windows edition, version and build, when it last started, the machine's name
- **Processor and memory:** processor and speed, logical processors, total and free memory, the computer's make and model
- **Graphics:** each graphics adapter, its driver version, memory and the screen it shows
- **Disks:** the disk of the recordings, snapshots and logs folders, its file system, free and total space
- **Power:** the power plan and when the PC sleeps or hibernates on mains power. **A PC that sleeps stops recording**: for a test run it should say *never*
- **FFmpeg:** the version needed and the one found
- **Cameras:** each camera's address, transport, rotation and how it records (never a password)
- **Settings:** every setting, as stored

### 💓 The health sample (every minute)

`health-{date}.csv` columns: CPU % of the app, working set, private memory and managed memory (MB), garbage collections per generation and their total pause, handles, **GDI and USER objects** (a WPF app ends at 10,000 of either), threads, free memory on the PC, the **slowest answer of the window** in the minute (ms), running recordings, and free space on the recording disk.

`recordings-{date}.csv` columns, per running recording: the camera, its state (`New`, `Growing`, `Waiting`, `Stalled`, `StillStalled`, `Resumed`), the file, its size, how much it grew in the minute, the frame rate, the frames decoded and how long ago the last packet came.

### 🚨 Warnings it raises at once

| Log line | Meaning |
|---|---|
| `Recording '…' has not grown for … minutes` | The file has not grown for 3 minutes while the camera counts as recording: nothing reaches the disk |
| `Recording '…' grows again` | It recovered |
| `No video from '…' for … s while it records` | The camera sends nothing, more than 30 s |
| `The window did not answer for … s` | The window was frozen for more than 2 s, now answers again |
| `The window has not answered for … s` | Still frozen, after 10 s, a minute and five minutes |
| `A task failed and nobody looked at it` | An error in background work that would otherwise leave no trace |
| `The recording worker has not passed for … min` | The worker that makes the segments, guards the disk and starts recordings again (every 30 s) is stuck: recordings are no longer looked after |

These come from the recording itself, with or without diagnostics, and show it keeping going on its own:

| Log line | Meaning |
|---|---|
| `The recording file of camera '…' ended while its camera sends pictures … a new file starts now` | The stream dropped and came back: the recording goes on in a new file at once |
| `Recording of camera '…' stopped because …; it starts again in … s` | A write failed or the disk is full: the recording is tried again, first after 30 s, then doubling up to every 5 minutes |
| `Recording of camera '…' started again after it stopped because …` | It recovered |
| `The recording worker's … step failed; the other steps go on` | One step of the 30 s pass (the disk space guard, starting recordings again, segments) threw; the others still ran |

## 🧪 Before a long test run

1. Install the version to test, and note it (the report has it too).
2. Set the PC to **never sleep or hibernate** on mains power, and keep Windows Update from restarting it during the run (*Pause updates*).
3. Check the recording disk has room: recordings of three cameras take roughly 10 to 50 GB a day each, depending on resolution and bitrate. Set the retention and the disk space guard to match.
4. Turn on **Diagnostics**, restart CameraWall, and check `diagnostics\system-report-…txt` was written.
5. Use the app as usual: open recordings, full screen, other layouts, the timeline.

## 📤 After the run

Zip the whole log folder (the `.log` files and `diagnostics\`) and attach it to an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues), with a few lines about anything you noticed and when. What is looked at:

- **Recordings:** every *Stalled* or *No video* warning; gaps between one recording's end and the next one's start (per camera, in `recordings-*.csv`); each segment's length against the segmentation setting
- **Stability:** errors and unhandled exceptions; restarts (a new system report); reconnects per camera
- **Leaks:** working set, private memory, handles, GDI/USER objects and threads over the days. Steady is good; a line that keeps climbing is a leak
- **Freezes:** the slowest window answer per minute, and every *did not answer* warning, against what happened in the log just before
- **Performance:** CPU and memory against the cameras, their resolution and frame rate, and the hardware in the report. That gives a recommendation of what a PC needs for a number of cameras
