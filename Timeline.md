# 🕒 Timeline

The timeline shows every camera at once over the last 1 to 24 hours, or a day you choose. Each camera gets a lane: bars show how much changed, orange marks show where something moved, and a click plays from that moment. Drag the ends of the slider under the lanes to zoom in. *Previous event*, *Next event* and *Play all from here* move through what was recorded.

In CameraWall it opens from the ribbon (View → Timeline); in the WPF client and the web client it is the Timeline view.

## 🟥 Why nothing was recorded

Where a lane has no recording, the gap is coloured by the reason, and resting the mouse on it tells the reason with its times, for example *Camera offline: 16:57 – 21:11 (4 h 14 min)*. A legend under the lanes names the colours.

| Colour | CameraWall | Server (WPF and web client) |
|---|---|---|
| 🟥 Red | Camera offline: it dropped out or could not be reached | Camera offline |
| 🟪 Purple | CameraWall not running | Server not running |
| 🟧 Amber | — | Disk full |
| ⬛ Grey | Not recording: connected, but nothing to record (no motion), or taken off the layout shown | Not recording |
| Faint grey | Nothing recorded, and no history says why | The same |

In CameraWall, the camera's name shows how often it dropped out in the time shown and for how long, in red: *Offline 1× · 4 h 14 min*. A camera that keeps failing to reconnect counts once, however many times it tried. A camera taken off the layout, disconnected by hand, or let go as CameraWall closes is not counted as offline.

### Where the reasons come from

- **CameraWall** keeps a history of each camera going online and offline, and of its own starts and stops, in `%ProgramData%\AtcSoft\CameraWall\availability\` (one `{cameraId}.jsonl` per camera and `app.jsonl`). Once a minute it writes the time to `app.alive`, so a CameraWall that stopped without closing (a crash, a power cut) is noted at its next start as stopped then. The history is kept a little longer than the recordings, and at least a month.
- **For the days before that history began**, CameraWall reads its own log (`logs\camera-wall-*.log`, written when debug logging or diagnostics are on): the camera state changes and the app's starts and closes. The log names a camera by its name, so a camera renamed since is not found in it.
- **The server** keeps its own history; see [Server reference](Server-Reference).

## 📂 Another CameraWall's recordings

CameraWall's recordings browser (View → Browse Recordings) and its timeline can show another CameraWall's recordings without changing your own recording folder. Share the other PC's data folder (for example `\\pc\CameraWall`, which is `%ProgramData%\AtcSoft\CameraWall` there), then press *Open another folder...* and choose it. In the Windows folder dialog you can type or paste the path into *Folder:* and press *Select Folder*. You can also choose its `recordings` folder, or any folder of camera folders. (*Show in Explorer* in the recordings browser only opens the folder shown in Windows Explorer.)

- **Recordings from** switches between *This computer* and the folders opened before. The last five are remembered per user, the same list in both windows.
- The cameras and their names come from the other PC's `cameras.json`. Its passwords are not read. A camera folder no camera owns (a camera renamed or deleted) gets a lane of its own.
- Offline gaps come from its `availability` folder and its `logs`.
- The folder is only read: recordings can be played, but not deleted or analysed, no previews are made and no verdicts are saved there. Neither window updates live from it; press *Refresh* to read it again.
- Reading a share takes a while (a few thousand recordings: about 15 seconds); the window says *Opening ...* until it is read.
- A recording the other PC is still writing is greyed out, as on your own.
- The times in the files' names are read in your own time zone, so the two PCs should be in the same one.
- A folder that cannot be reached is named under the list, and the window keeps showing what it showed.
