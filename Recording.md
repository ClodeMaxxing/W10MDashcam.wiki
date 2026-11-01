# Recording

## Files

- **Quality:** 4K (3840 × 2160) at 30 fps, 24 Mbps by default (*Video* section). About **155 MB a minute, 9.3 GB an
  hour**. Lower settings record longer; 1080p is enough for an overview but not for number plates at a distance.
- **Length:** a new file every **1, 3 (default), 5 or 10 minutes** (*Recording options*). Files are cut at keyframes
  with no gap between them.
- **Names:** date and time of the start, for example `2026-10-31_14-05-00.mp4`.
- **Format:** fragmented MP4 (H.264 video, AAC sound if the microphone is on, plus a subtitle track). Data is written
  every 2 seconds, so a file cut short by a crash, a removed card or a flat battery still plays up to that point.
- **Sound** is off by default (*Video > Microphone audio*). Check your local rules before recording conversations.

## Loop recording

When the space for loop recording is full, the **oldest** files are deleted to make room. Only files named like the
app's own recordings are ever counted or deleted, so a folder that also holds other videos is safe. How much space the
loop gets is explained in [[Storage and SD Cards]].

## Saved clips

A saved clip is never deleted by loop recording. It lives in the `Saved` folder next to the recordings.

| How | What is kept |
|---|---|
| **SAVE CLIP** on the phone or the web page | The file being recorded (it ends at once; a new one starts with no gap), the file before it, and by default the next file too |
| The phone's **camera button** (full press) | The same, with a buzz |
| **Crash detection** | The same, always including the next file |
| **Keep** in the web page's list | That one recording |

A chime and **CLIP SAVED ✓** confirm a save; the web page tags saved clips with the reason (`button`, `impact 2.4 g`,
`kept from the list`...). **Unlock** gives a saved clip back to loop recording. From the web page, Unlock and deleting
saved clips only work with *Delete saved clips from the web page* switched on (*Network and login* on the phone, off by
default); Keep always works.

*Save clip also keeps the next file* (*Recording options*) decides whether a button press keeps the following file
too. If Windows is still holding a just-finished file (for example the media indexer), the clip shows as `saving`
and is moved to Saved as soon as it is free, even after an app restart.

## Crash detection

The accelerometer watches for a jolt above the chosen level, after taking gravity out:

| Setting | Saves at | Good for |
|---|---|---|
| Low | 2.5 g | Real collisions only |
| **Medium** (default) | 1.6 g | Collisions and hard knocks |
| High | 1.0 g | Also potholes and kerbs: expect extra clips |
| Off | | |

Taps on the screen within 2 seconds don't count (that is you handling the phone), and after an impact it waits 30
seconds before saving again. *Recording options* shows the live G-sensor reading and the last impact, so you can see what
your road surface does before choosing.

## Time, speed and position (captions)

Every recording has a **subtitle track**, one line per second:

```
2026-10-31  14:05:12   47 mph   IMPACT 2.1 g
47.61234 N  122.33456 W   heading NW
```

- **VLC:** *Subtitle > Sub Track > Track 1*. Most players that read MP4 subtitles show it too.
- **Captions** in the web page's list downloads it as an `.srt` file: save it next to the video with the same name and
  most players pick it up by themselves.
- Speed is in km/h or mph (automatic by region, or choose under *Speed in*). Without a GPS fix the line shows the time only.
- GPS needs **Location** on in the phone's settings, and the app allowed to use it (*Settings > Privacy > Location*).
- Turn the track off with *Time, speed and position in recordings* (from the next file).

## Recording and live view

*Start/Stop recording* and *Start/Stop streaming* (live view) at the top of the phone screen are separate: the camera
runs while either is on. Both stop by themselves when the power has been gone for a while (see [[First Drive]]). *Record when the app opens* is remembered; so is *Live stream when the app opens*
(*Network and login*).
