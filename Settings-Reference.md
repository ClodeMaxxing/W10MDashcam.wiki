# Settings Reference

## Settings on the phone and the web page

The labels as the app shows them, the choices, and what a fresh install uses. *Phone only* means the web page doesn't
show that setting (some can still be sent as a field, see below). Settings are kept across updates.

| Section | On the phone | On the web page | Choices | Default |
|---|---|---|---|---|
| Recording | *Record when the app opens* | *Record when the app opens* | on / off | on |
| Recording options | *Stop when the power is lost* | *Power lost: stop after ...* | After 30 s, 60 s, 2 min, 5 min; *Never (keep recording on battery)* | After 60 s |
| Recording options | *New file every* | *New file every ... min* | 1, 3, 5, 10 min | 3 min |
| Recording options | *Crash detection* | *Crash detection: ...* | Off; Low - big impacts only (2.5 g); Medium (1.6 g); High - also hard knocks (1 g) | Medium |
| Recording options | *Save clip also keeps the next file* | same | on / off | on |
| Recording options | *GPS speed and position* | *GPS* | on / off | on |
| Recording options | *Speed in* | *Speed: ...* | Automatic (by region), km/h, mph | Automatic |
| Recording options | *Time, speed and position in recordings* | same | on / off | on |
| Storage | *Save recordings to* | *Save to: ...* | Automatic (SD card if present), Phone storage, SD card, Chosen folder (after *Choose folder...* on the phone) | Automatic |
| Storage | *Space for loop recording* | *Loop space: ...* | Automatic (fits the storage), 4, 8, 16, 32, 64 GB, All free space (keep a reserve) | Automatic |
| Storage | *Space for saved clips* | *Saved clips: ...* | Automatic (about a fifth of the storage), 2, 4, 8, 16, 32 GB, No limit | Automatic |
| Storage | *Replace the oldest saved clips when full* | same | on / off | off |
| Video | *Resolution* | (first list) | the camera's formats, for example 3840 x 2160 @ 30 fps | 3840 x 2160 @ 30 fps (1080p if there is no 4K) |
| Video | *Bitrate* | *Bitrate: ...* | Auto, 1, 2, 3, 4, 6, 8, 12, 16, 20, 24 Mbps; 30, 40, 50, 60 with high bandwidth | 24 Mbps |
| Video | *High bandwidth (over 24 Mbps)* | *High BW* | on / off | off |
| Video | *Keyframe every* | phone only | 0.5, 1, 2, 3, 4 s | 2 s |
| Video | *Microphone audio (AAC)* | phone only | on / off | off |
| Camera | *Automatic focus, exposure and white balance* | same | on / off | on |
| Camera | *Image stabilization* | same | on / off (off saves processing and heat on a fixed mount; restarts the camera once) | on |
| Camera | *Focus once and lock* (an on/off row) | same | off: a press focuses once and locks there; on: a press releases to continuous autofocus | off |
| Camera | *Focus*, *Exposure*, *White balance* tiles (each Auto / Manual with a slider) | same | Auto, or by hand (focus 0-100, white balance 2000-8000 K) | Auto |
| Streaming | *Live stream when the app opens* | same | on / off | off |
| Power | *Heat protection* | same | on / off (off asks first and ends a running protection at once; off and hot, a *HOT, no protection* warning only) | on |
| Power | *Preview on always* | same | on / off (the preview runs behind the screensaver; costs CPU and heat) | off |
| Network and login | *Web page (settings and recordings)* | phone only | on / off | off |
| Network and login | *Log and stats pages* | same | on / off (needs the web page on) | off |
| Network and login | *Delete saved clips from the web page* | phone only | on / off (needs the web page on). Off: nothing over the network can delete, unlock or replace saved clips or change their space (`savedlimit`, `replacesaved`), even with the login; loop recordings can still be deleted | off |
| Network and login | *Allow RTP over UDP* | phone only | on / off | off |
| Network and login | *Snapshots at /snapshot.jpg* | phone only | on / off | off |
| Network and login | Login: *User name*, *New password*, **Save login** | *User name*, *New password*, *Repeat password*, **Change login** | a new password needs at least 8 characters (one set before 0.8 keeps working); the web page also asks for the *Current password*; an empty password (phone) resets to admin / admin | admin / admin |

Buttons rather than settings: the **recording button** at the top of the status card (START RECORDING / RECORDING), the
**Live view (RTSP)** bar in the Streaming drawer, **SAVE CLIP**, the **Preview**, **Screensaver** (on by default, the
former *Black screen*) and **Flashlight** bars (the flashlight works whenever the camera is open, 30 s at a time),
**Delete all...**, **Format SD...** (phone only).

## Fields and endpoints

Every setting on the screens can also be sent as a form field. Reading is open (view only); changes need the login, over the USB cable too (any
program or web page on the PC the phone is plugged into can reach the USB port), and *Web page* must be on.

- **From the web page's address**: `POST http://PHONE-IP:5001/camera/set` with the header
  `X-Requested-With: W10MDashcam` (it stops other websites from changing settings through your browser).
- **Over the USB cable**: `POST http://127.0.0.1:8020/config` (only over USB) with the same header, or
  `powershell -File tools\set-camera-config.ps1 -Body "field=value&field=value"`. The script takes `-User` and
  `-Password`, or the environment variables `W10M_USER` / `W10M_PASSWORD`, and otherwise asks. `GET /config` lists the
  current values.

```
curl --digest -u admin:PASSWORD -H "X-Requested-With: W10MDashcam" -d "storage=auto&keepnext=on" http://PHONE-IP:5001/camera/set
```

Every change (POST) also needs the phone's address as `Host`: `127.0.0.1` or `localhost` over USB, an IP address over
Wi-Fi (not a host name). curl and the tools send that by themselves when you use those addresses.

### Recording and storage

| Field | Values | Meaning |
|---|---|---|
| `record` | `on` / `off` | Start or stop recording now |
| `recordonopen` | `on` / `off` | Record when the app opens |
| `powerloss` | seconds (10-3600), `off` | Stop recording this long after the charger goes |
| `segment` | 1-30 | Minutes per file |
| `location` | `auto`, `phone`, `sd`, `custom` | Where recordings go (`custom`: a folder chosen on the phone first) |
| `storage` | `auto`, GB, `all` | Space for loop recording |
| `savedlimit` | `auto`, GB, `none` | Space for saved clips (only with *Delete saved clips from the web page* on) |
| `replacesaved` | `on` / `off` | Replace the oldest saved clips when their space is full (only with *Delete saved clips from the web page* on) |
| `saveclip` | `1` | Save the clip now |
| `keepnext` | `on` / `off` | Save clip also keeps the next file |
| `impact` | `off`, `low`, `medium`, `high` | Crash detection |
| `gps` | `on` / `off` | GPS |
| `units` | `auto`, `kmh`, `mph` | Speed units |
| `subtitles` | `on` / `off` | Time, speed and position track in recordings |
| `resume` | `1` | Start recording again after it stopped by itself |
| `testincident` | `1` | Show the "recording is not working" warning on purpose, to see it (clear with `resume=1`) |
| `log` | `on` / `off` | The log and stats pages (the web page itself is switched on the phone) |
| `testpowerloss` | `1` / `0` | Act as if the charger were unplugged (the countdown starts) / back to normal |

### Video, camera and stream

Fields marked *USB only* are accepted over the cable (`/config`); on the phone they are switches in the app.

| Field | Values |
|---|---|
| `format` | `WIDTHxHEIGHT@FPS`, for example `3840x2160@30`, `1920x1080@30` |
| `bitrate` | Mbps, or `auto` |
| `highbw` | `on` / `off` (bitrates above 24 Mbps) |
| `audio` | `on` / `off` (microphone) - USB only |
| `camera` | `auto` / `manual` |
| `focus` | `auto`, `manual`, `once`, or 0-100 |
| `exposure` | `auto`, `manual`, or milliseconds |
| `wb` | `auto`, `manual`, or kelvin |
| `powersave`, `preview`, `keeppreview` | `on` / `off` (the screensaver, the Preview bar, Preview on always) |
| `heatprotect` | `on` / `off` (heat protection; off is applied without the confirmation the phone shows) |
| `saveois` | `on` / `off` (stabilization off; `savepower` and `savefocus` are still accepted) |
| `keyframe` | 0.5, 1, 2, 3, 4 (seconds) |
| `live`, `liveonopen` (also `autostart`) | `on` / `off` (live view now / when the app opens) |
| `stream` | `start`, `stop`, `restart` |
| `engine` | `normal` (leave safe mode) |
| `torch` | `on` / `off` (flashlight, whenever the camera is open) |
| `udp`, `snapshot` | `on` / `off` - USB only |
| `user`, `password` | Change the login (a new password needs at least 8 characters; an empty password resets it to admin / admin). Also `current`, the current password: on the web page (`/camera/set`) since 0.8, on `/config` since 0.8.1 (`tools\set-camera-config.ps1` adds it from the login it signs in with) |

### HTTP endpoints

| Endpoint | |
|---|---|
| `GET /camera` | The web page |
| `GET /camera/state` | Everything the page shows, as JSON (`recording` holds place, limits, footage estimate, `halted`, `incident`...) |
| `GET /status` | Health JSON (fps, bitrate, battery, memory, Wi-Fi...; GPS speed and fix, but not the position since 0.8: use `/camera/state` for that) |
| `GET /` or `/log` | The app's log (with the log and stats pages on) |
| `GET /stats` | Graphs of the last 12 hours |
| `GET /recordings` | The recordings list as JSON |
| `GET /recordings/file?name=N[&saved=1][&dl=1]` | A recording (byte ranges supported; `dl=1` downloads) |
| `GET /recordings/srt?name=N[&saved=1]` | Its captions as `.srt` |
| `POST /recordings/save` | Save the clip |
| `POST /recordings/lock`, `/recordings/unlock` | `name=N`: Keep / Unlock (Unlock only with *Delete saved clips from the web page* on) |
| `POST /recordings/delete` | `name=N&saved=0|1` (`saved=1` only with *Delete saved clips from the web page* on) |
| `POST /recordings/deleteall` | `confirm=DELETE`, plus `saved=1` to include saved clips (only with *Delete saved clips from the web page* on) |

Reading needs no login; every POST, the snapshot and the recording files do. POST requests also need the `X-Requested-With: W10MDashcam` header and the phone's
address as `Host`, over USB too.

### Ports

| Port | |
|---|---|
| 5001 | Web page, API and log (Wi-Fi) |
| 8554 | Live view (RTSP, Wi-Fi) |
| 8020 | Everything over the USB cable |

Port 5001 answers at most 16 connections at once; more get `503` "Busy, try again". A request has to arrive complete
within 10 seconds (a body over 64 KB is refused), and a reply or download the client takes nothing of for 30 seconds
is cut off. The RTSP ports (8554, 8020) take 8 connections, the last one only from the PC over USB; a connection that
has not started playing is closed when it sends no complete request for 30 seconds. After 5 wrong logins from one
address within a minute, that address is refused for 30 seconds (`429 Too Many Requests` on the web page, 401 on
RTSP).
