# Building from Source

> **Just want to install the app?** You do not need this page: download the ready-built package from the [latest release](https://github.com/ClodeMaxxing/W10MDashcam/releases/latest) and follow [[Installation]].

## Setup (Windows PC)

- **Visual Studio 2019** with *Universal Windows Platform development*, *C++ (v142) Universal Windows Platform tools*
  and the ARM build tools.
- **Windows 10 SDK 10.0.19041** (the app targets 10.0.19041, minimum 10.0.14393).
- **IP over USB** (comes with the Windows Phone tools) for installing over the cable; otherwise installs go over Wi-Fi.
- The phone in **Developer mode** with Device Portal on (see [[Installation]]).

## Build and install

```
tools\Build-And-Deploy.cmd
```

builds *Release | ARM* and installs on the phone: over USB first, then over Wi-Fi to the address in
`tools\phone-ip.txt` (one line, not committed). **Bump `Version` in `W10MDashcam/Package.appxmanifest` for every
install** (and `Properties/AssemblyInfo.cs` to match), or the phone refuses the package.

| Script | Use |
|---|---|
| `tools\Install-Only.cmd` | Re-install the last build |
| `tools\Get-Phone-Log.cmd` | Download the phone's log (over USB, then Wi-Fi) |
| `tools\Set-Camera-Login.cmd`, `tools\set-camera-config.ps1` | Login and settings over USB |

The phone needs the login over USB too (since 0.7.7), and *Web page* switched on. `tools\set-camera-config.ps1` and
`tools\get-phone-log-usb.ps1` (used by the two `.cmd` files) take `-User` and `-Password`, or the environment variables
`W10M_USER` / `W10M_PASSWORD`; otherwise they ask.
| `tools\Test-RTSP.cmd`, `tools\test-rtsp.ps1` | Check the live view |
| `tools\Soak-Monitor.ps1` | Long-run recorder: every status value every 30 s to `tools\soak\*.csv`, with an HTML report (graphs, memory trend, availability) |
| `tools\Monitor-Portal.ps1` | Whole-phone CPU, GPU and battery from Device Portal (`-Pair PIN` first) |

The build output lands in `out\W10MDashcam_<version>.0_ARM_Test\` (the package, its dependencies and the certificate).

## Code map

| Path | What |
|---|---|
| `W10MDashcam/Recording/` | The recorder (`SegmentRecorder`), the MP4 writer, captions export, crash detection, GPS |
| `W10MDashcam/MainPage.*.cs` | The phone screen: recording, safety (crash detection, saved clips), GPS; `MainPage.xaml.cs` holds camera, power and status |
| `W10MDashcam/Streaming/` | Camera engine, HTTP API and the web page (`CameraPage.cs`, a C# verbatim string), power monitor |
| `W10MDashcam/Rtsp/` | The RTSP server for live view |
| `W10MDashcam.Native/` | The C++ encoder sink that hands each encoded frame to C# |

`NOTES.md` in the repository has the design rules and the lessons learned (storage, the indexer, heat, the camera
pipeline).
