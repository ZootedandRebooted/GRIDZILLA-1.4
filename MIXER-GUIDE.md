# GRIDZILLA 1.4 R3 — Mixer, Arranger & Articulation

[Download GRIDZILLA 1.4 R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip) · [Installation and recovery](INSTALLATION.md)

R3 includes the Mixer, Arranger and live articulation preview shown here. These illustrations use demo screens. The [Articulation gallery](INSTALLATION.md#articulation-gallery) includes the original GRIDZILLA bank.

## Arrange in full screen

Open **SHIFT + PAD 12**. The Arranger gives the pad lanes more room and keeps timeline controls in view. Holding **SHIFT** keeps the options at the top.

![Full-screen Arranger with taller color-coded lanes](screens/arranger.png)

## Mix without stopping

Open **SHIFT + PAD 5**. Select a pad channel and move the physical fader. Mixer stays open as the level changes. The colored outline marks the selected channel. **Pan** adjusts stereo position.

| Readout | What it tells you |
| --- | --- |
| Beside the fader | The level setting. It stays visible even when the pad is silent. |
| Bottom of the strip | The higher of the left and right audio peaks in dBFS over the last 0.6 seconds. After silence, it returns to **−INF**. |

For example, a fader can be at **0.0 dB** while a hit peaks at **−12.0 dBFS**. Moving the fader changes the level. To change MIDI velocity for a whole pad row, use [Select All in Row](INSTALLATION.md#select-all-in-row) in Grid and then reopen Pad Bank Tools.

![The selected Mixer channel is outlined in green](screens/mixer.png)

**Saved effects and presets** · R3 uses verified copies of recognized older effects and blocks unknown SD plug-ins. Check the insert slots before saving over an older project. Keep effect presets in regular folders without symbolic links. [See the security and row selection update](INSTALLATION.md#security-and-row-selection-update).

**Master inserts** · New projects start with four empty Master inserts. On project load, GRIDZILLA clears a recognized default chain of Trigger FX, Flex Beat Player and Color Compressor. Edited chains are preserved. An exact manual copy of a recognized default can also be cleared. Use **MASTER → Inserts** to add an effect. [Read about saved effects](INSTALLATION.md#master-channel) before replacing a project.

Click the encoder on the highlighted channel to focus its inserts. Turn to move between slots. Click an empty slot to choose a folder, or click a loaded FX slot to open its controls. The top-right **Remove** action is available when a loaded insert is selected.

| Insert focus | Choose a folder |
| --- | --- |
| ![An insert selected in the Mixer](screens/inserts.png) | ![FX and Articulation are the only folders](screens/insert-folders.png) |

## Hear an articulation before applying it

1. In Mixer, select a pad with a single sample. Focus **Inserts** and open the picker. On a loaded slot, **SHIFT + encoder click** opens the picker.
2. Choose **Articulation**, then turn the encoder to highlight a picture.
3. While stopped, highlighting a picture automatically auditions the selected sample. During playback, the focused pad’s sequence plays the highlighted articulation. Auditioning does not record notes or commit the pad setting.
4. Press the encoder to **Apply**, or use **Back** to leave the pad unchanged. To clear an assignment, apply **None**. Save the project to keep applied assignments.

![Purple picture gallery with Apply and Back controls](screens/articulation-preview.png)

**Preview availability**

The gallery contains 196 original GRIDZILLA articulation presets, plus None. Automatic stopped previews are supported for a pad with one readable WAV sample. Layered pads and virtual instruments are not supported by this automatic preview path. The factory catalog is not bundled. The images are illustrations rendered by the native gallery, not hardware captures. The automatic audition, native playback preview, cancel, apply and save/reopen were verified on a physical spare MPC Sample using a disposable test project.
