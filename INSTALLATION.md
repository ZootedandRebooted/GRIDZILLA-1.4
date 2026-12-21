# Install GRIDZILLA 1.4 R3 on Akai MPC Sample

**[Download GRIDZILLA 1.4 R3 (ZIP)](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip)** · [SHA-256 checksum](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) · [Verification results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-Verification.json)

**Required firmware** · MPC Sample **1.4.0.8** (`d87ac8c12e9`)

> [!IMPORTANT]
> This update requires a trusted Mac or Linux computer and an existing, verified SSH connection to the MPC for installation and removal. **Decline any SD Autorun prompt.** Once installed, GRIDZILLA starts hands-free with the prepared card.

The computer installer and new startup sequence have passed [simulated tests](#hardware-test-results). They still need a complete hardware test. Save your work, back up your projects and use a spare card for the first install.

## Security and row selection update

The filename is unchanged. [Check the SHA-256](#verify-the-download) to identify this update, then repeat both setup steps.

This update addresses two issues reported by Daybreak on the previous ZIP.

- **Saved projects** · GRIDZILLA maps recognized older effect names to verified runtime copies. Unrecognized SD plug-ins will not load. Check the inserts before saving over an older project.
- **Henry Skillz presets** · Use regular folders for presets. GRIDZILLA refuses symbolic links when reading or saving presets.

[Select All in Row](#select-all-in-row) now keeps each hit outlined as the cursor moves, including the last note in a bar. Changes in velocity or length no longer hide the outline.

## Before you start

- Use a trusted macOS or Linux computer with OpenSSH, tar and a SHA-256 utility. This update has no Windows-native or SD-only activation method.
- You need an SSH host alias for the MPC with key-based administrator access as `root`. Verify the MPC host key independently before setup. The installer requires an existing trusted key, never accepts a new key and does not configure SSH. Without this connection, keep your current installation. Stop if the host key changes.
- Enable **Developer Mode** and **Custom Plug-In Support** under **SHIFT + PAD 8 → Dev Enhancements (Beta)** on the MPC. These settings alone do not establish an SSH connection.
- Leave at least **1 GiB** free on the SD card. Use letters, digits, spaces, dots, underscores or hyphens in its name. Keep the card root clear of `autorun.sh`. The app also uses internal device storage and temporary space during installation.

## Verify the download

Download `GRIDZILLA-1.4.zip` and the matching [checksum file](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) into the same folder. The ZIP contains the compiled app, five required scripts, all 30 sound banks, guides and notices. GitHub’s automatic source archives do not include the app.

Open a terminal in the download folder. Run the command for your computer.

| System | Command |
| --- | --- |
| macOS | `shasum -a 256 -c GRIDZILLA-1.4-SHA256SUMS.txt` |
| Linux | `sha256sum -c GRIDZILLA-1.4-SHA256SUMS.txt` |

Continue only if the result is `GRIDZILLA-1.4.zip: OK`. Obtain both files from a trusted release. The ZIP has a checksum and no vendor signature.

**SHA-256 for this update**

`42af40f2e508320734d63613e6d3b0c7b0ff9ca024b2d6c6199ab134815c834d`

## Upgrading to R3

Already using R3? This security and Grid update uses the same filename. Download this update and follow **both steps** below. The installer reuses verified banks on an existing card and leaves earlier card files alone. The new startup ignores old card launchers. It checks the installed startup files and stops on unknown or modified versions.

If a card contains another app’s `autorun.sh`, leave it intact and use a separate card. If `WaveGrid/DISABLE_AUTOSTART` exists, startup has been deliberately disabled. Remove that marker only when you intend to turn startup back on.

## Install

### 1. Prepare the SD card on the computer

1. Save your work and turn the MPC off before removing the card. Disconnect other removable drives from the MPC.
2. Extract the ZIP **on the computer**. Open a terminal in the extracted `GRIDZILLA-1.4` folder containing `install.sh`, `Setup` and `WaveGrid`. Keep the installer and Setup folder on your computer for later removal.
3. Run `sh install.sh --verify`. Wait for verification of setup, runtime and all 30 banks.
4. Mount the card on the computer. Run `sh install.sh --install "/Volumes/MPC SAMPLE"`, replacing the quoted path with the card’s absolute mount path. On Linux, an example is `"/media/yourname/MPC SAMPLE"`. Confirm the destination before running the command.
5. Wait for **Card data verified**, then safely eject the card. **Keep it out of the MPC until activation is confirmed.** The installer writes banks and two markers. Never copy the entire package or any Autorun script to the card.

### 2. Activate once from the computer

Start the MPC **without the card**, wait for the stock application and stop playback. Keep power connected. In the same computer terminal, replace `mpc-test` with your verified MPC SSH alias in all three commands.

| Step | Command | Expected result |
| --- | --- | --- |
| Check compatibility | `sh install.sh --check-device mpc-test` | Device and setup files verified. Startup may still be inactive. |
| Activate | `sh install.sh --activate mpc-test` | GRIDZILLA 1.4 R3 startup installed. |
| Confirm | `sh install.sh --check-device mpc-test` | Matching R3 startup is installed. |

If any check fails, keep the card out and resolve the reported issue first. An unknown configuration is preserved. Do not bypass the host key or checksum checks. The installer does not restart the device.

## Hands-free startup

Once activation is confirmed, power off, insert the prepared SD card and power on. The display can briefly go dark after the MPC logo. Wait for the GRIDZILLA artwork and editor. Later starts need only the prepared card. If the MPC offers an Autorun script, decline it and check attached drives.

The computer sends verified setup files over the authenticated connection. The MPC verifies the transfer, installs the runtime in internal storage and checks private copies in RAM before launch. The same checks apply when a card mounts late. The card holds bank data and user files.

If the stock editor stays open, confirm that the card is inserted, enabled and has no root Autorun file. Check the card name and run the device check again with the card out. Leave unfamiliar startup files intact.

## Using GRIDZILLA

| Open | Control |
| --- | --- |
| Grid | SHIFT + SEQ |
| 1/16 Note Repeat | In Grid, hold NOTE REPEAT and press B2, the middle button under the screen. |
| Mixer and inserts | SHIFT + PAD 5 |
| Henry Skillz effects | Mixer → pad or MASTER → Inserts → empty slot |
| Arranger | SHIFT + PAD 12 |

See the [illustrated Mixer, Arranger and Articulation guide](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/MIXER-GUIDE.md) and [all nine Henry Skillz effects](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/README.md#henry-skillz-plugins). Flex Beat remains available on pad inserts.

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

## Optional articulation catalog

R3 includes live articulation preview. The factory presets are supplied separately. If you have an authorized compatible catalog, place its 196 original, unmodified `.articulation` files directly in `WaveGrid/User-Articulations` on the card. The launcher checks the catalog and enables preview only when it matches.

Highlight a preset and play the focused pad to audition it. Click the encoder to apply it or press **Back** to restore the previous articulation.

## Disable or remove automatic startup

**For one stock boot**, power down and remove the SD card. To leave the card inserted with startup off, place an empty `DISABLE_AUTOSTART` file inside `WaveGrid`. Remove the marker to resume hands-free startup.

**To remove the startup integration**, start the MPC without the card. From this update’s verified folder on the computer, run `sh install.sh --remove mpc-test` using your verified SSH alias. Wait for confirmation and restart. This removes the activation configuration for this update. It leaves inactive program files, projects, samples and card data in place. An older installation does not reactivate automatically.

## How startup is installed

The compiled callback lives in `/data/gridzilla-startup/1.4-r1`. The runtime is stored under `/data/gridzilla-startup`. The activation file is `/var/lib/alsa/conf.d/99-gridzilla-startup.conf`. Use the removal command above. Deleting the callback while its configuration is active can interrupt audio startup.

## Hardware test results

**This computer-assisted package** passed local checks using simulated cards, SSH transport, firmware, services and app launch. A full hardware installation, recovery, saved FX recall and playback test of this combined update are still pending. The fixes passed local tests for 60 recognized plug-in names, 44 rejected paths and 56 preset slots. The updated ZIP has not been rescanned by Daybreak.

**Mixer and Grid tests on one MPC Sample running 1.4.0.8**

- Moving the physical fader changed the selected pad level and kept Mixer open. A single MIDI hit on B01 measured −11.997 dBFS and displayed **−12.0 dBFS**.
- In a fast wheel test, Grid displayed all 107 accepted cursor steps across both directions. Fast wheel movements can be combined between frames.
- **Select All in Row** closed Tools and kept all 68 B01 notes selected across eight bars. On bar 1, all five hits had complete outlines, including the last note after the cursor moved away. The test made no edits. Reopening Tools and pressing **Back** also preserved the selection. The five edit operations were tested in simulation.

**Earlier component tests on the same MPC**

- In Grid, B2 selected 1/16 while Note Repeat was held. The Grid view stayed open.
- After reopening a project with the recognized default chain, all four Master slots were empty. The saved project file was unchanged.
- On an earlier hands-free boot, GRIDZILLA artwork appeared at about 16.6 seconds and audio initialized at 19.7 seconds. Timing varies.
- All 16 Bank A sounds in the factory 909 Crisp kit responded over MIDI. The player confirmed physical pad response and audible output. These checks predate the new installer.
