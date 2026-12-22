A **sample** is recorded audio. An **instrument** decides which sample a key plays, at what pitch, and how its volume, panning or pitch changes while it sounds. A song can use samples directly or use instruments.

## Load and preview a sound

1. Press **F3** for samples or **F4** for instruments. Choose an empty slot on the left. Loading a sound into an occupied slot replaces its contents.
2. Press **Return** in the list. The sample browser accepts WAV, AIFF and ITS files. The instrument browser accepts ITI files.
3. Either browser can also open an `.it` file. Press **Return** on a module to look inside it, then select one sound. This lets you borrow a sound without switching songs.
4. Press **Space** to preview the selection at C-5. If you've just typed a search, pause briefly first. Press **Return** to load or **Esc** to cancel.

![Sample 01 Pluck in Low Orbit, with volume and loop controls above its decaying waveform.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/samples.png)

With the list selected, play the **Z** and **Q** rows to try different pitches. In *Low Orbit*, sample 01 is an 8-bit mono pluck. Its waveform fades to almost nothing in just under a second. **Loop** is off, so holding a key won't sustain it indefinitely.

Press **Tab** to reach the settings. Choose a field with **Up** or **Down**, adjust a number with **Left** or **Right**, and cycle choices with **Return**. **Esc** returns to the list. Edits apply as you make them. **Command-Z** undoes them.

| To do this in Samples | Press |
| --- | --- |
| Save a copy as WAV or ITS | **Option-W** or **Option-O** |
| Reverse the audio or change its level | **Option-G** or **Option-M** |
| Tune up or down an octave | **Option** with `+` or `-` |
| Open the [sample chopper](https://github.com/oksushi/it-player-mac/wiki/Chopping-a-loop) | **Option-K** |
| Open the [synthesizer](https://github.com/oksushi/it-player-mac/wiki/Synthesizing-a-sound), also from Instruments | **Option-Y** |

## Turn a sample into an instrument

Try this on a copy of [Low Orbit](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/examples/Low%20Orbit.it). Use **F10** to save it under another name.

Press **F12** and move to **Control**. This is a setting in the song, separate from the Control key on the Mac.

![Song Variables with Control set to Samples. The counts below show one sample and no instruments.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/variables.png)

Press **Return** to switch from **Samples** to **Instruments**. If prompted to create an instrument for each sample, choose **Y** to keep the existing note numbers connected to their sounds. The header now reads **Ins** where it used to read **Smp**.

Press **F4** and select instrument 01. On the **General** page the note map at bottom right shows the input note, the note played and the sample number. In this example C-5 plays C-5 using sample 01, `Pluck`.

![The General page for instrument 01. Every visible key maps to its own pitch on sample 01 Pluck.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/instrument.png)

From the instrument list, press **Tab** twice to enter the map. Select a row with **Up** or **Down**. **Right** selects the sample number and **Left** selects the output note. **Option-A** assigns the current sample to every key. Use **Esc** to leave the map.

## Make a note fade

Press **F4** again to reach **Volume**. Repeated presses cycle through **General**, **Volume**, **Panning** and **Pitch**. You can also click a tab.

1. From the list, press **Tab** twice to focus the graph. If **Volume envelope** is off, press **Space** to turn it on.
2. Select a point with **Left** or **Right**. **Return** adds a point after it. Drag the new point downward to reduce the volume, or use **Up** and **Down**.
3. Move the point earlier or later with **Shift-Left** or **Shift-Right**. Lower the last point to zero for a fade. **Backspace** removes a point.
4. Press **Esc** and try a note from the instrument list. For a short sound like *Pluck*, move the points closer to the start if the sample ends before you hear the fade.

![The volume envelope is on. Four points form a fade, with the selected point at tick 59 and value 36.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/envelope.png)

Use **Option-O** in the instrument list to save an `.iti` file, or **Command-S** to keep the instrument in your song.

[Chop a loop into playable samples →](https://github.com/oksushi/it-player-mac/wiki/Chopping-a-loop) · [Synthesize a sound →](https://github.com/oksushi/it-player-mac/wiki/Synthesizing-a-sound)
