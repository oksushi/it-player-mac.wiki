Choose **Export WAV** for a finished recording, **Export for Ableton Live** for separate tracks, or the **Impulse Tracker** MIDI port to play one app from the other.

## Export one WAV

1. Press **F5** to check the song from the beginning. **F6** can play a pattern that isn't in the song, so check the **F11** order list if something is missing.
2. Restore any parts you want to hear. Both mute and solo affect the audio export.
3. Choose **File → Export WAV…** (**Shift-Command-E**), enter a filename and save. Finder reveals the finished file.

The renderer writes 44.1 kHz, 16-bit stereo audio with a two-second fade at the end. To keep editing your notes and samples, save the `.it` song separately with **Command-S**.

## Move a song into Ableton Live

Press **Command-E** and select the parent folder. Click **Export Here**. The app creates a new folder such as `Low Orbit for Live`. Repeating the export creates a numbered folder.

| File or folder | How to use it |
| --- | --- |
| `Read me.txt` | Start here. Set the Live Set to the tempo in this file before importing. |
| `Stems/` | Put each channel WAV on its own audio track, starting at **1.1.1**. Turn **Warp** off on each clip. |
| `Full mix.wav` | Compare this with the combined stems. Mute the reference when listening to the stems. |
| `Notes.mid` | Import the notes if you want to change pitches or replace sounds. The tracks are grouped by instrument or sample. |
| `Samples/` | Load the matching WAV into a sampler such as Simpler. Tracker C-5 corresponds to MIDI note 60. |

For *Low Orbit*, expect **three channel stems** and **one sample**. The three parts all use Pluck. The export measures timing from rendered beats, so `Read me.txt` gives **120.10 BPM** even though the tracker shows **120**.

Slides, vibrato and other tracker effects are audible in the WAVs. MIDI carries the notes without those effects. If the song changes tempo, the notes stay aligned with the rendered audio and may move off Live's grid.

## Connect via MIDI

Open **MIDI and Ableton Live** with **Shift-F1** or **Command-8**. Leave the app running so its **Impulse Tracker** port is available. Select a setting with **Up** or **Down** and press **Return** to cycle choices.

![MIDI and Ableton Live with Notes to MIDI set to All channels and Send clock on. MIDI keyboard in and Follow start/stop are off.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/midi.png)

*This setup sends both notes and tempo from the tracker to Live. Start with just the options you need.*

| What you want | In IT Player for Mac | In Live |
| --- | --- | --- |
| Play a Live instrument from the tracker | Set **Notes to MIDI** to **All channels**. | Enable **Track** on the **Impulse Tracker** input. Choose it on a MIDI track with an instrument and enable monitoring. |
| Send only selected instruments | Set **Notes to MIDI** to **MIDI instruments**. Assign each one a **MIDI channel** on the **F4 → General** page. These instruments are silent in the tracker. | Receive the corresponding MIDI channel on each track. |
| Let Live follow the tracker's tempo | Turn **Send clock** on. Start playback in the tracker. | Enable **Sync** on the input and **Ext** on Live's transport. |
| Record notes from Live | Turn **MIDI keyboard in** on. Select the sound, then open **F2** at the target channel. | Enable **Track** on the output and send a MIDI track to **Impulse Tracker**. |
| Start and stop the tracker from Live | Turn **MIDI keyboard in** and **Follow start/stop** on. The tracker keeps its own tempo. | Turn **Ext** off and enable **Sync** on the output. |

For a connected MIDI keyboard, turn on **MIDI keyboard in**. Stay on **F3** to audition or **F2** to enter notes. Incoming velocity sets the note volume.

Use one clock source. Leave Sync off in the opposite direction to avoid a feedback loop. The tracker sends clock but doesn't follow incoming tempo. See Ableton's [MIDI settings](https://help.ableton.com/hc/en-us/articles/209774205-Live-s-MIDI-Settings) and [external sync guide](https://help.ableton.com/hc/en-us/articles/209071149-Synchronizing-Live-via-MIDI).

The project tests MIDI messages and the exported files. The [0.4.0 release notes](https://github.com/oksushi/it-player-mac/releases/tag/v0.4.0) flag that the export still needs verification inside Live.

[Keyboard shortcuts →](https://github.com/oksushi/it-player-mac/wiki/Keyboard-shortcuts)
