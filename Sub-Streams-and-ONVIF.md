# 📶 Sub-Streams and ONVIF

Most IP cameras send two streams at once: the **main stream** at full resolution, and a **sub-stream** at a low one. Give a camera its sub-stream, and the live grid and motion detection use it, while full screen and every recording keep the main stream. With several cameras that is the difference between a busy processor and a quiet one: the grid and motion detection decode a few hundred thousand pixels a picture instead of several million.

ONVIF fills both in for you: find the cameras on the network, and read a camera's streams instead of typing its paths.

## 📋 What Uses Which Stream

| | Sub-stream | Main stream |
|---|:--:|:--:|
| A tile in the live grid (CameraWall, the desktop client, the web client) | ✅ | |
| Motion detection, the activity index on the timeline, the motion boxes | ✅ | |
| Full screen (CameraWall, the desktop client); one camera filling the web client's page (a 1×1 layout) | | ✅ |
| Recordings: continuous, on motion (with the seconds before the motion), started by hand | | ✅ |
| A snapshot | | ✅ |
| CameraWall's timelapse | ✅ | |

A camera without a sub-stream uses its one stream for everything, as before.

## ✏️ Give a Camera Its Sub-Stream

In the camera dialog (CameraWall, the desktop client, the web client), under the camera's **Path**:

- **Sub-stream path**: the sub-stream's path on the same camera, with the same address, protocol, user and password.
- **Sub-stream port**: only when the sub-stream has a port of its own; 0 is the main stream's port.

The usual paths, for the main stream and the sub-stream (they differ between models and firmware: **Read from camera** below finds the right ones):

| Make | Main stream | Sub-stream |
|---|---|---|
| Hikvision, and cameras built on it | `/Streaming/Channels/101` | `/Streaming/Channels/102` |
| Dahua, Amcrest | `/cam/realmonitor?channel=1&subtype=0` | `/cam/realmonitor?channel=1&subtype=1` |
| Reolink | `/h264Preview_01_main` | `/h264Preview_01_sub` |
| TP-Link Tapo | `/stream1` | `/stream2` |

In CameraWall, **Test connection** tries the sub-stream too, and says so when only the main stream opens.

**A sub-stream of another shape** (a 640×480 sub-stream under a 1920×1080 main stream) is fine when the camera **squeezes** the whole picture into it, as cameras do: motion detection analyses it in the main stream's shape, so the motion zones and boxes land in the right place. A camera that **crops** its sub-stream (shows less of the scene) would put them in the wrong place; leave such a sub-stream out.

## 🧭 Find and Read Cameras with ONVIF

In CameraWall and the desktop client, the camera dialog has it on two tabs:

1. **Find camera** tab: **Find cameras** lists the ONVIF cameras that answer on the network, with their name, model and address. Pick one: its address, its ONVIF port and (for a new camera) its name are filled in, and the **Camera** tab comes back.
2. **Camera** tab: type the camera's **user** and **password**.
3. **Read from camera**, under the user and password, reads the camera's streams and fills in the protocol (RTSP), the port, the **path** and the **sub-stream path**: the largest stream is the main stream, the smallest at least 320 wide and at most half as wide is the sub-stream.

In the web client the camera form has both in one part, **Find and read ONVIF cameras**, under the network settings.

| What it says | What to do |
|---|---|
| *The camera does not answer ONVIF at this address and port* | ONVIF is often off by default: turn it on in the camera's own web page (sometimes it needs a user of its own). Or give its **ONVIF port** (80, 8000, 8080 or 2020 are tried when it is 0) |
| *The camera refused the user and password* | Check them; in the desktop client and the web client, type the password again: the clients never have the stored one |
| *The camera offers no RTSP stream* | The camera streams another way (MJPEG over HTTP): type its address and path by hand |
| *This network cannot be searched from here* | See Docker below; **Read from camera** works anyway |

The address you type stays as you typed it, even when the camera names another of its addresses in its answers (as cameras behind a router's port forwarding do). The password is sent to the camera as a digest, and is never logged or kept by the search.

CameraWall searches the network of its own PC. The desktop client and the web client ask the server, so they find the cameras on the **server's** networks. Operators and admins may search and read; viewers may not.

## 🐳 Searching from Docker

A camera search is a message sent to everyone on the network (multicast), which does not leave a container on its own network. In Docker, the server finds no cameras unless it uses the host's network: in `compose.yaml`, put `network_mode: host` in place of the service's `ports` and `networks` (on a Linux host or a NAS, not yet checked with Docker Desktop; not with the HTTPS profile). **Read from camera** works without it. See [Install with Docker](Install-Docker#-find-cameras-with-onvif).

## 🩺 When the Sub-Stream Does Not Open

- **The server** notices it and opens the camera on its main stream alone for ten minutes, then tries the sub-stream again (at once when you change its path). A recording that was running goes on in a new file after a gap of a few seconds. The camera list says *Sub-stream unavailable: the main stream is used*.
- **CameraWall** shows the tile as not connected; **Test connection** in the camera dialog says why. Fix the path, or empty it to use the main stream for everything. CameraWall opens the main stream only while the tile plays or a recording needs it, and a recording asked for before the main stream plays starts as soon as it does.

## 🧾 Good to Know

- A camera with a sub-stream holds two connections while it is watched or recorded, and three while someone also watches it full screen. Most cameras allow that; a few allow only two.
- A snapshot opens the main stream for a moment; when the camera refuses one more connection, the snapshot is of the sub-stream.
- *Analyse recording* (for older recordings) works on the recording, at full resolution, so it can see a little more than the live analysis of the sub-stream did.

See [Settings reference](Settings-Reference#-connection-settings-per-camera) for the two settings and [Server reference](Server-Reference#-sub-streams-and-onvif) for the API.