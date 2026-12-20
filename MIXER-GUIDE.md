# GRIDZILLA 1.4 R3 — Mixer, Arranger & Articulation

[Download GRIDZILLA 1.4 R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip) · [Installation and recovery](INSTALLATION.md)

R3 includes the Mixer, Arranger and live articulation preview shown here. These illustrations use demo screens. Preview requires a [compatible articulation catalog](INSTALLATION.md#optional-articulation-catalog).

## Arrange in full screen

Open **SHIFT + PAD 12**. The Arranger gives the pad lanes more room and keeps timeline controls in view. Holding **SHIFT** keeps the options at the top.

![Full-screen Arranger with taller color-coded lanes](screens/arranger.png)

## Mix without stopping

Open **SHIFT + PAD 5**. Select a channel, then move the physical fader to adjust that channel’s level. The colored outline shows where you are. The number next to the fader shows its level setting, and the meter shows the audio signal. **Pan** adjusts stereo position.

![The selected Mixer channel is outlined in green](screens/mixer.png)

**Master inserts** · New projects start with four empty Master inserts. On project load, GRIDZILLA clears a recognized default chain of Trigger FX, Flex Beat Player and Color Compressor. Edited chains are preserved. An exact manual copy of a recognized default can also be cleared. Use **MASTER → Inserts** to add an effect. [Read about saved effects](INSTALLATION.md#master-channel) before replacing a project.

Click the encoder on the highlighted channel to focus its inserts. Turn to move between slots. Click an empty slot to choose a folder, or click a loaded FX slot to open its controls. The top-right **Remove** action is available when a loaded insert is selected.

| Insert focus | Choose a folder |
| --- | --- |
| ![An insert selected in the Mixer](screens/inserts.png) | ![FX and Articulation are the only folders](screens/insert-folders.png) |

## Hear an articulation before applying it

1. In Mixer, select a pad with a single sample. Focus **Inserts** and open the picker. On a loaded slot, **SHIFT + encoder click** opens the picker.
2. Choose **Articulation → Type**, then turn the encoder to highlight a preset.
3. Press the **right button under Preview** to audition it. This does not apply it or record notes into the sequencer.
4. Press the encoder to **Apply**, or use **Back** to leave the pad unchanged. To clear an assignment, apply **None**. Save the project to keep applied assignments.

![Articulation browser showing the Preview, Back and Apply controls](screens/articulation-preview.png)

**Preview availability**

Earlier hardware testing used a supported single-layer WAV pad and a separate articulation catalog. The [MPC Sample checks](INSTALLATION.md#hardware-test-results) covered Note Repeat in Grid and the startup display. An earlier playback check covered all 16 Bank A sounds and stereo output. Articulation preview was outside the scope of that test. Layered pads and virtual instruments aren’t supported by this preview path. The factory catalog is not bundled in the public ZIP.
