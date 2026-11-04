# Screens and Status

The phone screen and the web page are one design since 0.9.5 (black with green accents, the version at the top right):
the same status card, bar buttons and drawers in the same order, arranged for a dashcam, recording first and streaming
folded away. Tap a drawer head to open or close it. Explanations sit behind small ⓘ icons: tap them (phone) or hover/tap
them (web page). The web page adds a *Log in* button and the recordings list; its own *Web page* switch is locked.

## Top of the phone screen

- **The status card**, with the app name as its top band. Its header row is the **recording button**: a tall bar with a
  green edge light while recording, a red light that pulses, **RECORDING** with the elapsed time / **START RECORDING** /
  **RECORDING STOPPED** (or **HEAT PROTECTION** in red) and the format pill (`4K30`; `SAFE` in safe mode). The tiles and
  notices follow (below).
- **The recording card**: the red *RECORDING IS NOT WORKING* and orange *POWER LOST* banners when they apply, the big
  **SAVE CLIP** button, and one summary line, for example `SD card · 3.9 GB free · keeps ~22 min · writing 2.6 MB/s`.
- **Preview**, **Screensaver** and **Flashlight** bar buttons.
- The drawers: **Recording options**, **Storage**, **Video**, **Camera**, **Streaming**, **Power**, **Network and
  login**, **Viewer setup**, **Details and log**.

## The status card

| Item | Meaning |
|---|---|
| The recording button | `RECORDING 2:31`, `START RECORDING`, `RECORDING STOPPED` (halted by a storage problem) or `HEAT PROTECTION` (red); the format pill is lit while the camera runs |
| BATTERY | Charge and state; red when it is falling |
| WI-FI | Signal bars |
| TEMP | `Healthy`; `Paused` (amber) when charging pauses on a good charger, `Hot` (red) after 20 s of it, `Protect` while heat protection is on, `HOT, no protection` with the Heat protection switch off |
| CPU PHONE / CPU APP | Processor use of the whole phone and of the app |
| MEMORY | The app's memory use |
| SPEED | GPS speed; `N/A` without a fix, `GPS off` when switched off |
| STORAGE | How much footage the loop keeps (`~2.1 h`); the bar is the space recordings use. Amber below 30 min, `STOPPED` in red if recording stopped by itself |
| POWER | Watts into the battery while charging (a minus sign: it is draining), or the draw on battery |

The live view's own numbers (fps, Mbps, viewers) sit at the top of the **Streaming** drawer.

**Notices** under the tiles: the default login is still in use, recording to the phone's internal storage (an SD card is
recommended), the charger can't keep up (the battery drains while charging), heat. **Return to normal mode** appears in
safe mode.

**Banners** in the recording card, which also lift the screensaver: red *RECORDING IS NOT WORKING* (a storage problem,
with *Resume recording*) and orange *POWER LOST* (the countdown before recording stops, with *Keep recording*).

## Preview, Screensaver, Flashlight

Three full-width bar buttons with a short edge light that is green while on, and the state on the right.

- **Preview** shows the camera picture, to aim the camera. While the camera runs with the screensaver on it shows it for
  60 s (*ON · 20 s* counts down; the camera restarts briefly to start and stop the preview, which also starts a new
  file) and the screensaver comes back; otherwise the picture stays until the button is pressed again. Lit, the button
  ends any picture. With *Preview on always* set (Power) the bar reads *ON · ALWAYS* and there is no countdown.
- **Screensaver** (on by default) blacks the screen out while the camera runs: an OLED screen uses almost no power for
  black, and the preview would double the app's processor use. Tap the black screen to read the status for 15 seconds.
  A recording problem lifts it by itself. Preview and Screensaver exclude each other.
- **Flashlight** (the camera LED) works whenever the camera is open, recording or not, and switches itself off after 30 s
  because the LED heats the phone. With the camera idle the preview is started quietly to carry the LED and ended with
  it. Locked by heat protection.

![The web page (0.9.5): the status card with the recording button, the tiles, the recording card and the bars](images/web-status-0.9.5.jpg)

## Drawers

![The Camera tiles and the Power drawer on the web page (0.9.5)](images/web-camera-power-0.9.5.jpg)

![The Streaming drawer on the web page (0.9.5)](images/web-streaming-0.9.5.jpg)

| Drawer | What is in it |
|---|---|
| **Recording options** | Record when the app opens, stop when the power is lost, file length, crash detection with the live G-sensor reading, keep the next file, GPS, speed units, captions (pickers and rows) |
| **Storage** | Where recordings go and their space, Delete all, Format SD (phone), the recordings list (web page). See [[Storage and SD Cards]] |
| **Video** | Resolution and frame rate, bitrate and keyframe interval as picker tiles; high bandwidth (above 24 Mbps); microphone |
| **Camera** | Automatic focus, exposure and white balance; *Image stabilization* (on by default); *Focus once and lock* (an on/off row); the Focus, Exposure and White balance tiles with an Auto / Manual segment, the value and a slider |
| **Streaming** (closed by default; its head shows the live state) | The live view's FPS / MBPS / VIEWERS tiles, the **Live view (RTSP)** bar button, the **RTSP LIVE VIEW** and **WEB UI** groups (a Wi-Fi and a USB row each with the full address; the RTSP rows read *live view off* until live view is on; USB green once a PC has connected, amber *cable?* on external power, grey *no USB*), *Live stream when the app opens*. See [[Live View]] |
| **Power** | *Heat protection* (on by default; asks before it goes off) and *Preview on always* |
| **Network and login** | *Web page*, *Log and stats pages* and *Delete saved clips from the web page* switches with the page addresses, the live-view address, RTP over UDP, snapshots, the login |
| **Viewer setup** | The live-view addresses with the login, and notes for an NVR, VLC, OBS and ffplay |
| **Details and log** | Technical status and the app's log |

## Heat protection and safe mode

- **Heat protection** (red `HEAT PROTECTION`): the phone is hot. Video drops to 1080p at 6 Mbps, the screensaver is
  forced on, the preview and stabilization off, and the flashlight is locked. Your settings come back after it has
  charged normally for a while. Often the real cause is a charger that can't keep up (a PC USB port, a small car
  adapter), which drains and heats the battery. The **Heat protection** switch under Power (on by default) turns the
  intervention off: the app asks first, and a hot phone then gets a distinct **HOT, no protection** warning (badge,
  Power alert, web page, log, chime) and nothing else.
  Switching it off while protection is running puts your own settings back at once (one stream restart).
- **Safe mode** (`SAFE` on the format pill): after a crash or two camera stalls the app uses a slower recording engine,
  limited to 1080p. **Return to normal mode** on the phone or on the web page, or reopen the app.

## Preview and screensaver: one rule set

The same rules run in W10MSecurityCam, W10MDashcam and W10MWebCam (`MainPage.Display.cs`, kept in step by Sync-Core):

| Control | Where | Default | What it does |
|---|---|---|---|
| **Preview** bar | Main screen | Off | The picture: 60 s while the camera runs behind the screensaver, otherwise until pressed again. Lit, it ends any picture. |
| **Screensaver** bar | Main screen | On | Black overlay, brightness 0, and the preview stopped while the camera runs. Tap the black screen to read the status for 15 s. Excludes Preview. |
| **Preview on always** | Power | Off | The preview stays alive under the overlay, so a tap shows the picture at once; the Preview bar reads *ON · ALWAYS*. Costs CPU and heat; heat protection switches it off until charging resumes. |

**Adjusting** (switching *Automatic* off, moving a slider, *Focus once*, or a tap on the dark preview area) does the same
as a Preview press. The preview can only start or stop while no recording runs, so while the camera runs each change
costs one camera restart and a new file (automatic ones at most once a minute, presses always). A preview that disagrees
with the screensaver is fixed with one restart within a second, so the screen is never black with the preview still
running unless *Preview on always* says so.
