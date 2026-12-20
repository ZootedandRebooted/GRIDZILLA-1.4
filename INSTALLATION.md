# Install GRIDZILLA 1.4 R3 on Akai MPC Sample

**[Download GRIDZILLA 1.4 R3 (ZIP)](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip)** · [SHA-256 checksum](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) · [Verification results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-Verification.json)

R3 is the GRIDZILLA package revision. The [R3 release notes](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest) describe the changes. The launcher requires **MPC Sample firmware 1.4.0.8 (`d87ac8c12e9`)**.

> [!IMPORTANT]
> Back up your SD card and leave at least **1 GiB free**. Use a spare card first. Fresh installs, upgrades and rollbacks passed in temporary folders. R3 still needs boot, playback and recovery testing on a physical MPC.

## Verify the download

1. Save [the ZIP](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip) and [its checksum file](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) in the same folder. Keep the public filename `GRIDZILLA-1.4.zip`. The guide inside the ZIP calls this same build `GRIDZILLA-1.4-r3.zip`.
2. Open a terminal in that folder and run the check for your system.

| System | Command | Expected result |
| --- | --- | --- |
| macOS | `shasum -a 256 -c GRIDZILLA-1.4-SHA256SUMS.txt` | `GRIDZILLA-1.4.zip: OK` |
| Linux | `sha256sum -c GRIDZILLA-1.4-SHA256SUMS.txt` | `GRIDZILLA-1.4.zip: OK` |
| Windows PowerShell | `(Get-FileHash .\GRIDZILLA-1.4.zip -Algorithm SHA256).Hash` | All 64 characters match the checksum file, ignoring case. |

**R3 SHA-256**

`1c5813c6ff9411de4e5c17f255bbe19d3eb9ab0134c4b04abd26649ca5dbbf60`

If verification fails, stop and download both files again. Once the ZIP passes, extract it and open the folder containing `WaveGrid`, `autorun.sh` and `install.sh`. On macOS or Linux, run `sh install.sh --verify` there to check the unpacked files before copying them.

## Upgrading to R3

The installer adds the revised runtime in a separate folder and backs up the earlier launcher. Keep the previous release folders, your projects and your samples. Use the [SD-copy installer](#copy-with-macos-or-linux) when possible.

- Keep `WaveGrid/CURRENT` and `WaveGrid/start.sh` together. The existing startup component reads the card ID from `CURRENT`, and the new launcher selects the R3 runtime.
- Leave `WaveGrid/Articulation-Live-1274fb3d-r2` in place. R3 uses the live mixer in that folder.
- If you previously created `WaveGrid/DISABLE_AUTOSTART`, remove that marker when you are ready to enable startup again.

## Install

On the MPC, open **SHIFT + PAD 8 → Dev Enhancements (Beta)**. Enable **Developer Mode** and **Custom Plug-In Support**, accept the prompts and return to the normal screen.

Check the top level of the card for an existing `autorun.sh`. If it belongs to another app, stop before overwriting it. Choose **one** of the following ways to prepare the card on your computer.

### Copy with macOS or Linux

From the extracted folder, run `sh install.sh --install "/path/to/mounted/SD"`. Replace the quoted path with the actual mount point of the SD card. Check the destination before continuing. The installer verifies the package and prints the backup location on success.

### Copy manually

Copy the entire **WaveGrid** folder and the **autorun.sh** beside it to the top level of the SD card. You should see `WaveGrid` and `autorun.sh` side by side when you open the card. Keep the `Recovery` folder on your computer for removal.

When updating, merge folders so earlier releases and user files stay in place. If the copy dialog offers only to replace the entire `WaveGrid` folder, cancel and use the SD-copy installer or merge the contents carefully.

### Finish on the MPC

1. Safely eject the SD card, insert it into the MPC and accept the one-time **Autorun script** prompt.
2. Wait for installation to finish. The last line of `WaveGrid/STARTUP-INSTALL-RESULT.txt` should begin with `SUCCESS`. If it fails, read the log and resolve the reported problem before retrying.
3. Restart with the card inserted. Leave the stock screen idle for about 20–30 seconds. A successful installation moves `autorun.sh` out of the card root. Leave it off the root for future restarts.

## Using Gridzilla

| Open | Control |
| --- | --- |
| Grid | SHIFT + SEQ |
| Mixer and inserts | SHIFT + PAD 5 |
| Henry Skillz effects | Mixer → pad or MASTER → Inserts → empty slot |
| Arranger | SHIFT + PAD 12 |

See the [illustrated Mixer, Arranger and Articulation guide](MIXER-GUIDE.md) and [all nine Henry Skillz effects](README.md#henry-skillz-plugins). Flex Beat remains available on pad inserts.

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
