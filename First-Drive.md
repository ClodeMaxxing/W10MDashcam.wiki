# First Drive

## Mounting

- Mount the phone **sideways (landscape)**, camera facing the road, as high and central as you can without blocking
  your view. Clean the glass where the lens looks through.
- To aim it, tap **Show camera picture (60 s)**, right under *Start recording / Start streaming*: the picture shows
  until 60 seconds after your last touch, then the screen goes black again by itself.
- Keep it **plugged in**. 4K recording uses several watts: a weak car adapter (or a PC USB port) can't keep up and the
  battery falls even while "charging". Use a good 12 V adapter (2 A or more). The **POWER** tile shows the real balance:
  a minus sign means the battery is draining.
- Keep the phone **out of direct sun** where possible. Heat is the main risk (see *Heat* below).

## Every drive

1. **Open the app.** Windows 10 Mobile cannot start an app when the phone powers up or is plugged in, so this is the
   one thing to do each time. With *Record when the app opens* on (the default) it starts recording at once.
2. **The screen goes black.** That is the power-saving black screen: the camera keeps recording. Tap it to see the
   status for 15 seconds.
3. **Leave the app open.** Locking the phone, taking a call or switching apps makes Windows take the camera away;
   recording continues when you come back to the app (see [[Limitations]]).

## While driving

- **Something happened?** Press the phone's **camera button** (a full press) or **SAVE CLIP**. The phone buzzes and
  chimes; the moments before and after are kept in the *Saved* folder.
- **A hard knock** (crash, pothole on *high* sensitivity) saves a clip by itself.
- If recording ever stops by itself, the screen lights up with a red **RECORDING IS NOT WORKING** banner and the phone
  buzzes: see [[Troubleshooting]].

## After the drive

- At home on the same Wi-Fi, switch on **Web page** (*Network and login* on the phone; it is off on a fresh install),
  open `http://PHONE-IP:5001/camera` on any browser, sign in, and open **Storage** to play or download recordings. See [[Web Page and Downloads]].
- **When you switch the car off**, the screen lights up with an orange **POWER LOST** countdown. After 60 seconds
  recording and live view stop so the battery is not run flat; if the power comes back first (a stop-start engine, a
  loose plug) nothing happens. Tap **KEEP RECORDING** to record on battery this once (for example parked with someone
  in the car). Recording starts again by itself when the power returns while the app is open, or when you open it on
  the next drive. The delay (30 s to 5 min) or *Never* is under *Recording options > Stop when the power is lost*.

## Heat

Windows 10 Mobile gives apps no temperature. The app watches the charging state instead: if charging pauses on a good
charger, the phone is hot. **Heat protection** then lowers the video to 1080p, forces the power-saving options on and
shows a red warning; your settings come back once it has charged normally for a while. If Windows itself closes the app
because of heat, it reopens in heat protection next time.

The most common cause is not the sun but the **charger**: when the supply can't keep up (a PC USB port, a small car
adapter), the phone also draws on its battery, the battery heats up, and Windows pauses charging. The warnings mention
it. Use a 2 A or better adapter and a short, decent cable.

## Good to know

- One drive hour at 4K is about **9.3 GB**. The **STORAGE** tile shows how much footage the loop keeps
  (for example `~2.1 h`). See [[Storage and SD Cards]].
- The clock and date in the recordings come from the phone: make sure its time is set automatically.
