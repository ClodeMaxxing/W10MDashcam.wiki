# Storage and SD Cards

![Recording options and Storage on the web page](images/web-storage.png)

## Where recordings go

*Storage > Save recordings to*:

| Choice | Where | When the card is missing or full |
|---|---|---|
| **Automatic** (default) | The SD card's `W10MDashcam` folder if there is a card, otherwise the phone's storage | Records to the phone's storage; looks at the card again after 10 minutes |
| **Phone storage** | The app's own folder in the phone's internal storage | |
| **SD card** | The SD card's `W10MDashcam` folder | Recording **stops with a warning** (you chose the card on purpose) |
| **Chosen folder** | Any folder you pick with *Choose folder...* (phone) | Stops with a warning |

Inside the place, loop recordings are at the top level and saved clips in `Saved`.

**Avoid folders inside Videos, Pictures or Music.** Windows indexes those folders, and the indexer reading every new
4K file slowed the phone so much that thousands of frames were lost. The app's own folders and the SD card's
`W10MDashcam` folder are not indexed.

While recording to the phone's **internal storage**, an amber notice under the status says so: it is small, and
shared with Windows and your apps.

## How much space is used

*Space for loop recording* and *Space for saved clips* are both **Automatic** by default. The app adds up the free
space and its own recordings, then:

- keeps a **reserve** of 5% free (256 MB to 1 GB) so the phone never fills up,
- gives **saved clips** about a fifth (1 to 8 GB; less on very small storage),
- gives **loop recording** the rest.

So a 4 GB card and a 128 GB card both work without changing anything. You can choose fixed sizes instead; *All free
space* lets the loop use everything but the reserve. When saved clips fill their space you get a warning, unless
*Replace the oldest saved clips when full* is on.

The top of *Storage* shows the details, and the **STORAGE** tile in the status shows **how much footage the loop
keeps** at the current quality (for example `~2.1 h`), measured from the files actually written. It turns amber below
30 minutes.

## Choosing an SD card

| Loop history at 4K / 24 Mbps | Space needed | Card |
|---|---|---|
| 30 minutes | ~5 GB | 8 GB |
| 2 hours | ~19 GB | **32 GB** |
| 4 hours | ~37 GB | **64 GB** |
| 8 hours | ~75 GB | 128 GB |

24 Mbps is only 3 MB/s, so any **Class 10 / U1** card keeps up. Cards written all day wear out: a **high endurance**
card lasts much longer. The Lumia 950 takes microSDXC cards (in theory up to 2 TB).

## Delete all

*Storage > Delete all...* deletes every loop recording, and with **Also delete the saved clips** (phone) or **saved
clips too** (web page) the saved clips as well. The phone asks first; the web page asks you to type `DELETE`. The file
being recorded ends first and recording carries on in a new file. Only the app's own files are deleted.

On the web page, *saved clips too* (and the saved-clip space settings) only work with *Delete saved clips from the web
page* switched on (*Network and login* on the phone, off by default); otherwise the page says so and deletes nothing.

## Formatting the SD card

Apps can't format a card on Windows 10 Mobile. **Format SD...** (phone, *Storage*) does the next best thing:

1. Recording moves to the phone's storage, so the card is not in use.
2. The phone's **Storage** settings open: tap the SD card, then **Format SD card**.
3. Come back to W10MDashcam: it uses the card again.

Formatting erases everything on the card. It can't be started from the web page.

## When recording stops by itself

If the storage needs you, the app stops recording instead of carrying on badly: the phone screen lights up with a red
**RECORDING IS NOT WORKING** banner, the reason and a **Resume recording** button, the phone buzzes and plays a tone,
and the web page shows the same. It stays until you resume.

| Reason | What to do |
|---|---|
| *The storage cannot keep up: N frames were dropped in the last minute* (90 or more) | Record somewhere else (not a Videos/Pictures folder), try another card, or lower the bitrate. Heat can cause it too |
| *The storage is full and only saved clips are left* | Delete some saved clips, or turn on *Replace the oldest saved clips when full* |
| *The storage is full - other files use the space* | Free some space, or choose another place |
| *The SD card is not available* | Insert the card, or choose Automatic or Phone storage |
| The same error six times in a row | Read the message; check the card |

Fewer dropped frames (10 to 89 in a minute) show a yellow warning but keep recording.
