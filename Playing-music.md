A module (`.it` file) contains the sounds and the instructions for playing them. You can listen to the whole piece or isolate one channel and follow its notes.

## Find a song

Press **Command-O** to choose a file in Finder, or drop an `.it` file onto the window. Press **F5** to play. Only open modules you trust. The [native playback engine](https://github.com/oksushi/it-player-mac/blob/main/SECURITY.md) runs with your user permissions.

For a folder of songs, drop the folder onto the window or press **F9** for **Load Module**.

![The module browser has Low Orbit.it selected after typing low. The Find field is at the bottom left.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/browser.png)

- Type the first few letters of a filename. Here, `low` selects `Low Orbit.it`. Pause briefly before starting a different search.
- Use **Up** and **Down** to select an entry. **Return** or a double-click opens the selected folder or loads the chosen song.
- **Backspace** goes to the parent folder. **Esc** closes the browser or cancels a load.

The next time you launch the app, it reopens the last song if the file is still available.

## Hear one part

On the **Playing** screen (**Command-1**), use the arrows or click a channel to select it. **Page Up** and **Page Down** move 16 channels at a time. The top panel shows the sounding notes and levels. The lower panel scrolls the notes past a fixed playhead.

![Channel 02 is selected and marked Solo. The other channels show Muted.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/solo.png)

Try this with [Low Orbit](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/examples/Low%20Orbit.it). All three parts use the same sample, `Pluck`. Select **02** and press **S** to hear the low part alone. Select **03** and press **S** to switch to the higher answering part. Press **S** again on that channel to restore the previous mix.

**M** or a double-click on a channel toggles mute. A mute changes the song and will be saved with it. Solo is temporary. Both affect [audio exports](https://github.com/oksushi/it-player-mac/wiki/Export-and-MIDI).

## Follow the notes

Press **G** while listening to open the pattern at the current row and selected channel. To study a row, stop with **F8**. Use the arrow keys to move around. The note keys **write** into the pattern.

![Pattern 000 of Low Orbit. Row 016 shows G-5 on channel 01 and G-3 on channel 02. Channel 03 plays G-6 at row 018.](https://raw.githubusercontent.com/wiki/oksushi/it-player-mac/images/pattern.png)

Read down for time and across for parts that play together. In channel 01 at row `016`, `G-5 01 42 ...` means play G in octave 5, using sample 01 at volume 42, with no effect command. Dots mean an empty field. A previous sound can keep ringing through an empty row.

- A **row** is one step in time. A **pattern** groups rows into a passage.
- An **order** is a position in the song's playlist. Several orders can point to the same pattern.
- **F6** plays the current pattern. **F7** starts at the cursor or a saved play mark. **F5** returns to Playing. To restart from the beginning during playback, use **Control-F5**.
- On Playing, `+` and `-` move between orders while the song runs.

## Make F9 open your library

By default, F9 looks beside the current song. To choose a permanent starting folder, open **Go → Go to Folder** in Finder and enter `~/Library/Application Support/IT Player for Mac/`. Create the folder if necessary.

Save a plain-text file called `module-folder` there, without a `.txt` extension. Put the full path to your music folder on one line, such as `/Users/Shared/Modules`. Use a path starting with `/`. Restart the app and press **F9**.

If the folder is unavailable, the app tries the song's folder and then your home folder. For cloud libraries, download the songs to your Mac before opening them.

[Write your first song →](https://github.com/oksushi/it-player-mac/wiki/Writing-your-first-song)
