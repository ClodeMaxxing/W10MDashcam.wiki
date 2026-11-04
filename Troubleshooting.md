# Troubleshooting

### A red "RECORDING IS NOT WORKING" banner appeared

Recording stopped by itself because the storage needs you; the banner says why. Fix the cause, then tap **Resume
recording** (or *Start recording*, or `resume=1`). The reasons and fixes are listed in
[[Storage and SD Cards|Storage-and-SD-Cards#when-recording-stops-by-itself]].

### "Frames dropped" warnings, or a choppy recording

- Recording into a **Videos, Pictures or Music** folder: Windows' indexer reads every new file and slows the phone down.
  Use *Automatic*, *Phone storage* or the SD card's `W10MDashcam` folder.
- **Heat:** a hot phone slows down. Shade it, and check the TEMP and POWER tiles.
- A slow or worn **SD card**: try another card (Class 10 / U1 or better, ideally high endurance).
- Downloading big files over Wi-Fi while recording adds load; download after the drive.

### The STORAGE tile says only a few minutes

You are probably recording to the phone's internal storage (an amber notice says so) or the card is nearly full of
other files. Insert or empty an SD card; Automatic uses it straight away. See [[Storage and SD Cards]].

### The battery falls although the phone is plugged in

4K recording draws several watts. A weak car adapter, a long thin cable or a PC USB port can't keep up: the POWER tile
shows a minus sign. Use a stronger adapter (2 A or more), or lower the resolution or bitrate.

### Recordings are blurred (sharp for a second, then soft)

The focus was locked at the lens's nearest point: lights in the picture look like big round discs. Before 0.9.6,
*Focus once* could lock there because the Lumia 950 sometimes reports that position after a good autofocus. 0.9.6
switches such a saved focus back to automatic when the app opens, and Focus once no longer locks there. If it still
happens, set Focus to **A** under *Camera* (the status shows `focus ... (Continuous)` when it is right).

### The phone stays at 1080p

Heat protection is on (red `HEAT PROTECTION`; switching it off under Power gives you your settings back at once), or
the slower recording engine is running (`SAFE`, limited to 1080p). Before 0.9.6 that engine's 1080p limit could be
saved as your own resolution: pick 4K once under *Video*.

### TEMP says Hot / heat protection keeps switching on

Windows pauses charging when the battery is hot, and the app takes that as heat. On a desk this usually means the power
source is too weak: a PC USB port can't supply enough current, so the phone drains its battery while "charging" and
heats up. Use a wall or car charger of 2 A or more. In the car, also keep the phone out of direct sun.

### Recording stopped when I parked / didn't stop

When the charger goes, an orange countdown shows and recording stops after 60 seconds (*Recording options > Stop when
the power is lost* sets 30 s to 5 min, or *Never*). It starts again when the power returns. If your car keeps the USB
socket powered with the engine off, the phone never sees the power go: stop recording yourself, or the car battery
and the phone keep running. A charging pause because of heat does not count as a power loss.

### SPEED shows N/A

No GPS fix yet, or location is off. Check *Settings > Privacy > Location* (on, and allowed for W10MDashcam), then give it
a minute outdoors with a view of the sky. The recordings carry the time even without a fix.

### The captions don't show in my player

The subtitle track is a standard MP4 text track: in VLC choose *Subtitle > Sub Track*. Or download **Captions** from the
web page and keep the `.srt` next to the video with the same name. (Some tools, such as ffprobe, report the subtitle
track with no duration: harmless.)

### A saved clip shows "saving"

Windows (usually the media indexer) still has the file open. It is protected and moves to Saved as soon as it is free.

### Crash detection saved clips I didn't want / missed a knock

Change the level under *Recording options > Crash detection*. The line below it shows the live reading and the last
impact, so you can see what your mount and roads do. Taps on the screen within 2 seconds never count.

### The web page doesn't open

It is off on a fresh install: switch on **Web page** under *Network and login* on the phone. The phone and the browser
must be on the same Wi-Fi; the address is shown under the switch.

### The web page looks out of date, or empty boxes appear

It reloads itself after an app update; if it was opened before the update, reload it once.

### I forgot the login

On the phone: *Network and login*, enter a user name and a new password and tap **Save login** (an empty password resets
it to `admin` / `admin`; it does not remove the login). The USB tools can't help here: since 0.7.7 they need the
current login too (`tools\Set-Camera-Login.cmd` asks for it; `tools\set-camera-config.ps1` takes `-User` / `-Password`
or the environment variables `W10M_USER` / `W10M_PASSWORD`).

### The browser or a tool asks for a login over USB

Expected since 0.7.7: `http://127.0.0.1:8020/...` needs the same login as Wi-Fi, because any program or web page on the
PC the phone is plugged into can reach the USB port. Changes also need the header `X-Requested-With: W10MDashcam` and
`127.0.0.1` or `localhost` as the address; the web page and the tools send both. See [[Settings Reference]].

### Can't delete a saved clip from the web page

Since 0.8 saved clips are protected from the network by default: deleting a saved clip, **Unlock**, *Delete all* with
*saved clips too*, and changing the saved clips' space are refused, and the page shows why. Switch on **Delete saved
clips from the web page** under *Network and login* on the phone, or delete them on the phone. Loop recordings can
always be deleted from the page.

### The web page won't change the login

Since 0.8 the web page needs the *Current password* as well, and a new password needs 8-64 characters. A shorter
password set before 0.8 keeps working until you change it. Forgot the current one? See *I forgot the login* above.

### "Too many wrong logins - try again in 30 seconds"

5 wrong logins from one address within a minute lock that address out for 30 seconds (the live view gets 401 in that
time, even with the right login). Wait 30 seconds and sign in with the right login.

### VLC/NVR disconnects after 30 s without playing

A live-view connection that has not started playing is closed when it sends no complete request for 30 seconds, so it
doesn't hold one of the 8 places. Connect again and start playing; a playing stream is not affected.

### The web page says "Busy, try again"

More than 16 connections to port 5001 at once. Close other tabs or tools polling the phone.

### A download or a paused recording stops

The phone cuts off a download or playback that takes nothing for 30 seconds, so a paused player does not hold the
file. Start it again.

### /status has no GPS position

Since 0.8 `/status` leaves out latitude, longitude, accuracy and heading (speed and fix stay): it is for monitoring
tools. The web page (`/camera/state`) still has the position.

### Format SD did not open the right settings page

Open *Settings > System > Storage* yourself, tap the SD card and choose *Format SD card*. Recording stays on the phone's
storage until you return to the app.

### The install fails with a dependency or framework error

Add all three files from the zip's `Dependencies` folder together with the app package: `Microsoft.NET.Native.Framework.1.7.appx`,
`Microsoft.NET.Native.Runtime.1.7.appx` and `Microsoft.VCLibs.ARM.14.00.appx` (see [[Installation]]). Also check the
phone is in Developer mode and the package version is newer than the installed one.

### The app doesn't open after the phone restarted

Rarely, Windows 10 Mobile loses an app's registration. Install the same package again through Device Portal
([[Installation]]): settings and recordings are kept.

### It can't do something you expected

Some things Windows 10 Mobile doesn't allow at all (recording in the background, starting at boot, reading the
temperature): see [[Limitations]].

### Something else

The log is at `http://PHONE-IP:5001/log` (switch on *Log and stats pages*), or under *Details and log* on the phone;
`/stats` shows graphs of the last 12 hours. It notes every file started and finished,
dropped frames, storage decisions, impacts and errors.
