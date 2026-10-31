# Settings Reference

Every setting on the screens can also be sent as a form field:

- **From the web page's address** (after signing in): `POST http://PHONE-IP:5001/camera/set` with the header
  `X-Requested-With: W10MDashcam` (it stops other websites from changing settings through your browser).
- **Over the USB cable** (no login): `POST http://127.0.0.1:8020/config`, or
  `powershell -File tools\set-camera-config.ps1 -Body "field=value&field=value"`. `GET /config` lists the current values.

```
curl --digest -u admin:PASSWORD -H "X-Requested-With: W10MDashcam" -d "storage=auto&savedlimit=auto" http://PHONE-IP:5001/camera/set
```

## Recording and storage

| Field | Values | Meaning |
|---|---|---|
| `record` | `on` / `off` | Start or stop recording now |
| `recordonopen` | `on` / `off` | Record when the app opens |
| `powerloss` | seconds (10-3600), `off` | Stop recording this long after the charger goes |
| `segment` | 1-30 | Minutes per file |
| `location` | `auto`, `phone`, `sd`, `custom` | Where recordings go (`custom`: a folder chosen on the phone first) |
| `storage` | `auto`, GB, `all` | Space for loop recording |
| `savedlimit` | `auto`, GB, `none` | Space for saved clips |
| `replacesaved` | `on` / `off` | Replace the oldest saved clips when their space is full |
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

## Video, camera and stream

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
| `powersave`, `savepower`, `saveois`, `savefocus` | `on` / `off` |
| `live`, `liveonopen` | `on` / `off` (live view now / when the app opens) |
| `stream` | `start`, `stop`, `restart` |
| `engine` | `normal` (leave safe mode) |
| `torch` | `on` / `off` (flashlight, only while the camera runs) |
| `udp`, `snapshot` | `on` / `off` - USB only |
| `user`, `password` | Change the login (an empty password resets it to admin / admin) |

## HTTP endpoints

| Endpoint | |
|---|---|
| `GET /camera` | The web page |
| `GET /camera/state` | Everything the page shows, as JSON (`recording` holds place, limits, footage estimate, `halted`, `incident`...) |
| `GET /status` | Health JSON (fps, bitrate, battery, memory, Wi-Fi...) |
| `GET /` or `/log` | The app's log (with the log and stats pages on) |
| `GET /stats` | Graphs of the last 12 hours |
| `GET /recordings` | The recordings list as JSON |
| `GET /recordings/file?name=N[&saved=1][&dl=1]` | A recording (byte ranges supported; `dl=1` downloads) |
| `GET /recordings/srt?name=N[&saved=1]` | Its captions as `.srt` |
| `POST /recordings/save` | Save the clip |
| `POST /recordings/lock`, `/recordings/unlock` | `name=N`: Keep / Unlock |
| `POST /recordings/delete` | `name=N&saved=0|1` |
| `POST /recordings/deleteall` | `confirm=DELETE`, plus `saved=1` to include saved clips |

POST requests need the login and the `X-Requested-With: W10MDashcam` header (not over USB).

## Ports

| Port | |
|---|---|
| 5001 | Web page, API and log (Wi-Fi) |
| 8554 | Live view (RTSP, Wi-Fi) |
| 8020 | Everything over the USB cable |
