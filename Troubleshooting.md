Start with [Low Orbit.it](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/examples/Low%20Orbit.it). Open it with **Command-O**, then press **F5**. If you hear three parts and see moving meters, try the checks below for the song you're working on.

## The app won't open

The [0.4.0 download](https://github.com/oksushi/it-player-mac/releases/tag/v0.4.0) is for Apple silicon Macs running macOS 11 or later. Check **Apple menu → About This Mac** for the chip and macOS version.

The app is signed locally and isn't notarized. If macOS says it can't verify the developer, first check where you obtained the app. For a download you trust, see [Apple's instructions for Open Anyway](https://support.apple.com/en-us/102445). On recent systems this option appears in **System Settings → Privacy & Security** after an open attempt. Stop if macOS reports malware or damage.

## My keys do something unexpected

- **Brightness or volume changes.** Hold **fn**, click a function label at the bottom of the tracker, or use the **View** and **Playback** menus.
- **Space enters another note.** You're in the editor. Press **F8** to stop and **Command-Z** to undo the entry. **Command-1** returns to Playing.
- **The cursor keeps moving.** Press **Control-F** in the editor to turn off following. If the cursor skips several rows after each note, use **Option-1**.
- **F7 always starts in the same place.** Use **Control-F7** once at the marked row to clear the mark. The marked row number is yellow.

## One part or the whole song is silent

1. Press **Command-1** and check for **Solo** or **Muted**. Press **S** on the soloed channel to restore the mix. Press **M** on an individually muted channel to bring it back.
2. If **F6** works but **F5** plays the wrong music, check **F11**. A pattern must appear before the first `---` in the order list to play as part of the song. This also applies to [chopped loops](https://github.com/oksushi/it-player-mac/wiki/Chopping-a-loop) and exports.
3. Press **F3** and try the sample with **Q** in the list. In an instrument song, check the **F4** note map. An instrument assigned to a MIDI channel expects an external sound source.
4. If the app reports a problem opening the audio output, check the output device in macOS **Sound** settings and retry playback.

The mixer plays only the left side of a stereo sample. A sound recorded entirely on the right can be silent. Both sides are retained when the song is saved.

## A song won't load or shows a warning

The app reads classic Impulse Tracker modules with an `IMPM` header. It doesn't load Scream Tracker 3 (`.s3m`) or FastTracker 2 (`.xm`) songs. The file limit is **64 MiB** and the decoded sample limit is **128 MiB**. If a cloud file stalls, press **Esc**, download the file in Finder and open the local copy.

| Message or symptom | What to do |
| --- | --- |
| Invalid loop adjusted or compressed offsets rebuilt | The repair happened in memory. Listen to the affected samples and use **F10** to save a separate copy. |
| Partial recovery or unsupported encoding | Some samples are silent. Look for an intact copy of the original module. |
| OpenMPT extras ignored | Saving omits those extensions. Keep the original and save under a different filename. |
| F9 opens the wrong folder | Check the [library preference](https://github.com/oksushi/it-player-mac/wiki/Playing-music#make-f9-open-your-library) and restart the app. |

## Recover a previous save

If you've just made a mistake, try **Command-Z** first. To recover the version from before this session's first overwrite, look beside the song for a file such as `Four Notes.it.bak`. Duplicate it in Finder, rename the duplicate to `Four Notes recovered.it` and open that copy. Check the music before replacing anything.

## Report a problem

[Report a bug](https://github.com/oksushi/it-player-mac/issues/new/choose) with your app version, macOS version, Mac chip, the keys you pressed and what happened. A screenshot of the status line or a small example made with the demo is helpful. Remove personal paths and private music before sharing. Use [private reporting](https://github.com/oksushi/it-player-mac/blob/main/SECURITY.md) for security concerns.
