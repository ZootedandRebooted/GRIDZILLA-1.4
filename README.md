# GRIDZILLA 1.4 R3 for Akai MPC Sample

Build, play, arrange and mix a full beat on the MPC Sample. GRIDZILLA adds a full-screen Arranger, per-pad effects, live looping and standalone startup from your SD card.

## 🟢 [Download GRIDZILLA 1.4 R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip)

**Firmware 1.4.0.8 (`d87ac8c12e9`)** · **[Installation and recovery](INSTALLATION.md)** · [SHA-256 checksum](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) · [Verification results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-Verification.json)

Choose **GRIDZILLA-1.4.zip** for the compiled app, installer, removal tool and nine Henry Skillz effects.

GitHub’s automatic “Source code” downloads contain only documentation, licenses and images. No application source code is included.

**[Note Repeat in Grid](INSTALLATION.md#set-the-note-repeat-rate)** · Hold **NOTE REPEAT** and press **B2** (middle button) for **1/16**. Grid stays in the same view. B1 selects 1/8 and B3 selects 1/32.

**[Loading screen](INSTALLATION.md#hands-free-startup)** · After the MPC logo, the display briefly goes dark during startup checks. The GRIDZILLA artwork takes over while the workstation loads. Normal Trim controls return when loading finishes.

**[Already on R3?](INSTALLATION.md#upgrading-to-r3)** Download the new ZIP and run the **full install**. Accept Autorun once for this update, wait for `SUCCESS`, then restart with the SD card inserted. Future starts are hands-free. The `--hands-free` option alone won’t update Grid.

**[MPC Sample test results](INSTALLATION.md#hardware-test-results)** · B2 selected 1/16 without switching views. On one hands-free boot, the screen was dark for 6.8 seconds, the display matched the GRIDZILLA artwork at about 16.6 seconds and audio initialized at 19.7 seconds. Timing varies by card and project.

> [!IMPORTANT]
> Back up your SD card, leave at least **1 GiB free** and use a spare card for the first install. The installer was tested on simulated cards. Preserve any other app’s root startup script before installing. Clean-card setup and full recovery with this update remain untested on hardware.

![GRIDZILLA](gridzilla-logo.png)

## What changed in R3

- The rate menu takes priority over Grid shortcuts while Note Repeat is held or latched. The usual editing shortcuts return when you turn it off.
- The loading screen appears earlier to hide the stock waveform during startup. A timeout restores the backlight if startup stalls.
- The installer recognizes the previous public R3 build, checks its files and saves the previous Grid folder before replacing it. The mixer and all 30 instrument banks are unchanged.

Keep the supplied `Articulation-Live-1274fb3d-r2` folder. R3 uses it for Grid and the live mixer.

## Workstation features

| Tool | What you can do |
| --- | --- |
| Pad tracks | Arrange up to 128 individual pad lanes across banks A–H. |
| Grid and Melodic | Edit drum hits and pitched MIDI. Snap notes, copy and paste, undo and redo. |
| Arranger and looping | Build a song from sequences, move sections and loop a passage while you work. |
| Instruments | Browse sound banks and play one-pad chords from triads through 13ths. |
| Mixer and inserts | Adjust faders, mute or solo channels, and add effects to pads or the master. New songs start with four empty Master insert slots. Saved projects keep their effects. |
| FX automation | Record moves live or place Flex Beat on/off points on individual pads. |
| Live articulation | Hear a preset before applying it with a [compatible catalog](INSTALLATION.md#optional-articulation-catalog). |

## New Mixer, Arranger and Articulation Preview

R3 includes live articulation preview. Some labels in these illustrations may differ from the display on your MPC.

| Full-screen Arranger | Mixer |
| --- | --- |
| ![Full-screen Arranger with larger color-coded pad lanes](screens/arranger.png) | ![Mixer with rounded channels, level meters and centered controls](screens/mixer.png) |
| Insert folders | Articulation Preview |
| ![Insert picker with only FX and Articulation](screens/insert-folders.png) | ![Articulation browser with Preview above the right button](screens/articulation-preview.png) |

Use the physical fader to adjust the selected channel. In Articulation, play the focused pad to hear the highlighted preset. Click the encoder to apply it or press **Back** to restore the original. See the [illustrated Mixer and Articulation guide](MIXER-GUIDE.md).

## Gridzilla gallery

Explore the Grid, Arranger, Mixer, insert slots, Melodic editor and instruments.

| Grid | Arranger |
| --- | --- |
| ![Grid](grid.png) | ![Arranger](arranger.png) |
| Mixer | Inserts |
| [View the current full-screen mixer](screens/mixer.png) | ![Inserts](inserts.png) |
| Melodic | Instruments |
| ![Melodic](melodic.png) | ![Instruments](instruments.png) |

## Henry Skillz plugins

Open **SHIFT + PAD 5 → pad or MASTER → Inserts**. Turn the three knobs to edit the displayed controls. The middle soft button changes pages and the right button toggles bypass.

Seven images below are MPC screen captures. Saturator and Bass Focus use rendered previews.

| Heat | Pump | Bus Compressor |
| --- | --- | --- |
| ![HS Heat](hs-heat.png) | ![HS Pump](hs-pump.png) | ![HS Bus Compressor](hs-bus-compressor.png) |
| Channel Strip | Para EQ | Tube Strip |
| ![HS Channel Strip](hs-channel-strip.png) | ![HS Para EQ](hs-para-eq.png) | ![HS Tube Strip](hs-tube-strip.png) |
| Bass Focus | Crush | Saturator |
| ![HS Bass Focus](hs-bass-focus.png) | ![HS Crush](hs-crush.png) | ![HS Saturator](hs-saturator.png) |

Henry Skillz's DSP is credited under its included MIT notice. Roboto Mono notices and license are also included in the download.

## Verification

All 14 shell scripts passed syntax checks and ShellCheck. All 113 internal checksums matched. ClamAV detected no malware in the ZIP or its unpacked files. See [how to verify your download](INSTALLATION.md#verify-the-download) before installation.

[Official GRIDZILLA site](https://zootedandrebooted.github.io/GRIDZILLA/) · [R3 release notes](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest) · [Download the R3 ZIP](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip)
