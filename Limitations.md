# Limitations

## The app must stay open, in front

**W10MDashcam only records while it is open, in front, with the phone unlocked.** Windows 10 Mobile only lets the app
in front use the camera: when the screen locks, another app opens, a call comes in or you press Start, Windows takes
the camera away and recording stops. There is no background camera permission an app can ask for, so no update can fix
this.

What the app does instead:

- It keeps the screen on while the camera runs, but **black** with the preview off (the OLED pixels are off), so it costs
  almost nothing. Tap it to read the status for 15 seconds.
- When you come back to it, recording continues by itself.

## Other limits

| Limit | Details |
|---|---|
| **No start at boot** | Windows 10 Mobile cannot start an app when the phone powers up or is plugged in. Open W10MDashcam at the start of each drive; with *Record when the app opens* on it then records by itself. |
| **One app at a time on the camera** | While W10MDashcam uses the camera, the Camera app can't, and the other way round. |
| **No temperature reading** | Windows 10 Mobile gives apps no temperature. The app takes a charging pause on a good charger as heat (see [[Screens and Status]]), so TEMP shows `Healthy` or `Unstable`, never degrees. |
| **Power loss is seen through the charger only** | If the car keeps its USB socket powered with the engine off, the phone never sees the power go and keeps recording: stop it yourself. |
| **No formatting from the app** | Apps can't format an SD card. *Format SD...* opens the phone's Storage settings instead, and it can't be started from the web page (see [[Storage and SD Cards]]). |
| **Phone storage not visible over USB** | Recordings in the app's own storage can't be copied with File Explorer: use the web page, or record to the SD card (see [[Web Page and Downloads]]). |
| **Aiming restarts the camera** | *Show camera picture* restarts the camera briefly to start and stop the preview, which also starts a new file. |
| **Plain HTTP with Digest login** | The web page, recordings and live view are not encrypted; the login itself is protected by Digest authentication. Use them on a network you trust. The login is needed over the USB cable too. |
| **Wi-Fi bandwidth** | Live view above 24 Mbps (*High bandwidth*) needs 5 GHz Wi-Fi or the USB cable. Downloading big files over Wi-Fi while recording adds load. |
| **Tested only on the Lumia 950** | Windows 10 Mobile 1709, build 10.0.15254.603. Other phones, the Lumia 950 XL included, are untested (see [[Home]]). |
| **Sideloading only** | The app isn't in any store; it is installed with developer mode (see [[Installation]]). |
| **A hobby dashcam** | Don't rely on it alone as evidence or for anything safety-critical, and check local rules on dashcams and recording sound. |
