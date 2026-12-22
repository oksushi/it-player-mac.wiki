Make a short ascending tune with the sound from *Low Orbit*. You'll write one pattern, then play it twice without copying the notes.

## 1. Borrow the pluck

1. Open [Low Orbit.it](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/examples/Low%20Orbit.it) with **Command-O**, or use the built-in demo. Stop playback with **F8**.
2. Press **F3**. Select `01 Pluck` and press **Option-W** to save a copy as `Pluck.wav`.
3. Save any song changes you want to keep, then choose **File → New Song** (**Command-N**).
4. Press **F3**, select empty slot **01** and drag `Pluck.wav` onto the window. You can also press **Return** in the list and browse to the file. Press **Q** in the sample list to hear it.

Already have a short WAV or AIFF sound? Start at step 3 and use that sound instead.

## 2. Enter four notes

Press **F2** to open the pattern editor. Press **F2** again, enter `16` for the number of rows and press **Return**. Do this on the new pattern. Shortening an existing pattern removes rows beyond the new end.

Start on row **000**, in the first field of **Channel 01**. The header should show **Octave 4** and **Smp 01**. Use `[` and `]` to change the octave if needed.

Press **Option-4**. The editor should now say **Skip 4**. Type **Z**, **C**, **B**, **Q** one at a time, without modifiers.

| Row | Key on a US keyboard | Note |
| --- | --- | --- |
| 000 | Z | C-4 |
| 004 | C | E-4 |
| 008 | B | G-4 |
| 012 | Q | C-5 |

![A 16-row pattern with Skip 4 and four notes on channel 01, each using sample 01.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/phrase.png)

Press **F6** to hear the pattern and **F8** to stop. **Option-1** restores one-row steps. **Command-Z** undoes an edit and **Shift-Command-Z** redoes it.

**When the music is running**, the editor normally follows playback and records notes at the moving cursor. **Control-F** toggles following. When the header says **Not following**, typing still edits the cell at the cursor. Use **F3** to try notes without writing them.

## 3. Play the phrase twice

Press **F11**. The left column is the order number and the right column is the pattern to play there. The new song already has pattern `000` at order `000`.

Move down to order **001**, type `000` and leave the next entry as `---`. Three digits advance the selection automatically. Press **Up** to check your entry.

![The order list points to pattern 000 at both orders 000 and 001. Row 002 shows the end marker. Channel panning is on the right.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/orders.png)

Press **F5**. Watch **Order** change from `000` to `001` while **Pattern** stays at `000`. Editing this pattern changes both passes.

For a different second phrase, enter `001` at order `001` instead. Move back to that order and press **Return** to edit pattern 001. **Shift-F6** plays from the selected order. A `+` adds a skip marker and `-` ends the sequence.

## 4. Name and save your song

- Open **Song Variables** with **F12**. Enter a song name, such as `Four Notes`. Use **Up** and **Down** to choose fields. **Initial tempo** sets the starting tempo and **Initial speed** sets ticks per row.
- To include a note or credits, type them on **Song Message** (**Shift-F9**).
- Press **Command-S** and choose a location for `Four Notes.it`. The asterisk before the filename disappears after a successful save. Use **F10** or **Shift-Command-S** for a separate copy.

The first time you save over an existing file in a session, the app keeps the previous version beside it as `Four Notes.it.bak`. Later saves in that session don't create a series of backups. Keep independent copies of important work.

[Shape the sound with an instrument →](https://github.com/oksushi/it-player-mac/wiki/Samples-and-instruments)
