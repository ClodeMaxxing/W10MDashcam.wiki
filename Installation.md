# Installation

> **Compatibility:** tested only on the **Lumia 950** with Windows 10 Mobile 1709, OS build **10.0.15254.603**
> (*Settings > System > About*). Other phones may work but are untested; see [[Home]].

The app is not in a store: it is installed ("sideloaded") from a PC through the phone's **Device Portal**, a web page
the phone serves in developer mode. You only need a browser on the PC.

## 1. Download

From the project's **Releases** page, download `W10MDashcam_<version>_ARM.zip` and unzip it. It holds:

| File | What it is |
|---|---|
| `W10MDashcam_<version>_ARM.appx` | The app |
| `Dependencies\Microsoft.NET.Native.Framework.1.7.appx` | Required: .NET Native framework 1.7 (ARM) |
| `Dependencies\Microsoft.NET.Native.Runtime.1.7.appx` | Required: .NET Native runtime 1.7 (ARM) |
| `Dependencies\Microsoft.VCLibs.ARM.14.00.appx` | Required: Visual C++ runtime 14.00 (ARM), for the native encoder sink |
| `W10MDashcam_<version>_ARM.cer` | The test certificate the app is signed with |
| `INSTALL.txt`, `SHA256SUMS.txt` | These steps, and checksums to verify the download |

## 2. Prepare the phone

1. **Settings > Update & security > For developers**: choose **Developer mode**.
2. On the same page switch on **Device discovery** and **Device Portal**. Note the address it shows
   (for example `https://192.168.0.121`).

## 3. Install

1. On a PC on the same Wi-Fi, open that address in a browser. Accept the certificate warning, and pair with the PIN the
   phone shows (**Pair** on the phone).
2. Go to **Apps > Install app**. Choose the app's `.appx` under *App package*, then under *Dependency* add **all three**
   files from the `Dependencies` folder (`Microsoft.NET.Native.Framework.1.7.appx`,
   `Microsoft.NET.Native.Runtime.1.7.appx`, `Microsoft.VCLibs.ARM.14.00.appx`), and press **Go**. It takes a minute or
   two. Without them the install stops with a missing framework/dependency error (unless another app already installed
   them).
3. Open **W10MDashcam** on the phone. Allow the **camera**, **microphone** and **location** when asked (location is for
   the GPS captions; you can say no).

## 4. First settings

- **The app only records at first.** The web page, the log and stats pages and the live view are off. To watch and
  download recordings from another device, switch on **Web page** under *Network and login* on the phone.
- **Change the login.** A fresh install uses `admin` / `admin` for the web page and live view, and shows a warning until
  you change it: *Network and login* on the phone or on the web page.
- **Choose where recordings go** under *Storage* (Automatic is the default: the SD card if there is one).
- Give the phone a **fixed IP address** in your router (a DHCP reservation), so the web page is always at the same address.

## Updating

Install the newer package the same way. Settings, the login and recordings are kept. The web page reloads itself when it
notices the new version.

## Removing

Hold the app in the app list > **Uninstall**. Recordings in the app's own storage are deleted with it; recordings on the
SD card (`W10MDashcam` folder) stay.
