# GRIDZILLA 1.4

MPC Sample firmware 1.4.0.8. No Terminal, no extra setup apps.

1. Download the official GRIDZILLA ZIP and unzip it.
2. Drag the **autorun.sh**, **GRIDZILLA-Setup**, and **WaveGrid** items to the root of a spare SD card. Keep your previous card and save your projects.
3. Eject the card from your computer. Insert it in your powered-on MPC Sample and press **Yes** at the expected Autorun prompt. Only approve the installer you downloaded from the official GRIDZILLA release.
4. Let setup finish. The installer automatically verifies its files and all 30 sound banks. Power off normally, then turn the MPC back on with the card inserted.

GRIDZILLA will load automatically. SHIFT + SEQ opens Grid.

To return to the stock OS, power off normally, remove the GRIDZILLA card and restart. If setup reports an error, keep the installation result file in GRIDZILLA-Setup and contact support. Do not flash firmware or erase your card.

## Existing installations

Keep your existing working card and use a spare card for this update. The previous computer-assisted release and its [installation and removal guide](INSTALLATION-R3.md) remain available.

## Using GRIDZILLA

| Open | Control |
| --- | --- |
| Grid | SHIFT + SEQ |
| 1/16 Note Repeat | In Grid, hold NOTE REPEAT and press B2, the middle button under the screen. |
| Mixer and inserts | SHIFT + PAD 5 |
| Insert effects | Mixer → pad or MASTER → Inserts → empty slot |
| Arranger | SHIFT + PAD 12 |

See the [illustrated Mixer, Arranger and Articulation guide](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/MIXER-GUIDE.md) and [using insert effects](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/README.md#using-insert-effects). Flex Beat remains available on pad inserts.

### Read the Mixer levels

Open **SHIFT + PAD 5**, select a pad channel and move the physical fader to adjust its level while staying in Mixer. The number beside the fader is the level setting. The number at the bottom of the strip shows the louder of the left and right audio peaks in dBFS. It holds a peak for about 0.6 seconds and returns to **−INF** after silence.

### Scroll through Grid

With playback stopped, turn the wheel in either direction. The red cursor moves one visible step at a time. Very fast turns can combine wheel movements so that the cursor travels fewer steps. The outline follows the current note and clears on empty steps.

### Set the Note Repeat rate

Open Grid with **SHIFT + SEQ**. Hold **NOTE REPEAT** and choose **B1** for 1/8, **B2** for 1/16 or **B3** for 1/32. Look for the highlighted rate above the lanes. B2 keeps you in the same view and B3 selects a rate without erasing a note. The rate buttons also work when Note Repeat is latched. Hold **SHIFT** with Note Repeat for triplets. When Note Repeat is off, the regular Grid shortcuts return.

### Master channel

New projects start with four empty Master inserts. On project load, GRIDZILLA clears a recognized default chain of Trigger FX, Flex Beat Player and Color Compressor. Edited chains are preserved. An exact manual copy of a recognized default can also be cleared.

Open **SHIFT + PAD 5 → MASTER → Inserts** to add an effect. These effects remain available for manual use. Loading alone leaves the saved project file unchanged. Check saved effects, especially older rack presets, before saving over a project. This update registers effects from internal runtime paths and retains the R3 catalog mapping. One experimental development path has been replaced.

## Select All in Row

With playback and recording stopped, choose a pad on the main Grid (**SHIFT + SEQ**). Hold **Shift + Pad Bank**, press **Pad Bank Tools**, then release the buttons.

Turn the wheel one click right from **Select Chord** to **Select All in Row** and press **Apply**. The menu closes. White outlines mark all notes on that pad across the current sequence, including notes in other bars. Turn the wheel to scroll through them. Selecting and scrolling leave the notes unchanged.

### Edit the selection

1. Reopen **Pad Bank Tools**. The first choice is **Velocity**.
2. Turn the wheel to choose an edit and press **Apply** to open the adjustment.
3. Turn the wheel to set the amount. **Apply** commits the change as one undo group and returns you to Grid. **Back** discards the pending amount and returns you to the list.

| Edit | Effect |
| --- | --- |
| Velocity | Raises or lowers the selected notes together within 1–127 |
| Nudge | Moves the notes earlier or later by the displayed number of ticks |
| Length | Adds or removes ticks from each note |
| Transpose MIDI | Changes MIDI note numbers and may move the notes to a different pad |
| Tune Pad (drum pads) | Changes the tuning of the selected notes on the same drum pad, following Scale Lock when enabled |

Press **Back** from the list to return to Grid with the selection intact. To clear the outlines, reopen **Pad Bank Tools**, turn one click left from **Velocity** to **Deselect Row** and press **Apply**. Changing pads or sequences also clears the selection.

If a MIDI transpose moves notes onto a pad with other hits, the selection clears so those hits stay out of the group. Grid rejects ambiguous duplicates, unmapped destinations and moves that would collide with another hit or cross a sequence boundary.

## Articulation gallery

The ZIP contains 196 original GRIDZILLA presets. Open Articulation directly from a pad insert to browse pictures of flams, ghost grooves, ratchets, rolls, swing, pitch moves and odd meters. No extra catalog download is needed. If you already have an authorized compatible factory catalog, the launcher can use its verified files from `WaveGrid/User-Articulations`; factory preset files are not distributed in the ZIP.

Highlight a preset to audition automatically while playback is stopped; while a sequence is playing, the focused pad auditions the highlighted preset in the sequence. Click the encoder to apply it or press **Back** to restore the previous articulation.


## Hands-free startup

After setup finishes and you restart normally, the prepared card loads GRIDZILLA automatically. Remove the card while powered off to return to stock.

## Hardware test results

The December 25 master passed actual spare MPC installation and cold boot. This update passed all 197 selection/render and no-commit tests, 12 targeted startup/corruption simulations, and an isolated native UI and audio test on a physical MPC Sample. Actual analog audio differed between None, ratchet, and pitch presets without committing. Back canceled the preview, encoder click applied the preset, and the applied selection persisted after save/reopen. Native playback audition, all 28 stock Knob FX catalog entries, six GRIDZILLA FX entries and the Flex Beat editor also passed. Existing user projects were preserved.
