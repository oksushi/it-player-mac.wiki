Make a bass, lead or drum without loading a recording. The synthesizer is modelled on the Minimoog Model D: three oscillators and noise feed one filter, and two contours shape the filter and the loudness. When you like the sound, the app turns it into ordinary samples in your song.

## Make a bass instrument

1. Save your work and press **Command-N**. Press **F12**, move down to **Control** and press **Return** to switch the song from **Samples** to **Instruments**.
2. Press **F4**, then **Option-Y** to open the synthesizer. Press **Down** to choose **Rubber Bass**.
3. Hold **Z** or **Q** to hear it. `[` and `]` change the octave.
4. Press **Tab** to enter the settings. Press **Down** until you reach **Filter cutoff**, then press **Shift-Right** twice. The cutoff goes from 22 to 38. Play a note again and the bass is brighter.

![The synthesizer with Rubber Bass selected. Filter cutoff is highlighted at 38, and a yellow line in the waveform marks where the sound starts to loop.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/synth.png)

*The waveform shows the last note you played. A held note repeats the part after the yellow line.*

5. Press **Option-Y** again to make the instrument.

![Instrument 01 Rubber Bass. The status line says it was made from samples 01 to 06, and the note map shows sample 04 around C-5.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/synth-instrument.png)

The instrument uses six samples, one for each octave from C-2 to C-7. Press **F2** to [write a part with it](https://github.com/oksushi/it-player-mac/wiki/Writing-your-first-song), and **Command-S** to save the song. **Command-Z** removes the instrument and its samples together.

**Using samples directly?** If **Control** is set to **Samples**, **Option-Y** makes a single C-5 sample instead. It sounds best near that note.

## Choose a starting point

**Up** and **Down** change the preset while no setting is highlighted. Changing the preset replaces your edits, so make the instrument first if you want to keep a sound.

| Preset | Try it for |
| --- | --- |
| Three Saw Bass | A thick bass with slowly drifting oscillators |
| Rubber Bass | A plucked bass with a strong filter sweep |
| Singing Lead | A bright melody line |
| Fifths Lead | A lead that plays a fifth above each note as well |
| Soft Brass | Slower notes that open up as they start |
| Whistle | A pure tone made by the filter itself |
| Kick / Noise Snare | Drums that fade on their own. Start near C-5 and move from there. |

## Shape the sound

Click a setting or press **Tab**, then move with **Up** and **Down**. **Left** and **Right** change a value by 1, or by 8 with **Shift**. You can also type a number and press **Return**. **Esc** leaves the settings, and **Esc** again closes the synthesizer.

| To get | Change |
| --- | --- |
| A brighter or darker sound | **Filter cutoff** |
| A sharper, more vocal tone | **Emphasis**. Near 100 the filter starts to whistle. |
| More movement at the start of a note | **Contour amount**, with the **Attack**, **Decay** and **Sustain** below it |
| A thicker sound | **Cents** on oscillators 2 and 3. A few cents either way is enough. |
| A lower or higher oscillator | **Range**. 32' is the lowest and 2' the highest. |
| A slow swell or a short pluck | **Loudness attack**, **Decay** and **Sustain** |
| A note that rings after you let go | **Release** set to **As the decay** |
| A drum that drops in pitch | **Pitch sweep** above zero |

## Good to know

- **Synthesizer settings aren't saved with the song.** The finished samples are. To change a sound later, make it again and replace the old one.
- Each instrument needs six empty sample slots and one free instrument. A song has room for 99 samples.
- Sounds with long, slow drift make larger files. Allow roughly 0.3 to 2 MB for each instrument.
- Within an octave, higher notes run through their attack and decay a little faster than lower ones, as with any sample.
- In the lowest octave, detuned oscillators can drift a little faster than the **Cents** setting suggests.

Component values come from Moog's service manual, but this is a software model with its own presets and control ranges. The project has no connection with Moog.

[Shape the instrument further →](https://github.com/oksushi/it-player-mac/wiki/Samples-and-instruments)
