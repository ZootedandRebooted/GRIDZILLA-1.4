# Install GRIDZILLA 1.4 R3 on Akai MPC Sample

**[Download GRIDZILLA 1.4 R3 (ZIP)](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip)** · [SHA-256 checksum](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) · [Verification results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-Verification.json)

**Approve setup once.** After a successful installation, leave the SD card inserted and power on. GRIDZILLA starts without a computer or another button press. The launcher requires **MPC Sample firmware 1.4.0.8 (`d87ac8c12e9`)**.

> [!IMPORTANT]
> Back up your SD card and leave at least **1 GiB free**. Use a spare card for your first install. If another app uses `autorun.sh`, decide whether to keep it on a separate card or [back it up](#hands-free-startup) before continuing.

## Verify the download

1. Save [the ZIP](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip) and [its checksum file](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) in the same folder. Keep the public filename `GRIDZILLA-1.4.zip`. Use the checksum published alongside this download. The hands-free installer update has a new ZIP checksum.
2. Open a terminal in that folder and run the check for your system.

| System | Command | Expected result |
| --- | --- | --- |
| macOS | `shasum -a 256 -c GRIDZILLA-1.4-SHA256SUMS.txt` | `GRIDZILLA-1.4.zip: OK` |
| Linux | `sha256sum -c GRIDZILLA-1.4-SHA256SUMS.txt` | `GRIDZILLA-1.4.zip: OK` |
| Windows PowerShell | `(Get-FileHash .\GRIDZILLA-1.4.zip -Algorithm SHA256).Hash` | All 64 characters match the checksum file, ignoring case. |

**R3 SHA-256**

`4e7ccca7ea13cce92fce03aa2a94b8534625b524ed998c0686d1289030191f51`

If verification fails, stop and download both files again. Once the ZIP passes, extract it and open the folder containing `WaveGrid`, `autorun.sh` and `install.sh`. On macOS or Linux, run `sh install.sh --verify` there to check the unpacked files before copying them.

## Hands-free startup

**Already running R3 without a prompt?** You’re all set. This update changes the computer installer and documentation. The app, sounds and startup components are unchanged.

**Seeing a prompt at every boot?** Power down before removing the card. Look for `autorun.sh` at the top level of every attached drive. GRIDZILLA moves its one-time installer into a backup folder after success. A different script in the root can still trigger a prompt.

- If setup is incomplete, check `WaveGrid/STARTUP-INSTALL-RESULT.txt` and resolve any error before retrying. Leave a pending setup or removal tool in place until you know which operation it belongs to.
- If R3 already starts and you want to pause a different root script, extract this ZIP and run `sh install.sh --hands-free "/path/to/mounted/SD"` on macOS or Linux. Replace the example path with the card’s mount point. The tool checks for an existing R3 setup, verifies the backup and moves the script under `WaveGrid/autorun-backup-*`. It prints the folder name. If there’s no success log, use the normal installation procedure.
- For a manual backup, copy the other app’s root `autorun.sh` to a separate folder on your computer, verify the copy, then move the original into a backup folder away from the card root. On Windows, use this manual method.
- The other app’s startup features stay off while its script is parked. To restore them, power down and copy its saved `autorun.sh` back to an empty root location. This may bring back the prompt. Never overwrite another app’s file.

## Upgrading to R3

When upgrading from an older build, the installer keeps earlier runtimes and backs up the previous launcher. Keep the previous release folders, your projects and your samples. Use the [SD-copy installer](#copy-with-macos-or-linux) when possible.

- Keep `WaveGrid/CURRENT` and `WaveGrid/start.sh` together. The existing startup component reads the card ID from `CURRENT`, and the new launcher selects the R3 runtime.
- Leave `WaveGrid/Articulation-Live-1274fb3d-r2` in place. R3 uses the live mixer in that folder.
- If you previously created `WaveGrid/DISABLE_AUTOSTART`, remove that marker when you are ready to enable startup again.

## Install

On the MPC, open **SHIFT + PAD 8 → Dev Enhancements (Beta)**. Enable **Developer Mode** and **Custom Plug-In Support**, accept the prompts and return to the normal screen.

Check for an existing root `autorun.sh` and a `WaveGrid/DISABLE_AUTOSTART` marker. The installer respects that marker. Remove it only when you want startup enabled. Choose **one** of the following ways to prepare the card on your computer.

### Copy with macOS or Linux

From the extracted folder, run `sh install.sh --install "/path/to/mounted/SD"`. Replace the quoted path with the actual mount point of the SD card. Check the destination before continuing. The installer verifies the package and prints the backup location on success.

If another root script is present, the installer stops before changing the card. Use a separate card to keep that app active. To pause its startup and continue, run `sh install.sh --install "/path/to/mounted/SD" --backup-autorun`. The installer saves and verifies the previous script under `WaveGrid/install-backup-*` before placing GRIDZILLA’s one-time installer on the card.

### Copy manually

First [back up any other root script](#hands-free-startup). Copy the entire **WaveGrid** folder and the **autorun.sh** beside it to the top level of the SD card. You should see `WaveGrid` and `autorun.sh` side by side when you open the card. Keep the `Recovery` folder on your computer for removal.

When updating, merge folders so earlier releases and user files stay in place. If the copy dialog offers only to replace the entire `WaveGrid` folder, cancel and use the SD-copy installer or merge the contents carefully.

### Finish on the MPC

1. Safely eject the SD card, insert it into the MPC and accept the one-time **Autorun script** prompt.
2. Wait for installation to finish. The last line of `WaveGrid/STARTUP-INSTALL-RESULT.txt` should begin with `SUCCESS`. If it fails, read the log and resolve the reported problem before retrying.
3. Restart with the card inserted. Leave the stock screen idle for about 20–30 seconds. A successful installation moves `autorun.sh` out of the card root. Leave it off the root for future restarts.

If another drive still offers a script, decline it unless you recognize it and want it to run. See [hands-free startup](#hands-free-startup) for the backup procedure.

## Using Gridzilla

| Open | Control |
| --- | --- |
| Grid | SHIFT + SEQ |
| Mixer and inserts | SHIFT + PAD 5 |
| Henry Skillz effects | Mixer → pad or MASTER → Inserts → empty slot |
| Arranger | SHIFT + PAD 12 |

See the [illustrated Mixer, Arranger and Articulation guide](MIXER-GUIDE.md) and [all nine Henry Skillz effects](README.md#henry-skillz-plugins). Flex Beat remains available on pad inserts.

### Master channel

New projects start with four empty Master insert slots. To add an effect, open **SHIFT + PAD 5 → MASTER → Inserts** and select a slot. Saved projects retain their existing effects. Kits and previously saved sessions may already have a Master chain.

## Optional articulation catalog

R3 includes live articulation preview. The factory presets are supplied separately. If you have an authorized compatible catalog, place its 196 original, unmodified `.articulation` files directly in `WaveGrid/User-Articulations` on the card. The launcher checks the catalog and enables preview only when it matches.

Highlight a preset and play the focused pad to audition it. Click the encoder to apply it or press **Back** to restore the previous articulation.

## Disable or remove automatic startup

**For one stock boot**, take the card out before restarting. To keep automatic startup off with the card inserted, create an empty file named `DISABLE_AUTOSTART` inside `WaveGrid`. Remove that file to enable it again.

**To remove automatic startup**, keep the matching `WaveGrid` folder on the card and follow these steps.

1. From the extracted R3 package, copy `Recovery/autorun.sh` to the top level of the SD card as `autorun.sh`. Only replace a file you know belongs to GRIDZILLA.
2. Insert the card and accept the removal prompt once. Check `WaveGrid/STARTUP-REMOVAL-RESULT.txt` for `SUCCESS`.
3. Restart the MPC. Your GRIDZILLA files, projects and samples stay on the card.

If you already use a developer shell on the MPC, `sh "/media/<card-name>/WaveGrid/Startup/install-startup.sh" --remove` performs the same removal. Substitute your card name. The device script also supports `--verify` and `--install`.

## How startup is installed

R3 keeps the original startup path. The installer places a compiled callback in `/data/gridzilla-startup/1.4-r1` and its configuration in `/var/lib/alsa/conf.d/99-gridzilla-startup.conf`. Leave the `-r1` suffix unchanged. The callback runs during audio initialization. Keep both parts together and use the removal installer above. Deleting only the callback can interfere with audio startup.

The callback waits for the stock project to be ready and stopped, verifies the firmware and runtime, and makes one launch attempt per boot. The stock app stays available if the matching package is missing, disabled or fails verification. The installer backs up recognized startup configurations and refuses unrelated ones. It leaves the firmware image, bootloader and audio settings unchanged.

## Hardware test results

One Akai MPC Sample running firmware **1.4.0.8** was tested with the **909 Crisp** factory kit. The public download includes the same R3 runtime and startup components used on that unit. The kit comes from the MPC.

| Check | Result |
| --- | --- |
| Startup with the SD card inserted | No button presses or Autorun prompt. R3 started at 20 seconds and audio initialized at about 26 seconds. |
| Bank A | All 16 MIDI-triggered sounds matched the assigned drums and returned audio on both USB channels. The player separately confirmed physical pad response and audible sound. |
| Beat playback | A two-bar test with 36 hits, including overlapping notes, played at 100 BPM. The 44.1 kHz stereo USB capture had no clipping or dropped frames. |
| Stability | The same process was running at 14 minutes with zero restarts. The on-device package check passed. |

An earlier session stopped and the stock app could not reopen the display. A separate card startup script had run in that session. After it was backed up and moved out of the card root, the failure did not recur during the test. The cause remains unconfirmed.

The updated computer installer was tested on simulated cards, including fresh installs, upgrades and startup conflicts. The hardware check used an installed R3 system. A clean-card installation and full recovery with this update have not been tested on another MPC.
