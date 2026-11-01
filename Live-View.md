# Live View

Off by default. Recording does not need it, but the camera can also be watched live over Wi-Fi or USB, inherited from W10MSecurityCam.
Everything about it sits in the **Streaming** drawer (under Camera, closed by default; its head shows the live state):
the live view's FPS / MBPS / VIEWERS tiles, the **Live view (RTSP)** bar button that starts and stops it (*ON · 1 VIEWER*
while someone watches), the **RTSP LIVE VIEW** and **WEB UI** groups with a Wi-Fi and a USB row each and the full
address (the RTSP rows read *live view off* until it is on; USB is green once a PC has connected over the cable, amber
*cable?* on external power before that, grey *no USB*), and *Live stream when the app opens*, which starts it with the
app. Recording and live view share one camera and one encoder, so watching costs almost nothing extra.

| Where | Address |
|---|---|
| Wi-Fi | `rtsp://USER:PASSWORD@PHONE-IP:8554/live` |
| USB (on the PC the phone is plugged into) | `rtsp://USER:PASSWORD@127.0.0.1:8020/live` (the login is needed here too) |

The Streaming drawer and **Viewer setup** show them with your phone's address filled in, with notes for an NVR, VLC, OBS
and ffplay.

- **VLC:** *Media > Open Network Stream*, paste the address.
- **ffplay:** `ffplay -rtsp_transport tcp rtsp://USER:PASSWORD@PHONE-IP:8554/live`
- Video is H.264, sound (if the microphone is on) AAC, both over the RTSP connection (TCP). *Allow RTP over UDP* is
  off because TCP is more reliable on Wi-Fi.
- Bitrates above 24 Mbps (*High bandwidth*) need 5 GHz Wi-Fi or the USB cable.
- The status shows the number of viewers and, while someone watches, the latency inside the phone (about 110 ms at 4K).
- With live view off, the stream address answers "service unavailable" and viewers are disconnected.
- The RTSP ports take 8 connections at once, the last one only from the PC over USB. A connection that has not
  started playing is closed when it sends no complete request for 30 seconds.
- After 5 wrong logins from one address within a minute, that address is refused for 30 seconds. The phone renews the
  login challenge every 5 minutes; VLC and NVRs take the new one by themselves.
