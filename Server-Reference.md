# 🖧 Server

How the headless server (`AtcSoft.Video.Surveillance.Api`) is configured and what it offers besides the REST endpoints in `src/VideoSurveillance.yaml`. The settings that the clients edit (recording folder, formats, clean-up and so on) are described in [settings.md](Settings-Reference).

---

## ⚙️ Configuration

These are read from the server's configuration: `appsettings.json` next to the server, environment variables, or the command line. They are not part of the settings the clients can change.

| Key | Environment variable | Default | Purpose |
|---|---|---|---|
| `Urls` (`--urls`) | `ASPNETCORE_URLS` | `http://localhost:8585` | Where the server listens. Without an address of its own it answers this machine only, on port 8585 (5000 is taken by Synology and by macOS). `--urls http://+:8585` answers the network; the Windows service and the Docker image do that |
| `Storage:DataPath` | `Storage__DataPath` | `%ProgramData%\AtcSoft\VideoSurveillance` on Windows, `~/.local/share/atcsoft-video-surveillance` elsewhere, `/data` in the Docker image | The folder the server keeps its own files in |
| `Cors:AllowedOrigins` | `Cors__AllowedOrigins__0`, ... | `http://localhost:8585`, `https://localhost:8586` | Which other web addresses may call the API. The web client the server serves itself needs no entry |
| `WebClient:Enabled` | `WebClient__Enabled` | `true` | Serve the web client from the server's own address (see [Web client](#-web-client-and-api-reference)). `false` for a web client hosted elsewhere |
| `ApiReference:Enabled` | `ApiReference__Enabled` | `true` | Serve the API's description (`/openapi/v1.json`) and its reference (`/api-reference`) |
| `ReverseProxy:KnownProxies` | `ReverseProxy__KnownProxies__0`, ... or one value with commas | None (this machine is always trusted) | The addresses of reverse proxies whose `X-Forwarded-For` and `X-Forwarded-Proto` the server believes (see [Behind a reverse proxy](#-behind-a-reverse-proxy)) |
| `ReverseProxy:KnownNetworks` | `ReverseProxy__KnownNetworks__0`, ... or one value with commas | None | The same for whole networks, such as `172.16.0.0/12` |
| `PathBase` | `PathBase` | None (the root) | The path the server lives under behind a proxy that passes the path on, such as `/surveillance` (see [Behind a reverse proxy](#-behind-a-reverse-proxy)) |
| `Setup:LogCode` | `Setup__LogCode` | `false` (`true` in the Docker image) | Write the first admin's setup code into the log, not only where it is (see [The first admin](#-the-first-admin)) |
| `Setup:AllowLocal` | `Setup__AllowLocal` | `true` (`false` in the Docker image) | A browser on the server's own machine creates the first admin without the setup code (see [The first admin](#-the-first-admin)) |
| `Webhooks:Endpoints` | `Webhooks__Endpoints__0__Url`, ... | None | Where camera events are posted — see [Webhooks](#-webhooks) |
| `Video:HardwareDecoding` | `Video__HardwareDecoding` | `false` | Decode the cameras' video on the graphics card (D3D11VA) instead of the processor. The server decodes every picture of a recorded camera for its activity index, so this takes most of that work off the processor. A camera the card cannot decode is decoded on the processor; the log says which is used at start |

### 🎬 FFmpeg

The server needs FFmpeg 9 (the libraries for the engine, `ffmpeg.exe` for live streams). Without it, it logs what is needed and what it found, and exits with code 1. Start it once with `--install-ffmpeg` and it downloads the pinned build, checks it and puts it in `%ProgramData%\AtcSoft\ffmpeg\9.0.2\bin`, where the desktop apps find it too. `ATCSOFT_FFMPEG_PATH` names a folder to use instead. See the [README](Install-FFmpeg) for every folder looked in.

Outside Windows `--install-ffmpeg` is not offered: the server looks for `libavutil.so.61` (Linux) or `libavutil.61.dylib` (macOS) in `ATCSOFT_FFMPEG_PATH`, `/opt/ffmpeg/lib`, `LD_LIBRARY_PATH` and the system's library folders. The Docker image has the pinned FFmpeg 9 build in `/opt/ffmpeg` (`docker/install-ffmpeg.sh`, checked by SHA-256).

### 📁 Data folder

With `Storage:DataPath` set, the server keeps `settings.json` and `cameras.json` in that folder. The recording, snapshot and log folders are moved into it too, as long as they still point at their default location; a folder you picked yourself in the settings is left alone.

Use it to run a second server on the same machine, or to keep the server's data on another drive:

```powershell
$env:Storage__DataPath = "D:\Surveillance"
.\AtcSoft.Video.Surveillance.Api.exe --urls http://localhost:8587
```

The log folder is decided before the rest of the configuration is read. For the debug log to follow the data folder, give `Storage:DataPath` as an environment variable or on the command line, not only in `appsettings.json`.

The data folder also holds the server's security files. Keep them with the rest of it, and out of reach of anyone who should not run the server:

| File | What it is |
|---|---|
| `accounts.json` | The users (passwords hashed), their sessions (refresh tokens hashed) and the API keys (hashed) |
| `signing.key` | The key the access tokens are signed with. Deleting it signs everyone out |
| `keys\` | The keys the camera passwords and webhook secrets are encrypted with. Without it they cannot be read: the server logs which camera or receiver lost its secret, and it has to be entered again |
| `setup-code.txt` | The one-time code that creates the first admin. Only there while the server has no user |
| `server.lock` | Held by the running server, so `--reset-password` knows it runs |
| `audit.log` | Who changed what |

The default data folder, `%ProgramData%\AtcSoft\VideoSurveillance`, is shared: every user of the machine may read it, and the desktop client's installer lets them change it. So the server gives `accounts.json` (and its `.bak`), `signing.key`, `setup-code.txt` and the `keys\` folder access of their own: the local system, the administrators and the account the server runs as, nothing inherited from the folder. It does this when it writes them, and at every start for files an older version wrote. Where that is not possible (a share that does not support it), it logs a warning; then give the server a data folder of its own with `Storage:DataPath`.

**A data file that cannot be read** (`cameras.json`, `settings.json`, `accounts.json`, `webhooks.json`) is never taken for an empty one. The server logs an Error, copies the file to `<file>.unreadable-<time>` and uses `<file>.bak`. A file locked at start-up (a backup or antivirus program) is waited for up to a minute. A file that can be neither read nor copied is not saved over until the server is restarted with it readable. While `settings.json` cannot be read, the clean-up deletes nothing by age or size; it only keeps free space. No setup code is made for an `accounts.json` that cannot be read.

---

## 🔐 Sign-in and access

Every operation needs a signed-in user or an API key; only the sign-in itself (`/auth/setup`, `/auth/token`, `/auth/refresh`, `/auth/sign-out`) and `GET /health` do not. `GET /health/recordings` is for an admin.

### 👑 The first admin

A server without users asks the first client for a user name and a password, and that user becomes the first admin (`POST /auth/setup`). There is no default user or password.

**On the server's own machine** that is all: open `http://localhost:8585` in a browser there (the server MSI does so on its last page) and choose the name and password. Whoever sits at the server could read the setup code anyway.

**From anywhere else** the client also asks for a one-time **setup code**. A server without users writes it to `setup-code.txt` in its data folder and logs where it is, not the code: a log may be read by more people than the data folder. Only administrators can read the file on Windows, so open it from a PowerShell or Notepad started with *Run as administrator* (`Get-Content $env:ProgramData\AtcSoft\VideoSurveillance\setup-code.txt`). The file is deleted once the admin exists. `GET /auth/setup` tells a client whether it needs the code (`setupCodeRequired`) and the name of the file (`setupCodeFile`).

A request counts as local only when it came over the loopback connection, to `localhost` (or `127.0.0.1`, `[::1]`), with no `X-Forwarded-*` or `Forwarded` header. A web page that points its own name at 127.0.0.1 is not local, and a reverse proxy on the same machine connects from there too, so its visitors need the code. A proxy on the same machine that sends none of those headers cannot be told from a local browser; for such a server set `Setup:AllowLocal=false`, and everyone needs the code.

Where the log is the way in, `Setup:LogCode=true` writes the code into the log too, once at each start while there is no user. The Docker image sets it: a NAS shows a container's log, not its files (`docker compose logs` shows it as well). The image also sets `Setup:AllowLocal=false`: no browser runs in the container, and a proxy sharing its network would look like one.

### 🔓 A forgotten password

An admin changes another user's password from the users page. When the only admin forgot theirs, give them a new one on the server, where the data folder is:

```powershell
# Windows, in a PowerShell started with "Run as administrator"
& "C:\Program Files\AtcSoft\Video Surveillance Server\AtcSoft.Video.Surveillance.Api.exe" --reset-password admin
```

```bash
# Docker: with the server stopped, in the same volume
docker compose stop video-surveillance
docker compose run --rm video-surveillance --reset-password admin
docker compose start video-surveillance
```

It writes a new password for the user to the console (never to the log) and ends the user's sessions; sign in with it and choose your own. The server keeps its users in memory and would write over the change, so it must not run meanwhile: on Windows the service is stopped and started again around it; elsewhere a running server (it holds `server.lock` in the data folder) is refused.

### 🎫 Sessions

`POST /auth/token` with a user name and password answers a session:

| Token | Lifetime | Used for |
|---|---|---|
| `accessToken` | 1 hour | `Authorization: Bearer ...` on every call |
| `refreshToken` | 30 days, renewed with every use | `POST /auth/refresh` gets a new session and a new refresh token; the replaced one still works for 2 minutes (see below) |
| `mediaToken` | 12 hours | `?media=...` on the addresses a player or an `<img>` fetches itself: `/recordings-files/...` (a recording, a thumbnail) |

A user keeps at most 20 sessions: signing in a 21st time ends the oldest. `POST /auth/sign-out` with the refresh token signs out. Wrong credentials answer 400, as OAuth's `invalid_grant` does; sign-ins (and the first admin's setup code) are limited to 10 a minute per address. Renewing a session has a limit of its own, 60 a minute per address: a refresh token cannot be guessed, and the web client renews on every page load.

Both clients keep the session across a restart: the web client in the browser's local storage, the desktop client in a file under `%LOCALAPPDATA%\AtcSoft\VideoSurveillance\sessions`, encrypted for the Windows user. They renew the access token a minute before it runs out, and once after a 401. Before a renewal a client reads its stored session: when another browser tab or desktop instance has renewed already, its newer refresh token is the one sent. Only a refused refresh token (400) ends the session, and the stored session is forgotten only while it still holds the refused token, so a newer one another tab saved stays. A 429, a server error or no server keeps the session (the call that needed the renewal fails), and no renewal is tried for 15 seconds, so the calls in between do not run into the renewal's limit. A web tab whose stored session another tab removed (signed out) signs out too.

**Tokens end with their session.** The access and media tokens name the session they were made for. A sign-out, a new password or a deleted user ends the session, and its tokens are refused from the next request on, not when they run out. A changed role refuses the access token too (it names the old role); the client's renewal after the 401 gives a token with the new role, without signing in again. A token made by a server from before this check (without a session) holds while its user does.

**Replaced refresh tokens.** Each renewal replaces the refresh token. For 2 minutes the replaced token still renews, answering with the session's newest refresh token (not another new one) and fresh access and media tokens: tabs that wake at once, or a renewal whose answer was lost to a reload, all end up with the same token. This is kept in the server's memory only. The replaced token used after its 2 minutes means it was most likely copied: the session ends, and the server logs a warning naming the user. Only the token just before the current one is recognised so; older ones are simply refused. After a server restart the replays are forgotten: the token just replaced is refused (not taken for a copy) until its 2 minutes are over, then it ends the session as above. Signing out works with the current token or one replaced within its 2 minutes.

For an unattended desktop client (a wall screen), `Auth:UserName` and `Auth:Password` in its configuration sign it in without the dialog.

### 👥 Roles

| Role | May |
|---|---|
| `viewer` | Watch, list, read the events, play recordings |
| `operator` | Also add, change and delete cameras and layouts, take snapshots, start and stop recordings, delete recordings |
| `admin` | Also change the settings, the webhooks, the users and the API keys, and read the audit log |

The roles are declared per operation in `src/VideoSurveillance.yaml` (`x-authorize-roles`). An admin manages the users and the API keys in either client (the web client's *Users* page, the desktop client's *Users* in the backstage); the last admin cannot be removed or made something else.

### 🔑 API keys

For a program that calls the server (Home Assistant, a script): an admin makes a key with a name and a role, and it is shown **once**. Send it as `X-API-Key: vsk_...`. The server keeps only its hash.

### 📜 Audit log

Every change that succeeded (anything but a read, a sign-in or a lease renewal) is written to `audit.log` with the time, the user or key, the operation and what it was done to. Refused sign-ins and setup attempts are written too. `GET /audit` reads the latest entries.

### 🔐 Secrets at rest

The camera passwords in `cameras.json` and the webhook secrets in `webhooks.json` are encrypted with ASP.NET Core Data Protection (`enc:v1:...`), with the keys in `keys\`. A file written before this is encrypted the first time the server reads it, its backup included. The keys are not encrypted themselves, so the folder can move to another machine: a copy of `cameras.json` alone gives no password away, a copy of the whole data folder does. The cameras in memory keep their passwords as they are, since the streams need them; no password or secret goes to a client or into a log.

### 🔒 HTTPS

Give the server an HTTPS address (`--urls https://+:8586`, a Kestrel endpoint with a certificate, or `https_port` behind a proxy that ends HTTPS) and it sends plain HTTP on to HTTPS and tells browsers to stay there (HSTS; not for `localhost`). Not in Development, where Aspire also hands the clients the plain address. Give the clients the `https://` address: an HTTP client does not send the `Authorization` header on to a redirected address. Without HTTPS, the tokens, and the media token in the addresses, cross the network readable.

### 🔀 Behind a reverse proxy

A reverse proxy (IIS, Caddy, nginx, a NAS's own) says which client it calls for in `X-Forwarded-For`, and whether that client came over HTTPS in `X-Forwarded-Proto`. The server believes them only from a proxy it trusts: this machine always (IIS or a proxy on the same PC needs no setting), others named in `ReverseProxy:KnownProxies` or `ReverseProxy:KnownNetworks`. The client's own address then counts for the rate limits, so the people behind the proxy do not share one limit, and a request that came over HTTPS is not sent to HTTPS again. A caller that is no trusted proxy cannot claim another address: its headers are ignored. A value that is no address or network stops the server at start, naming the value.

The proxy must pass `/events` on as it comes (no response buffering) and keep the query string (`?media=`).

**Under a path of the proxy's site** (`https://nas.example/surveillance/`): a proxy that takes the path off says which in `X-Forwarded-Prefix` (trusted proxies only); for one that passes the path on, set `PathBase=/surveillance`. The web client's page then gets `<base href="/surveillance/">`, and its pages, files, API calls, live streams and recordings all stay below it. In Caddy:

```
handle_path /surveillance/* {
    reverse_proxy localhost:8585 {
        header_up X-Forwarded-Prefix /surveillance
    }
}
```

The desktop client connects to the server's own address (`http://server:8585`) or to a proxy at a host name of its own, not under a path.

---

## 🌐 Web client and API reference

The server serves the web client from its own address: `http://<server>:8585` in any browser, phone included. The client's pages share addresses with the API (`/cameras`, `/recordings`, ...): a browser loading a page asks for it as a navigation (`Sec-Fetch-Mode: navigate`), which the API never gets from its clients, so that is answered with the web client and every other request reaches the API. The page is never cached, so a new server brings its new web client. The client calls the server it was loaded from; `ApiBaseAddress` in its `appsettings.json` points it elsewhere when it is hosted apart (`WebClient:Enabled=false` on the server then).

The API's description is at `/openapi/v1.json` and a reference to try it in at `/api-reference`. `ApiReference:Enabled=false` hides both.

---

## 🪟 As a Windows service

The same exe runs as a console app or, started by the service control manager, as the Windows service `AtcSoftVideoSurveillance`. A service starts in the system folder; the server then takes its own folder for the web client and `appsettings.json`.

The server's MSI installs it so, self-contained with FFmpeg 9: under its own virtual account `NT SERVICE\AtcSoftVideoSurveillance` (no password, only the rights it is given), starting with Windows and again after a crash, listening on `http://+:8585` (`msiexec /i ... PORT=9000` for another port), with that port open in the firewall for private and domain networks. Its last page opens the web client, where you choose the first admin's name and password (see [The first admin](#-the-first-admin)). The data folder stays `%ProgramData%\AtcSoft\VideoSurveillance`, so the data of a server started by hand is kept, and the service's account is given its files, the secrets included. A Start menu link opens the web client. The service has no console: it writes its log to `logs` in the data folder, kept for seven days.

A virtual account reaches a network share as the computer (`DOMAIN\PC$`). For recordings on a NAS share, give the computer write access to the share, or run the service as a named user (*Services* > *Log On*) and give that user the data folder.

---

## ❗ Errors

Every error the server answers is an [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) problem, `application/problem+json`, as `src/VideoSurveillance.yaml` declares:

```json
{ "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5", "title": "Not Found", "status": 404, "detail": "Camera 6f0c… not found." }
```

- `detail` says what went wrong, in words a person can read. A client shows it as it is.
- The framework's own errors are problems too: an address the server does not have (404) and a body that is no JSON (400).
- A value outside the limits in the specification (a name of 1-256 characters, a port of 1-65535, a timeout of at least a second, ...) is refused before the handler runs: a 400 validation problem with one entry per field in `errors`, keyed by the name the client sent (`port`, `displayName`). Nothing is stored.
- The clients show the server's words: the field messages of a 400, else `detail`. The desktop client in its "Failed to ..." dialogs, the web client after the page's own sentence.
- An unhandled exception is a 500 problem without the exception's text. In Development the developer exception page shows it instead.
- A snapshot of a camera that exists but gives no picture is 503; 404 is a camera the server does not know.
- A 503 that will pass says when to ask again in `Retry-After` (seconds): 5 for a snapshot of a camera that is still connecting, 30 for a recording disk that cannot be read.
- Too many calls from one client address are a 429 with `Retry-After` (see *Limits, caching and retries*).

In a handler, the generated factories make the problem: `NotFound("…")`, `Conflict("…")` and `ServiceUnavailable("…")` and `BadRequest("…")` take the message, and `retryAfter:` where the specification declares the header.

An enum is written and read as the specification writes it: `rtsp`, `topLeft`, `rotate90`. Clients built on generator 2.x sent the C# member name (`Rtsp`, `TopLeft`); the server refuses that with a 400, so update the server and the desktop client together.

---

## ✏️ Changes

An update changes only what it sends. A property the request leaves out keeps its value: in `PUT /settings`, `PUT /cameras/{id}` and `PUT /layouts/{id}`. So a client that does not know a property yet cannot reset it. To clear a text, send it empty: a camera's password, for example, is removed with `""` and kept when it is left out.

A response lists in `required` everything the server always sends. What it may leave out is optional: a camera's connection state and USB settings, a recording's thumbnail.

A create (`POST /cameras`, `/layouts`, `/webhooks`) answers 201 with the new resource, and its address in `Location` (`/cameras/{id}`).

---

## 🛡️ Limits, caching and retries

All three are declared in `src/VideoSurveillance.yaml`, and the generator builds them; nothing is configured by hand.

- **Rate limits** (`x-ratelimit-*`), per client address. A call over the limit is a 429 problem with `Retry-After`.

  | Operation | Limit | Why |
  |---|---|---|
  | `GET /cameras/{id}/snapshot` | 20 per 10 s | a snapshot opens the camera's stream |
  | `POST /webhooks/{id}/test` | 10 per minute | a test sends a request to someone else's server |
  | `POST /auth/token`, `POST /auth/setup` | 10 per minute | guessing a password or the setup code |
  | `POST /auth/refresh` | 60 per minute | renewals from several browsers behind one address; a refresh token cannot be guessed |
  | `POST /auth/setup`, `POST /auth/token` | 10 per minute | guessing a password or the setup code |
  | `POST /hubs/probe`, `POST /hubs/cameras` | 10 per minute each | each signs in to another machine (a camera hub) |
  | `POST /onvif/profiles` | 20 per minute | each signs in to a camera |
  | `POST /onvif/discover` | 6 per minute | each search listens on every network card for three seconds |

- **Output cache** (`x-cache-*`): `GET /devices/usb` is kept 5 seconds, since enumerating the devices takes a moment. A USB camera plugged in or pulled out drops it at once (`UsbDeviceCacheEvictor`), so the next read has the new list. A cached answer has an `Age` header.
- **Retries in the clients** (`x-retry-*`): both clients call the generated `AddApiResilience()`. An attempt has two minutes and all attempts together five, since some calls are slow by nature (starting a recording waits for the camera; saving a changed folder layout moves the recordings). A failed read (5xx, 408, a timeout, a 429 that asks for a short wait) is tried up to 3 more times, after the wait a 503 or 429 asks for in `Retry-After`. A change is sent once: POST and PATCH are never repeated, and every PUT and DELETE has `x-retry-enabled: false`. A new PUT or DELETE needs it too. `GET /events` is not repeated either: its reader resumes on its own.

The specification is validated `Strict`. Where a rule does not fit one operation, the operation switches it off with `x-atc-suppress` and says why (`captureSnapshot` also saves the picture; `stopRecording` stops rather than deletes).

---

## 🌊 Events

`GET /events` carries the camera events - connection, recording, motion and USB - as one stream of Server-Sent Events. It is how the server tells the clients what happens. Both clients read them here (the WPF client with `SurveillanceEventService`, the web client with `EventStreamService`):

```bash
curl -N "http://localhost:8585/events?cameraId=47c2d0ad-b1c1-424f-91de-70d7ef99b279"
```

```text
id: 412
data: {"type":"recordingStateChanged","cameraId":"47c2d0ad-...","timestamp":"2026-10-15T09:00:00+00:00","recording":{"cameraId":"47c2d0ad-...","newState":"recording","oldState":"idle","filePath":"...","timestamp":"..."}}
```

- **One model:** `SurveillanceEvent` has a `type` (`connectionStateChanged`, `recordingStateChanged`, `motionDetected`, `usbCameraLifecycleChanged`, `activityChanged`) and the matching part (`connection`, `recording`, `motion`, `usb`, `activity`). `activityChanged` comes from every recorded camera, watched for motion or not: once when something starts to move somewhere (a confirmed track) and once when nothing has moved for five seconds or the recording ends, with the recording and offset to play it from. The timelines of both clients grow by it. The states are written as the REST API writes them (`connected`, `deviceUnplugged`, `recordingMotion`, `replugged`). A client reads the part that is filled; a type it does not know has none it knows, and is read past.
- **Resume:** every event has an id. Send the last one you read as `Last-Event-ID` and the stream goes on after it, from a buffer of the latest 4,096 events. The boxes of a motion going on (up to four a second per camera) go out live but are not kept: the buffer has a motion's start and end, the recordings and the connections, hours of a busy server. A box update has the id of the last event kept, so resuming from it misses nothing; `X-Events-Missed` says how many the buffer no longer had. The ids start from the time the server started, so an id from before a restart gets the whole buffer and `X-Events-Missed` of at least 1: what happened while the server was down is not known, and a client loads what it shows again (the WPF client's `OnMissedEvents`).
- **Heartbeat:** the response headers come at once; then a named `ping` event after `heartbeatSeconds` (15) without an event, so a proxy does not close the idle connection. The generated clients read past it.
- **A slow reader** may fall 1,024 events behind (some 8 seconds of 32 cameras in motion); further behind, it is cut off and resumes. It never holds up the others.
- **Filter:** `?cameraId=` for one camera.

The web client's pages read it with `EventStreamService` and the desktop client with `SurveillanceEventService`; both resume by themselves. The desktop client's status bar and its "connection lost" toast follow it too. Both clients ask for the 15 s heartbeat and take a stream with no data for 45 s as dead: they connect again with `Last-Event-ID`. After a `401` they go on from the last event read once the session is renewed.

---

## 📼 Recordings and thumbnails

`GET /recordings` lists the recordings, newest first. `?from=` and `?to=` (date and time) list only those that started in that span, `?limit=` (1 to 10,000) only the newest that many, and `?cameraId=` one camera's: the server then reads lengths and activity for those only, not the whole archive. The web client fetches its list once and, after a recording event, only the last two hours. Each entry has:

| Field | Meaning |
|---|---|
| `filePath` | Where the recording is, below the recording folder, with forward slashes |
| `thumbnailPath` | Where its thumbnail is, the same way; `null` when it has none |
| `startedAt` | When it started. Taken from the file name, which is in UTC on the server |
| `duration` | Its length, ISO 8601 (`PT1M5S`). Empty while it is being recorded, when the file cannot be read, or when the server has not read the file yet: lengths are read in the background after a start, so a large archive fills in over the following listings |
| `inProgress` | `true` while it is still being recorded |
| `id` | The same for a file every time it is listed |

The files themselves are fetched from `/recordings-files/{filePath}` and `/recordings-files/{thumbnailPath}`, signed in, with an API key, or with the session's media token as `?media=` (a video player or an `<img>` cannot send a header). Escape each folder and file name of the path on its own (a camera name may contain `#`, `?`, `&`, `+` or `%`). Only recordings (`.mp4`, `.mkv`, `.avi`) and thumbnails (`.png`) are served, from the recording folder that is in the settings at the time of the request. Every camera records below that folder: a recording folder of its own, which a camera imported from CameraWall can carry, is not used by the server (it logs a warning once per camera), so nothing is recorded where the server cannot list, serve or clean it.

`DELETE /recordings?filePath={filePath}` deletes one finished recording, its thumbnail, its activity index, its preview pictures and its review, and the day folder it leaves empty. `filePath` is the path the listing returned. The answers:

| Answer | When |
|---|---|
| `204` | The recording is deleted |
| `409` | It is still being made, by the server or by another program that has the file open |
| `404` | There is no such recording |
| `400` | The path does not name a recording: it leads out of the recording folder, is a full path, or is a thumbnail or any other file. Nothing is touched |

The server makes a thumbnail for every recording file, the way the standalone app does: one picture or a 2 x 2 grid (the *Thumbnail tiles* setting), stored next to the video or in `thumbnails\` (the *Keep thumbnails in a separate folder* setting). Thumbnails and preview pictures are drawn with GDI+ on Windows and with FFmpeg elsewhere (Linux, macOS, the Docker image): the same pictures and files.

Beside every recording file the server writes its **activity index**, `{file}.activity.jsonl`: one line for every analysed second, with how much of the picture differed from the learnt scene and how many moving things were followed. A camera that is recorded is analysed (two to four pictures a second) even when it is not watched for motion; that analysis reports no motion, so no badge, webhook or motion recording comes of it. A recording analysed afterwards (*Analyse recording*) is read from its start with no learnt scene, so its first 3 s only teach the scene and show nothing moving (`RecordingAnalysis.WarmUpSeconds`). The index moves, is protected and is deleted with its recording; one whose video was never made (a recording that ended before its first picture) is removed when it ends.

When a recording or segment ends, the server makes its **preview pictures** in the background, one recording at a time: `{file}.previews.jpg`, small tiles (the longest side 160 px) evenly over the recording, at most 600, and a tile of the busiest second of each event, with their index `{file}.previews.json`. `GET /recordings/previews?filePath={filePath}` says where each tile is and gives `imagePath`, fetched from `/recordings-files/` with the media token like a thumbnail. A finished recording without previews (one from before them) is queued by that call, and the answer says `isBeingMade`; a recording still being written has none until it ends. An analysed recording gets them again, with its events' tiles. They move, are protected and are deleted with their recording.

`GET /recordings/activity?filePath={filePath}&buckets={n}&durationSeconds={s}` gives a recording's activity for a timeline: `n` equal stretches (1 to 4000, 500 when left out) over `s` seconds (the index's own length when left out), each with the most that happened in it, never the average, so a five-second event is not lost in an hour. A stretch with `isAnalysed` false is unknown, not quiet. A recording made before the index has `hasIndex` false. The index of a recording in progress grows every second, so the answer is not cached.

`POST /recordings/review/verdicts?filePath={filePath}` (operator and admin) adds a person's verdict on a stretch of a finished recording, as a timeline's right-click gives it: `fromSeconds`, `toSeconds` (seconds into the recording), `verdict` (`correct`, `falseBox`, `missed` or `wrongCount`), and optionally `count` and `label`. The server adds it to the review beside the recording, `{file}.review.json`, which a recording without one gets with its camera's motion settings and zones (turned to the recording's rotation). Reviews are the truth real recordings are scored against when the detector changes (see [Motion Detection Storybook](Motion-Detection-Storybook)). A recording still being made (`409`), a stretch that does not end after it starts (`400`) and a review that cannot be read (`409`; it is not written over) are refused. The review moves, is protected and is deleted with its recording.

`GET /timeline?from={from}&to={to}&cameraId={id}&buckets={n}` gives one lane per camera over a span of at most seven days: where recordings cover it (from the video files, so a recording without an index still counts as recorded), the span in `n` equal stretches (1 to 4000, 1000 when left out), each recorded or a gap, analysed or not, with the most that happened in it, the gaps with their reason (`offline`, `notRecording`, `diskFull`, `serverDown`, or `unknown` before the server kept a history), and the events to the second with the recording and offset to play each from. `GET /timeline/events?after={moment}` (or `before`) finds the nearest events across the recordings, looking at most seven days away (`limit` 1 to 100). The server reads each activity index once into a short summary and keeps the summaries in memory; a cold day of ten cameras takes under a second.

The reasons come from a history the server keeps in `{data}/availability`: one `{cameraId}.jsonl` per camera with its changes (online, offline, recording started and stopped, stopped by the disk-space guard) and `server.jsonl` with the server's starts and stops (`AvailabilityHistoryService`). Every 30 seconds the server writes the time to `server.alive`; a server that stopped without saying so (a crash, a power cut) is noted at its next start as stopped at that time. A gap takes the state at its start and is cut where the state changes on the way; a stopped server comes before an offline camera, and that before a full disk. CameraWall keeps the same kind of history for itself (see [Timeline](Timeline)). Both clients colour a gap by its reason (`TimelineGapColors` in Core, the web client's copy kept equal by a test), name it when the pointer rests on it, and show a legend.

### 🔁 Keeping recordings going

- A recording started with *Start recording* (`POST /cameras/{id}/recording`) goes on after the camera drops out and after a server restart, until it is stopped (`DELETE /cameras/{id}/recording`) or the camera is deleted. The server keeps these in `recording-intents.json` in the data folder.
- Turning record-on-connect off (or a camera to motion only) stops the recordings the server started for it.
- A camera that drops while it plays is opened again after 5 seconds; if that fails, it waits as below.
- A watched camera that still sends packets but whose picture has not changed since the last check (30 seconds) is closed and opened again: motion detection would otherwise compare the same picture with itself.
- A camera that cannot be reached is tried again after 30 seconds, doubling, and at least every 2 minutes.
- A recording that cannot write (a full disk, a share that went away) is tried again after 30 seconds, doubling up to 15 minutes.
- A recording started on a camera the server watches for motion uses the same connection to the camera.
- Changing a camera's address, sign-in, stream options or recording codec restarts its recording and live view within about 30 seconds, in a new file. Deleting a camera stops its recording and live view; its recordings are kept.
- Changing the recording folder does not move the recordings already made. Move them to the new folder yourself to keep listing, playback and clean-up working for them.

---

## 📡 Camera hubs

A camera of a camera hub (motionEye or motionEyeOS on a Raspberry Pi) is added through the server, for operators and admins; see [Camera hubs](Camera-Hubs) for what to switch on in motionEye.

- `POST /hubs/probe` with the hub's `address`, `userName` and `password` signs in to the hub (the password is not kept) and answers `outcome` (`listed`, `unreachable`, `notThisKind`, `signInRefused`), `olderSignIn` (a motionEye before 0.44, as in motionEyeOS, whose sign-in is the older, less secure one) and its `cameras`: `id`, `name`, `resolution`, `framesPerSecond`, `isUsb`, `picture` (JPEG) and `problem` (`none`, `disabled`, `streamingOff`, `onAnotherHub`). The cameras' stream credentials are never returned.
- `POST /hubs/cameras` with the same and the hub's `cameraId` (and an optional `displayName`) lists the hub again and adds the camera as a network camera on its stream, with the stream's credentials read from the hub by the server, recorded as H.264 (motionEye streams MJPEG). It answers 201 with the new camera's `id` and `displayName`; a camera that cannot be added is a 400 with the reason.
- A camera added from a hub has `hub` in `GET /cameras`: the hub's `kind`, `address` and the camera's `cameraId` and `cameraName` on it.

---

## 📶 Sub-streams and ONVIF

A network camera may have a **sub-stream** (`subStreamPath`, and `subStreamPort` when it differs from `port`) on `Camera`, `CreateCameraRequest` and `UpdateCameraRequest`. On an update, `subStreamPath: ""` removes it and its port, a `subStreamPort` of `0` is the main stream's port, and leaving them out keeps them. See [Sub-streams and ONVIF](Sub-Streams-and-ONVIF) for what uses which stream.

- **One pipeline over two connections.** The server opens such a camera as a `SubStreamMediaPipeline`: the sub-stream, decoded, gives the pictures (motion detection, the activity index, the grid's live stream); the main stream, held without decoding (`StreamOptions.DecodeVideo = false`), records, with the motion pre-roll. The motion analysis takes the main stream's picture shape, so a squeezed sub-stream is analysed as the main stream shows it.
- **A sub-stream that fails** (it does not open, or stops) fails that pipeline once and is noted (`SubStreamAvailability`): the camera is opened on its main stream alone for ten minutes, or until its sub-stream path changes. `subStreamStatus` on `Camera` says `notConfigured`, `inUse` or `unavailable`.
- **A snapshot** of such a camera opens the main stream for the picture, then falls back to the shared pipelines' (the sub-stream's) picture.

ONVIF, for operators and admins (rate limits above; nothing is stored, nothing is audited):

- `POST /onvif/discover` sends a WS-Discovery probe from each IPv4 network card (time to live 1) and answers the devices that replied within three seconds: `address`, `port` (of the device service), `name`, `hardware`; only devices on a private, link-local or named address. `couldProbe` is false when no card could send the probe, as in Docker on a bridge network: the server needs host networking to search.
- `POST /onvif/profiles` with `address`, an optional `port` (80, 8080, 8000 and 2020 are tried), `userName` and `password` reads the camera's media profiles (`GetCapabilities`, `GetProfiles`, `GetStreamUri`, signed with a WS-Security PasswordDigest at the camera's clock) and answers `outcome` (`read`, `notOnvif`, `unauthorized`, `timeout`, `noRtspProfile`), the `profiles` (`token`, `name`, `encoding`, `width`, `height`, `port`, `path`), and the proposed `port` and `path` of the main stream and `subStreamPath` and `subStreamPort` of the sub-stream: the largest stream, and the smallest at least 320 wide and at most half as wide. Paths keep their query (`?channel=1&subtype=1`); no user or password is in them. A camera that names another host for its media service is asked at the address and port that answered.

---

## 📺 Live streaming

Both clients watch a camera through HLS, on a **lease**:

| Call | What it does |
|---|---|
| `POST /cameras/{id}/stream` | Takes a lease on the camera's stream: `?stream=sub` the sub-stream (the live grid), `?stream=main` or nothing the main stream (full screen; a client from before sub-streams sends nothing). A camera without a sub-stream plays its main stream for either. Answers `200` with `leaseId`, `playlistUrl` (below `/streams/`) and `renewSeconds` once the stream can be played (up to a minute for a camera slow to give its first segment); `404` for an unknown camera; `503` with the reason and `Retry-After` when the stream could not be started |
| `PUT /cameras/{id}/stream/{leaseId}` | Renews the lease, every `renewSeconds` (30) while the viewer watches. `404` when the server no longer has it (it ran out, or the server restarted): the viewer starts the stream again |
| `DELETE /cameras/{id}/stream/{leaseId}` | Gives the lease back; one that is already gone is no error |

The stream runs while one lease on it is alive: viewers share it, and it stops with the last lease. A camera with a sub-stream can have two streams going, one of each; the sub-stream is taken from the server's own pipeline when it has the camera open, the main stream is the FFmpeg tool's.

- A network camera's stream is made by the FFmpeg command-line tool. It is taken from the folder the video engine loads its FFmpeg libraries from, so it needs no entry in the `PATH`; without it there, the `PATH` is searched.
- A network camera's video is passed on as it is (no re-encoding), so a rotated camera is **not** rotated in the stream. A client turns the picture itself, from the camera's `rotation`.
- **A USB camera has one pipeline for everything.** Windows lets one program at a time open a USB camera: a second opener connects and gets no pictures. So the server keeps the camera's one pipeline (`ICameraPipelineHost`, implemented by `CameraConnectionService`), and a live view, a recording someone starts, a snapshot, record-on-connect and motion watching all use it. Watching and recording work in either order, and stopping one leaves the other running. The camera is opened for the first of them and closed when nothing needs it any more.
- A USB camera is therefore not streamed by the FFmpeg tool: the server's video engine writes the playlist and segments itself, from the same encoder as the recording (a USB camera sends uncompressed pictures, so both are encoded to H.264; that costs processor time for every USB camera in use). A camera that captures sound is streamed with it (AAC, from the same sound encoder as the recording); the tile starts muted and the viewer turns the sound on.
- A USB camera that cannot be opened (unplugged, or the server is reconnecting to it for its own recording) answers the live view and `POST /cameras/{id}/recording` with the reason (`409 Conflict` for the recording).
- A lease that is not renewed for two intervals (a minute) runs out, so a viewer that goes without a word (a closed tab, a laptop that sleeps) does not keep the camera's transcoder running. `HlsStreamReaperService` sweeps the leases and the streams.
- A camera's user name and password are removed from everything the server logs or sends back about a stream.
- A live stream's files are under `%TEMP%\linksoft-hls\instance-<id>`, a folder per server run. Its FFmpeg processes end with the server; what a killed server left behind is cleaned up at the next start. FFmpeg's own output is logged only with debug logging on.

---

## 🏃 Motion detection

A camera with *record on motion* on (the application's setting, or the camera's own override) is kept open by the server and watched.

- **What counts as a motion:** from the first picture in which something moved until the scene has been quiet for the post-motion time. Something that pauses for a moment does not end it.
- **Recording:** a motion starts a recording and its end stops it. The file begins about 5 seconds before the motion (from the video the server keeps of the camera), and is named, placed on the timeline and indexed from that first picture (a USB camera, or one recorded as H.264 from another format, is encoded while it is recorded and starts at the motion). After a motion recording, the next one waits for the cooldown; a motion that begins during the cooldown is recorded as soon as it is over, as long as the motion lasts (moving or not), and the pre-roll takes the file back to before it began. A camera that is *recorded on connect* as well is recording anyway; watching it only makes the motion events.
- **Events:** clients get `motionDetected` on `GET /events` for every analysed picture with movement (with the boxes, for overlays) and once when the motion is over. Webhooks get `motion.started` and `motion.stopped`, once each.
- **Changed settings:** motion settings changed while the server runs (the application's or a camera's own) reach a watched camera within about 30 seconds, at its next quiet moment, so a motion going on is not cut.
- **How it looks:** up to four pictures a second, compared with the same analysis as the desktop app, at the analysis size from the settings. A higher analysis frame rate in the settings is capped at four.
- **Cost:** each analysed picture is captured as a PNG and decoded again. Two USB cameras at 1280x720, both watched and recorded (which for a USB camera includes encoding), used about 1.4 processor cores.
- **Every platform:** the detector reads the engine's small grey pictures of the stream, on Windows, Linux and in the Docker image alike.
- **Settings are read when a camera starts being watched.** A change to the motion settings reaches a camera the next time it is opened; turning record-on-motion on or off takes effect within half a minute.
- **USB cameras:** a watched USB camera is held by the server; the web client's live view of it is served from the same open pipeline.
- **Starting a recording by hand** for a watched camera opens the camera a second time. That works for a network camera and fails for a USB camera.

---

## 🔔 Webhooks

The server can post what happens to other systems (Home Assistant, Slack, a script of your own). Every receiver under `Webhooks:Endpoints` gets an HTTP `POST` per event.

```json
{
  "Webhooks": {
    "Endpoints": [
      {
        "Url": "https://example.org/hooks/surveillance",
        "Secret": "a-long-random-text",
        "Events": [ "motion.*", "camera.disconnected" ]
      }
    ]
  }
}
```

| Setting | Meaning |
|---|---|
| `Url` | Where to post. `http` or `https` |
| `Secret` | Optional. When set, the body is signed |
| `Events` | Optional. The events this receiver wants, by name or by group (`motion.*`). Left out: all of them |

### ➕ Receivers added while the server runs

Receivers can also be added, changed, tested and removed without touching the configuration: on the **Webhooks** page of the web client, or over the API.

| Call | Does |
|---|---|
| `GET /webhooks` | Lists all receivers, those from the configuration first |
| `POST /webhooks` | Adds one (`url`, optional `secret`, optional `events`) |
| `PUT /webhooks/{id}` | Changes one. Without `secret` the secret stays as it is; an empty `secret` removes it |
| `DELETE /webhooks/{id}` | Removes one |
| `POST /webhooks/{id}/test` | Sends a `webhook.test` event to that one receiver and answers whether it took it |

- They are kept in `webhooks.json` next to `settings.json`, secret included, like the camera passwords in `cameras.json`.
- A secret is never sent back: a receiver only says whether it has one.
- A receiver from the configuration is listed, and can be tested, but is changed in the configuration (`409 Conflict` otherwise).

### 📨 Events

| Event | When | `data` |
|---|---|---|
| `camera.connected` | A recorded camera connected | `state` |
| `camera.disconnected` | A recorded camera was lost, or stopped being recorded | `state` |
| `recording.started` | A recording file was started | `filePath` |
| `recording.stopped` | A recording file was finished | `filePath` |
| `motion.started` | Motion began | `changePercentage` |
| `motion.stopped` | Motion ended | `changePercentage` |

A recording that is split into segments reports a stop and a start for every file. `filePath` is the path `GET /recordings` lists the file under, so a receiver can fetch it from `/recordings-files/`.

The server follows a camera's connection only while it records it, so the camera events follow the recording. Motion events come when the server detects motion. Server-side motion detection is not built yet (see the roadmap), so today no motion events are sent.

### 📤 The request

```http
POST /hooks/surveillance
Content-Type: application/json
X-AtcSoft-Event: recording.stopped
X-AtcSoft-Delivery: 5f1c0e6d6f4b4a0b9d3c0c7a4c1f2e11
X-AtcSoft-Signature: sha256=6d0f...

{
  "event": "recording.stopped",
  "cameraId": "47c2d0ad-b1c1-424f-91de-70d7ef99b279",
  "cameraName": "Front Door",
  "timestamp": "2026-10-13T10:15:00+00:00",
  "data": { "filePath": "Front Door/2026-10-13/Front Door_20261013_101500_000.mp4" }
}
```

- **Signature:** `sha256=` followed by the HMAC-SHA256 of the body, keyed with the secret, in lower-case hex. Compute the same over the raw body you received and compare.
- **Delivery id:** the same for every attempt of one delivery, so a receiver can ignore a repeat.
- **Body:** the `WebhookPayload` schema in `src/VideoSurveillance.yaml`. `data` has `filePath` (recording events), `state` (camera events), `changePercentage` (motion events) or `message` (the test event); a field the event has no value for is left out.

### 📬 Delivery

- A receiver that answers with a server error (5xx), `408` or `429`, or cannot be reached, is tried three times.
- A receiver that refuses the request (any other 4xx) is not tried again.
- A receiver has 10 seconds to answer.
- Each receiver has its own queue of 500 events, so a slow receiver never holds up the others. When a receiver is slower than events arrive, its oldest are dropped and the server says so in its log.
- A receiver that fails three events in a row is paused for a minute; its events wait meanwhile.
- The log names a receiver by scheme and host only, and never contains the secret.
- Receivers in the configuration are read when the server starts. Receivers added through the API or the web client take effect at once.
