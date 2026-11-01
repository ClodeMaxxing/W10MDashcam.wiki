# Web Page and Downloads

First switch on **Web page** under *Network and login* on the phone (it is off on a fresh install). Then any browser on
the same Wi-Fi: **`http://PHONE-IP:5001/camera`** (the phone shows the address there). Sign in with the app's login (`admin` / `admin` until you change it). Over the USB cable on the PC the phone is
plugged into: `http://127.0.0.1:8020/camera`, with the same login (any program or web page on that PC can reach the
USB port, so it is not exempt).

The page shows the same status and settings as the phone, updates every few seconds, and reloads itself when the app
is updated. Folded sections are remembered in that browser.

## The recordings list

Open **Storage**: the list shows the recordings in the current place, newest first.

| Link | What it does |
|---|---|
| The name (date and time) | Plays the recording in the browser (seeking works) |
| **Download** | Saves the `.mp4` |
| **Captions** | Saves the time, speed and position as an `.srt` file: keep it next to the video with the same name |
| **Keep** / **Unlock** | Moves a recording into Saved (never deleted by loop recording) / gives it back |
| **Delete** | Deletes that recording (not the one being recorded) |

Tags under a name: `recording` (being written now: it can be played and downloaded up to the last few seconds),
`saved` or the reason it was saved (`button`, `impact 2.4 g`...), `saving` (waiting for Windows to release it).

**Delete all...** deletes every loop recording, and the saved clips too with *saved clips too* ticked; type `DELETE`
to confirm.

**Saved clips are protected by default.** Deleting a saved clip, **Unlock**, *Delete all* with *saved clips too*, and
changing the saved clips' space or *Replace the oldest saved clips when full* are refused from the web page (and over
`/config`) until you switch on **Delete saved clips from the web page** under *Network and login* on the phone (off by
default, needs the web page on). The page then shows the phone's reason. Loop recordings can always be deleted, and
**Keep** always works.

A download or a recording playing in the browser that takes nothing for 30 seconds (paused, or a dead connection) is
cut off by the phone; start it again if needed.

## Changing the login

*Network and login* on the web page: *Current password*, *User name*, *New password*, *Repeat password*, then
**Change login**. The current password is needed since 0.8, and a new password needs 8-64 characters. The browser asks
you to sign in again afterwards. On the phone (*Network and login*) the current password is not needed, so a forgotten
login can be replaced there.

The list only shows the current place. Recordings left in another place (for example after switching from phone
storage to the SD card) are still there: switch back to see them.

## Downloading a lot

Recordings are large (about 470 MB for 3 minutes of 4K), and Wi-Fi downloads share the phone with the recording. For
many files, plug the phone into a PC and copy them with File Explorer instead:

| Place | Folder on the phone |
|---|---|
| SD card | `SD card\W10MDashcam` (and `Saved`) |
| Chosen folder | The folder you chose |
| Phone storage | The app's own storage is not visible over USB: use the web page, or switch to the SD card |

## Log and stats pages

With **Log and stats pages** on (phone, or *Network and login* on the web page):

- `http://PHONE-IP:5001/log`: the app's log (every file started and finished, storage decisions, impacts, errors).
- `http://PHONE-IP:5001/stats`: graphs of the last 12 hours, sampled every 30 seconds by the app itself: frame rate,
  bitrate, write speed, dropped frames, free storage, speed, battery, power, CPU, memory, Wi-Fi and states (recording,
  live view, charging, heat). It reloads every minute; hover a graph for the values. The history starts when the app
  opens; samples are only taken while the log and stats pages are switched on.

## Using it from scripts

Everything on the page is plain HTTP; reading needs no login (view only), changes and the recordings themselves need the Digest login, over Wi-Fi and USB; see [[Settings Reference]].
