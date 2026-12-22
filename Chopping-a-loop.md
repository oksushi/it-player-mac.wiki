Split a drum recording into individual hits, then let the tracker put them back in rhythm. You can move or replace a single hit once it has its own row.

## Try the example

1. [Download Orbit Break.wav](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/examples/Orbit%20Break.wav), a two-second drum loop synthesized for this guide. If the browser plays it, use **Save As** to keep a local copy.
2. Save your work and press **Command-N**. Press **F3**, select sample **01** and drag the WAV onto the window.
3. Press **Option-K** to find the hits. Press **Right** twice, then **Space** to hear just slice 3.

![Orbit Break in the chopper. Eight markers divide the waveform. The highlighted third slice starts at 0.500 seconds and lasts 0.250 seconds.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/chop.png)

*At sensitivity 5 the example has eight slices. The highlighted slice begins half a second into the recording. Its start time and length appear just below the waveform.*

## Adjust the cuts

Set the detection method **before** fine-tuning individual cuts. Running detection again replaces your hand-placed markers.

| Goal | Action |
| --- | --- |
| Find quieter hits or reduce false cuts | Press `+` for more cuts or `-` for fewer. **Option-H** runs detection again. |
| Divide a steady beat evenly | Press **Option-E**, enter a slice count from 1 to 99 and press **Return**. |
| Hear a slice | Click inside it or use **Left** and **Right**, then press **Space**. |
| Add a cut | Double-click the waveform, or press **Return** to divide the selected slice near its middle. |
| Move a cut | Drag the line, or use **Shift-Left** and **Shift-Right**. Hold **Option** instead of Shift to move one sample at a time. |
| Remove a cut | Select the slice that starts at the cut and press **Backspace**. The first slice always starts at zero. |

**Esc** closes the chopper without applying pending cuts.

## Keep the hits or make a pattern

Choose **one** of these commands. Both create samples, so pressing both makes another set.

- **Option-K** creates the samples alone. Press **Esc** to return to the list.
- **Option-P** creates the samples **and** a pattern. For the example, enter **16** rows and press **Return**. The row count sets the length of the whole loop at the song's current speed and tempo.

![Pattern 001 has eight C-5 notes, two rows apart. Sample numbers run from 02 through 09 and the Order field shows three dashes.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/slice-pattern.png)

Press **F6** to hear the result and **F8** to stop. In a new song the app puts the hits in pattern **001**, on the channel selected in the editor. Each note triggers a different sample. In less regular loops, an `SDx` command delays a hit by a few ticks inside its row.

**Add the pattern to the song.** The `---` in the Order field tells you the pattern has no place in the sequence yet. For this new song, press **F11**, select order **000** and type `001` to replace the empty opening pattern. Press **F5** to hear the song. In an existing song, enter the new pattern number where you want it to play.

![F3 shows the original loop in slot 01 and the new slices in 02 through 09. Slot 04 contains the third hit.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/slices.png)

Press **F3** to inspect the sounds. The original loop stays intact. In a song with instruments enabled, the app also makes a new instrument with one slice per key starting at C-5. Save the song with **Command-S**.

## If a hit is missing

Only one note fits in a channel on each row. If two hits land on the same row, the first wins and the status line reports the omitted hits. Undo the pattern creation with **Command-Z** before making other edits. Try more rows for a longer phrase, or use fewer cuts.

Each slice needs an empty, unnamed sample slot. Instrument mode also needs a free instrument. If you're short of space, try the loop in a new song.

[Export the result →](https://github.com/oksushi/it-player-mac/wiki/Export-and-MIDI)
