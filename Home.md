# 📹 AtcSoft Video Surveillance

Live view, recording, motion detection and an activity timeline for your RTSP, HTTP and USB cameras, on your own hardware. No cloud, no subscription.

| You are... | Start here |
|---|---|
| 🆕 new, and want to watch and record a few cameras on one PC | [Install CameraWall](Install-CameraWall) |
| 🏠 setting up recording for a home or business, watched from several devices | [Install Video Surveillance](Install-Video-Surveillance) |
| 🍎 on a Mac, Linux or a NAS | [Install with Docker](Install-Docker), [Platform support](Platform-Support) |
| 🎯 tuning detection or recordings | [Settings reference](Settings-Reference), [Motion detection](Motion-Detection) |
| 🔌 integrating with the server (REST, events, webhooks) | [Server reference](Server-Reference) |
| 🧑‍💻 a developer | [Building from source](Building-from-Source), [Architecture](Architecture), [Developer tools](Developer-Tools) |

## 🧭 Which one do I need?

| | 🖥️ **CameraWall** | 🌍 **Video Surveillance** (server + clients) |
|---|---|---|
| **What it is** | One Windows app that connects to the cameras itself | A server that records around the clock, and apps that connect to it |
| **Good for** | One PC watching and recording a handful of cameras | A home or small business: record on one machine, watch from many |
| **Watch from** | That PC | The Windows desktop client, or a browser on any device ([web client](Install-Video-Surveillance#-the-web-client)) |
| **Runs on** | Windows | Windows (a service), or Docker on a NAS, Linux or a Mac ([platform support](Platform-Support)) |
| **Users and roles** | The PC's own login | Users with roles, API keys, an audit log |
| **Integrations** | — | REST API, live events, webhooks |
| **Install** | [Install CameraWall](Install-CameraWall) | [Install Video Surveillance](Install-Video-Surveillance) |

💡 Not sure? Start with **CameraWall**: it takes five minutes, and the camera addresses you find with it work the same in the server later.

## 📥 Installation

- 🖥️ [Install CameraWall](Install-CameraWall)
- 🌍 [Install Video Surveillance (server and clients)](Install-Video-Surveillance)
- 🐳 [Install with Docker](Install-Docker): the server on a NAS, Linux, a Mac or Docker on Windows
- 🪟 [Docker on Windows](Install-Docker-Windows): with Docker Desktop, or Docker Engine in WSL2
- 🌐 [IIS in front of the server](Install-IIS): the company's certificate and host name, with the server as a Windows service
- 🎞️ [FFmpeg](Install-FFmpeg): only needed when building from source or when it went missing
- 🧭 [Platform support](Platform-Support): what runs where today, and what is coming

## 📖 Using it

- ⚙️ [Settings reference](Settings-Reference)
- 🏃 [Motion detection](Motion-Detection)
- 🎥 [USB cameras](USB-Cameras)
- 📡 [Camera hubs (motionEye)](Camera-Hubs)
- 📶 [Sub-streams and ONVIF](Sub-Streams-and-ONVIF): the live grid and motion detection on the camera's small stream; find and read cameras over ONVIF
- 🕒 [Timeline](Timeline): every camera at once, why nothing was recorded, another CameraWall's recordings
- 💾 [Disk space guard](Disk-Space-Guard)
- 🩺 [Diagnostics](Diagnostics): what CameraWall records for a long test run
- 🖧 [Server reference](Server-Reference): sign-in, roles, API keys, events, live streaming, webhooks

## 🛠️ For developers

- 🔨 [Building from source](Building-from-Source)
- 🏛️ [Architecture](Architecture)
- 🤖 [End-to-end smoke tests](E2E-Smoke-Tests)
- 🎬 [Motion detection storybook](Motion-Detection-Storybook)
- 🧰 [Developer tools](Developer-Tools): Motion Lab and Detection Review, our tools for improving the product
- 🧪 [24/7 soak test](Soak-Test)

## 🔗 Links

- 📥 [Releases and downloads](https://github.com/atc-net-apps/atc-soft-video-surveillance/releases)
- 🐛 [Report a problem or ask for a feature](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues)
- 🔜 [What is coming](Platform-Support#-coming)
