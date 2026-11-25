# 📡 Camera Hubs

A **camera hub** is another box with cameras on it: most often a Raspberry Pi with one to four USB cameras running **motionEye** or **motionEyeOS**. CameraWall lists a hub's cameras and adds the one you pick as a camera of its own: live view, recording, motion detection, snapshots and the timeline work as for any other camera. The hub only delivers the picture.

> 🔜 Other kinds of hub (go2rtc, MediaMTX, ONVIF, Frigate, Home Assistant, ...) are planned. Today: motionEye and motionEyeOS, in CameraWall, and through the server in the desktop client and the web client.

## ➕ Adding a camera from a hub

1. **Add Camera**, leave the source on **Network**, and go to the **Find camera** tab: **Camera Hub - motionEye or motionEyeOS** is there.
2. Type the hub's **address** (`pi-garage`, `192.168.1.50`, or `pi-garage:9000` when motionEye is not on its usual port 8765; a full `http://` or `https://` address works too), and motionEye's **admin user** and password.
3. **Connect** lists the hub's cameras with a picture, their size and frame rate each.
4. **Use this camera** fills in the camera: its stream, its stream user, its name, and brings back the **Camera** tab. Check the name, then **Test Connection** and save.

A camera that cannot be used says why:

| It says | Do this in motionEye |
|---|---|
| *Switched off on the hub* | Switch the camera on |
| *Its video is streamed to the hub only* | Turn on **Video Streaming** for the camera (it is off, or limited to the Pi itself) |
| *A camera of another motionEye* | Add it from that motionEye |

## 🌍 In the Video Surveillance system

In the desktop client and the web client, the **Cameras** list has **Add from a camera hub**: the same address, user and password, **Connect**, and **Add camera** on the camera you want. The server talks to the hub: it must reach the Pi (and the Pi's streaming ports), and it reads the camera's stream user and password from the hub itself, so they never pass through the client. See [Server reference](Server-Reference#-camera-hubs) for the API.

## 🎞️ What is played and recorded

motionEye serves each camera as **MJPEG** on its own **streaming port** (8081, 8082, ... on older versions, 9081, 9082, ... on newer ones), with the camera's own streaming user when its **Streaming Authentication** is on. MJPEG has no sound and is several times the size of H.264, so a camera from a hub **records as H.264** (the camera's *Transcode video* setting on the Capture tab, which you can change).

The camera remembers its hub and its id on the hub (`connection.hub` in `cameras.json`).

## 🔐 motionEye versions

| Version | Sign-in |
|---|---|
| motionEye **0.44 and later** | The admin user and password; a session for each call |
| motionEye **before 0.44**, and every **motionEyeOS** (its last release, from 2020, has an older motionEye) | No sign-in for other programs: each request is signed with the password, the way motionEye's own pages do. It works, and the camera form warns that this way is **less secure** (it had security holes, closed in motionEye 0.44.0). Update to motionEye 0.44 or later where you can |

The hub's admin password is used only to list the cameras and is not saved. With motionEye 0.44 and later it goes to the hub as you typed it, so over plain `http://` anyone on the network path can read it: use the hub on your own network, or behind HTTPS. The camera keeps only its stream's user and password, encrypted like any camera password.

## 💡 Tips

- Give each Pi a fixed address (or a name on your network), so the cameras are found after a restart.
- Four USB cameras on one Pi need USB 3 ports and cameras that deliver MJPEG or H.264 themselves; raw video from four cameras is more than a Pi's USB carries.
- Lower motionEye's streaming frame rate and quality if the network or the PC running CameraWall is busy: CameraWall decodes every picture of a camera it records or watches for motion.
