# Screens and Status

The phone screen and the web page share one look (black with green accents, the version at the top right) and the
same sections. Tap a section header to fold or open it. Explanations sit behind small ⓘ icons: tap them (phone) or
hover/tap them (web page).

## Top of the phone screen

- **Start/Stop recording** and **Start/Stop streaming** (live view): separate, the camera runs while either is on.
- **Show camera picture (60 s)** right below them, to aim the camera.
- The **recording card**: the REC dot and timer (with the speed while moving), the big **SAVE CLIP** button, and one
  summary line, for example `Phone storage · 3.9 GB free · keeps ~22 min`.
- The **status card** and any notices, then **Black out the screen now**.

## The status card

| Item | Meaning |
|---|---|
| Dot and state | `RECORDING`, `REC + LIVE`, `LIVE ONLY`, `STOPPED`, or `HEAT PROTECTION` (red) |
| Pills | Resolution (`4K30`; `SAFE` in safe mode), uptime (web page), viewers (with the stream latency while someone watches) |
| fps / Mbps | The camera's frame rate and bitrate right now |
| BATTERY | Charge and state; red when it is falling |
| WI-FI | Signal bars |
| TEMP | `Healthy`; `Paused` (amber) when charging pauses on a good charger, `Hot` (red) after 20 s of it, `Protect` while heat protection is on |
| CPU PHONE / CPU APP | Processor use of the whole phone and of the app |
| MEMORY | The app's memory use |
| SPEED | GPS speed; `N/A` without a fix, `GPS off` when switched off |
| STORAGE | How much footage the loop keeps (`~2.1 h`); the bar is the space recordings use. Amber below 30 min, `STOPPED` in red if recording stopped by itself |
| POWER | Watts into the battery while charging (a minus sign: it is draining), or the draw on battery |

**Notices** under the card: the default login is still in use, recording to the phone's internal storage (an SD card is
recommended), the charger can't keep up (the battery drains while charging), heat.

**Banners** in the recording card, which also lift the black screen: red *RECORDING IS NOT WORKING* (a storage
problem, with *Resume recording*) and orange *POWER LOST* (the countdown before recording stops, with *Keep recording*).

![Video and Camera sections on the web page](images/web-video-camera.png)

## Sections

| Section | What is in it |
|---|---|
| **Recording** (web page) | The recording card, Start/Stop recording, *Record when the app opens* |
| **Recording options** | File length, crash detection with the live G-sensor reading, keep the next file, GPS, speed units, captions |
| **Storage** | Where recordings go and their space, Delete all, Format SD (phone), the recordings list (web page). See [[Storage and SD Cards]] |
| **Video** | Resolution and frame rate, bitrate, high bandwidth (above 24 Mbps), keyframe interval, microphone |
| **Camera** | Automatic focus, exposure and white balance, or each one by hand; *Focus once and lock*; flashlight |
| **Power** | Black screen while the camera runs; power-saving camera features (stabilization off, focus held once settled) |
| **Network and login** | *Web page*, *Log and stats pages* and *Delete saved clips from the web page* switches with the page addresses, the live-view address, *Live stream when the app opens*, RTP over UDP, snapshots, the login |
| **Details and log** | Technical status and the app's log |

## The black screen

While the camera runs the screen is black with the preview off: an OLED screen uses almost no power for black, and the
preview would double the app's processor use. **Tap** the black screen to read the status for 15 seconds.
**Show camera picture** shows the picture for 60 seconds, to aim the camera; the camera restarts briefly to start and
stop the preview (this also starts a new recording file). A recording problem lifts the black screen by itself.

## Heat protection and safe mode

- **Heat protection** (red `HEAT PROTECTION`): the phone is hot. Video drops to 1080p at 6 Mbps, the power-saving
  options are forced on and the flashlight is locked. Your settings come back after it has charged normally for a while.
  Often the real cause is a charger that can't keep up (a PC USB port, a small car adapter), which drains and heats the
  battery.
- **Safe mode** (`SAFE` on the resolution pill): after a crash or two camera stalls the app uses a slower recording
  engine, limited to 1080p. **Return to normal mode** on the phone or on the web page, or reopen the app.

## Preview and black screen: one rule set

The same rules run in W10MSecurityCam, W10MDashcam and W10MWebCam (`MainPage.Display.cs`, kept in step by Sync-Core):

| Switch | Where | Default | What it does |
|---|---|---|---|
| **Preview on the phone** | Camera | Off | The picture while stopped, and while streaming unless the screen is blacked out. |
| **Black screen while streaming** | Power | On | Black overlay, brightness 0, and the preview stopped. Tap the black screen to read the status for 15 s. |
| **Keep the preview running behind the black screen** | Power | Off | The preview stays alive under the overlay, so a tap shows the picture at once. Costs CPU and heat (about twice the app's CPU); heat protection switches it off until charging resumes. |

**Adjusting** (switching *Automatic* off, moving a slider, *Focus once*, *Show camera picture (60 s)*, or a tap on the dark
preview area) lifts the black screen and shows the picture until 60 s after the last touch. The preview can only start or
stop while no recording runs, so while streaming each change costs one stream restart (automatic ones at most once a
minute, button presses always). A preview that disagrees with the black screen is fixed with one restart within a second,
so the screen is never black with the preview still running unless the override above says so. The manual focus,
exposure and white balance sliders are always on screen, greyed while automatic.
