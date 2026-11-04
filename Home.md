# W10MDashcam

**A 4K dashcam for the Lumia 950.** Mount an old Windows 10 Mobile phone on the windscreen, open the app, and it
records the road in short files with loop recording, keeps the clips that matter, stamps every recording with the
time, GPS speed and position, and lets you watch and download recordings from your phone or PC over Wi-Fi.

![The web page: status, notices and the recording card](images/web-status.png)

**New in 0.9.6**: fixes for blurred recordings after *Focus once* (repaired by itself when the app opens), the Heat
protection switch now ends a running protection at once, and the phone no longer stays at 1080p after the slower
recording engine. See the [release notes](https://github.com/ClodeMaxxing/W10MDashcam/releases/tag/v0.9.6).

**New in 0.9** (feature parity with W10MSecurityCam and W10MWebCam): the battery tile turns red the moment the battery
drains on a "Charging" phone (a PC USB port or a small car adapter), not 20 minutes later; a three-level Temp badge; a
chime and vibration for heat protection; the page, `/status`, the log and the stats are readable without the login
(changes and the recordings themselves need it); the addresses follow network changes; a Return to normal mode button
on the phone. Recording, crash detection and GPS are unchanged. Details in the
[changelog](https://github.com/ClodeMaxxing/W10MDashcam/blob/main/CHANGELOG.md).

## What it does

| | |
|---|---|
| 🎥 **4K30 recording** | 24 Mbps H.264 (optional sound), readable number plates. Fragmented MP4: a file cut short still plays. |
| 🔁 **Loop recording** | New file every 1-10 minutes; the oldest are deleted when space runs low. Only the app's own files are touched. |
| 💾 **Save clip** | On-screen button, the phone's camera button, or the web page: keeps the moments before, during and after. |
| 💥 **Crash detection** | The G-sensor saves the clip by itself on an impact (three sensitivity levels). |
| 🛰️ **GPS captions** | Date, time, speed, position and IMPACT markers inside every recording; `.srt` download too. |
| 🗂️ **Smart storage** | SD card or phone storage, space worked out automatically, a footage estimate, Delete all, Format SD. |
| 🚨 **Fails loudly** | If the storage can't keep up or is full, recording stops with a red on-screen warning instead of failing silently. |
| 🌐 **Web page** | Status, settings and the recordings list (play, download, keep, delete) from any browser on the same Wi-Fi. Off until you switch it on. |
| 📈 **Stats page** | Graphs of the last 12 hours: frame rate, write speed, dropped frames, storage, battery, power, heat. |
| 🔌 **Power aware** | Stops recording 60 s after the car's power goes; warns when the charger can't keep up. |
| 📡 **Live view** | Optional RTSP stream for VLC or an NVR. |
| 🌡️ **Heat protection** | Drops to 1080p and saves power when the phone gets hot. |

## Start here

1. [[Installation]]: put the app on the phone. Download the ready-built app from the [latest release](https://github.com/ClodeMaxxing/W10MDashcam/releases/latest); nothing to compile.
2. [[First Drive]]: mount it, open it, and what to expect.
3. [[Recording]] and [[Storage and SD Cards]]: how files, saved clips and space work.
4. [[Screens and Status]]: what everything on the phone and the web page means.
5. [[Troubleshooting]] if something looks wrong, and [[Limitations]] for what the app can't do.

Reference: [[Web Page and Downloads]] · [[Live View]] · [[Settings Reference]] · [[Building from Source]]

## Compatibility

| | |
|---|---|
| **Tested on** | **Microsoft Lumia 950** only |
| **Windows 10 Mobile** | Version 1709 (Fall Creators Update), OS build **10.0.15254.603** |
| **Untested** | Lumia 950 XL (same camera and chipset family) |
| **Unknown** | Other Windows 10 Mobile phones: the app needs a camera that records 4K or 1080p H.264, a G-sensor and GPS; it falls back where it can, but nothing else has been tried |
| **Minimum OS** | Windows 10 build 14393 (the app's minimum); only 15254 has been tested |

Check your phone's build under *Settings > System > About* (OS build). Reports from other phones are welcome.

## Requirements

- A phone from the table above.
- A **car charger** that can keep up (see [[First Drive]]), a windscreen mount, and ideally an **SD card** (32 GB for
  about 2 hours of 4K, 64 GB for 4).
- A PC for the first install (Device Portal in a browser is enough).

## Credits

W10MDashcam is a fork of [W10MSecurityCam](https://github.com/ClodeMaxxing/W10MSecurityCam) 1.1 (RTSP server,
settings page, status, heat protection), which is a fork of [W10MWebCam](https://github.com/ClodeMaxxing/W10MWebCam)
(formerly LumiaCam; camera engine and low-latency encoder). MIT licence.
It is a hobby dashcam: do not rely on it alone as evidence, and check local rules on dashcams and recording sound.
