Press **F1** for help with the current screen and **Esc** to dismiss it. On a Mac, **Alt** in the help window means **Option** (⌥). Hold **fn** if a function key changes the volume or brightness.

## Switch screens

The **View** menu and **Command-1** through **Command-8** switch screens without starting playback. The function keys also have shortcuts specific to each screen.

| Screen | Mac shortcut | Tracker key |
| --- | --- | --- |
| [Playing](https://github.com/oksushi/it-player-mac/wiki/Playing-music) | **Command-1** | **F5** also starts the song when stopped |
| [Pattern](https://github.com/oksushi/it-player-mac/wiki/Writing-your-first-song) | **Command-2** | **F2** opens the editor. Press again to set the length. |
| [Samples](https://github.com/oksushi/it-player-mac/wiki/Samples-and-instruments) | **Command-3** | **F3** |
| [Instruments](https://github.com/oksushi/it-player-mac/wiki/Samples-and-instruments) | **Command-4** | **F4** opens the list. Press again to cycle pages. |
| [Orders and Channels](https://github.com/oksushi/it-player-mac/wiki/Writing-your-first-song) | **Command-5** | **F11** opens the order list. Press again to switch pan and volume. |
| Song Variables | **Command-6** | **F12** |
| Song Message | **Command-7** | **Shift-F9** |
| [MIDI and Ableton Live](https://github.com/oksushi/it-player-mac/wiki/Export-and-MIDI) | **Command-8** | **Shift-F1** |

## Playback

| Keys | Action |
| --- | --- |
| **F5** / **Control-F5** | Play the song or return to Playing / restart from the beginning |
| **F6** / **Control-F6** | Play the current pattern from its start / from the cursor row |
| **Shift-F6** | Play the song from the selected order |
| **F7** / **Control-F7** | Play from the mark or cursor / set a mark or clear it at the same row |
| **F8** | Stop |
| **Option-F9** / **Option-F10** | Mute / solo the current channel |
| **M** / **S** / **G** on Playing | Mute / solo / go to the current pattern and row |

**Space changes with the screen.** It plays or stops on Playing, repeats an entry in the pattern editor, previews the selected slice in the chopper and mutes a channel in the channel settings.

## Enter notes

The piano keys use physical key positions. The letters below show a US keyboard at the default octave of 4. The black keys sit on the row above each group.

| Notes | C | C♯ | D | D♯ | E | F | F♯ | G | G♯ | A | A♯ | B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Octave 4 | Z | S | X | D | C | V | G | B | H | N | J | M |
| Octave 5 | Q | 2 | W | 3 | E | R | 5 | T | 6 | Y | 7 | U |

- `[` and `]` change octave. **Option-0** through **Option-9** set how many rows to move after an entry.
- **Tab** moves to the next channel. **Left** and **Right** move between fields. **Return** picks up values from the current cell for subsequent notes.
- In the note field, **1** cuts the note, the **backtick** releases it and `~` fades it. **4** auditions a note and **8** auditions the row.
- The period key (`.`) clears the current entry. **Backspace** pulls the rows below up one place in this channel. **Shift-Backspace** inserts a row.
- **Control-F** toggles cursor following. **Option-T** changes channel width.

![F1 help over the pattern editor, listing note entry, selection and block shortcuts.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/help.png)

## Edit blocks

Drag across a rectangle of notes, hold **Shift** and use the arrows, or mark opposite corners with **Option-B** and **Option-E**. **Command-A** marks the whole pattern.

| Keys | What happens to the block |
| --- | --- |
| **Command-C** / **Command-X** | Copy / cut |
| **Command-V** or **Option-O** | Overwrite the destination, including blank cells in the copy |
| **Option-P** | Insert and shift existing rows down. Material pushed past the end is lost. |
| **Option-M** | Fill only empty cells. Press twice to fill empty fields in occupied cells too. |
| **Option-Q** / **Option-A** | Transpose up / down a semitone. Add **Shift** for an octave. |
| **Option-U** | Unmark the selection |

**Option-K** in the editor slides volumes across a marked block. To [chop a sample](https://github.com/oksushi/it-player-mac/wiki/Chopping-a-loop), switch to **F3** first. **Option-Y** on **F3** or **F4** opens the [synthesizer](https://github.com/oksushi/it-player-mac/wiki/Synthesizing-a-sound).

## Files and history

| Keys | Action |
| --- | --- |
| **Command-N** | New song |
| **Command-O** / **F9** | Open in Finder / browse modules in the tracker |
| **Command-S** | Save |
| **Shift-Command-S** or **F10** | Save As |
| **Command-Z** / **Shift-Command-Z** | Undo / redo |
| **Command-E** / **Shift-Command-E** | Export for Ableton Live / export WAV |

[Back to the guide](https://github.com/oksushi/it-player-mac/wiki)
