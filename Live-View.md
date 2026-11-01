# Live View

Off by default. Recording does not need it, but the camera can also be watched live over Wi-Fi or USB, inherited from W10MSecurityCam.
Start it with **Start streaming** (phone) or *Video > Start live view* (web page); *Live stream when the app opens*
(*Network and login*) starts it with the app. Recording and live view share one camera and one encoder, so watching
costs almost nothing extra.

| Where | Address |
|---|---|
| Wi-Fi | `rtsp://USER:PASSWORD@PHONE-IP:8554/live` |
| USB (on the PC the phone is plugged into) | `rtsp://USER:PASSWORD@127.0.0.1:8020/live` (the login is needed here too) |

*Video > Stream addresses* on the web page shows them with your phone's address filled in.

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
