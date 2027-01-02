# StemDrive Console

<img src="docs/icon.png" width="96" align="right" alt="">

A Windows stem console (VST3 and a standalone app with ASIO). It splits a
stereo mix into up to 16 stems inside one plugin, and gives every stem its own
drive channel, sidechain key, insert and fader. Then it sums them back through
a master insert. You can shape a mix by its parts without bouncing stems. With
**StemDrive Return**, any stem can also play on its own DAW track.

![StemDrive Console](docs/console.png)

## Download

Get **StemDriveConsole-0.9.0-Windows-Setup.exe** from the
[latest release](https://github.com/NutsoSix/stemdrive-console/releases/latest).
It installs StemDrive Console and StemDrive Return (VST3), the standalone app
and the manual. A portable zip and the full source are on the same page.

Requirements: Windows 10/11 x64, a CPU with AVX2. GPU Accel needs a D3D12 GPU
with 256 MB of video memory (or 1 GB including shared memory).

## StemDrive Return with the stems in Aether NAM Tape

[Aether NAM Tape](https://github.com/NutsoSix/aether-nam/releases/latest) has a stem
console built in (the **STEMS** view), and the StemDrive Return from this download works
with it too. Each stem then plays on its own audio track.

1. Put Aether NAM Tape on the song's track. In the **STEMS** view, switch it on and
   leave **Mix** at 100%.
2. Choose the **Position**. **Post** gives stems that already have the NAM, tape and
   cab sound. **Pre** gives stems from before the NAM.
3. Click **OPEN CONSOLE** and load **StemDrive Split**. Leave **SEND** on Bus 1.
4. Make one audio track per stem, put StemDrive Return on each and pick the stem.
5. Ableton Live: set *Audio From* to the Aether track and *Monitor* to **In**.

**The sound:** in Post, the whole song hits the amp, tape and cab together, so the
parts share one tone. Then you split it and give each stem its own drive, level and
effects. In Pre, you get the stems from before the NAM, with only the console's drive
on them, ready for a different treatment on every track.

A stem that plays on a Return leaves Aether's own output, so you don't hear it twice.
Set the channel's **Out** to **Return + Master** to keep it in both. Stages after the
console, such as the limiter, don't reach the Returns.

In Post, a Return doesn't count the delay of the stages before the console. If the
stems sound late, switch off NAM oversampling and GPU, or correct it with the track's
delay setting.

Using StemDrive Console and Aether NAM's stems in one project? Give each its own **SEND**
bus, and set its Returns to the same bus. Aether NAM MO doesn't use Return: its stems
come out on Ch 1-16.

## New in 0.9.0: several effects in one insert

- **Hover tips**: rest the mouse on a control and it says what it is and how to use it.

- **New: Effect Chain**, a built-in insert for a channel or the master: up to 16 effects one after
  another (VST3, NAM, Reference System), each with on / off and its own window. Mix and Output
  for the whole chain; Mix stays in phase with effects that add latency. An effect that is not
  found keeps its place and its settings in the song.
- **Fixed:** an insert's window opens again after closing it with X.

## New in 0.8.3: a real console

The window looks like a large-format desk, the same one as FMX StemDrive 0.3.0:
painted steel channel modules between walnut cheeks, knurled knobs with coloured
caps (amber Drive, blue Blend, grey HPF, green Push, brown Duck), stem names on
scribble tape, lit buttons, LED ladders, long-throw faders with a printed dB
scale, the slots as rack units and a leather arm rest.

- **New:** a VU meter on the master (0 VU = a peak of -8 dBFS).
- **New:** on a high-density screen (150 % scaling and more) the desk scales to the
  window, so a whole strip fits, from Drive to Mute.
- **Changed:** all channel strips have the same width, an insert's name has a
  line of its own, and a new window opens a little taller.
- The sound, the parameters, the shortcuts and saved sessions are unchanged.
  StemDrive Return is still 0.8.1.

## New in 0.8.2: published by NutsoSix

The plugins and the installer now name NutsoSix as the publisher (was
Noizefield). Plugin IDs, the sound and saved sessions are unchanged. A DAW that
sorts plugins by maker lists them under NutsoSix after a rescan. StemDrive
Return is 0.8.1 for the same reason and works with every 0.8.0 console.

## New in 0.8.1: Browse no longer freezes

One click on **+ insert** opens the menu, and file windows (VST3 plugins, NAM
models) always open in front of the DAW. Before, Browse could freeze the plugin
until you clicked outside the DAW.

## New in 0.8.0: StemDrive Reference System

A new built-in insert plays the mix (on the master) or one stem (on a channel
insert) on an **ultra-high-end hi-fi rig in a listening room**: full-range
towers near the front wall, linear monoblocks, low-loss cabling. It is the
same house model as Aether NAM 0.15.0's Cab stage and FMX StemDrive 0.2.0; no
product is measured or named.

- **Room**: early reflections from the side and back walls (7 to 27 ms).
- **Stage**: width with a locked centre, so the speakers "disappear".
- **Wall Bass**: boundary bass from the front wall, 0 to +5 dB at 90 Hz.
- **Level** and **Mix**.

Zero latency, no compression, no added distortion. Load it with the
**Ref System** button on the master slot or from any channel's **+ insert**
menu.

## New in 0.7.2: StemDrive Return 0.8.0

- **StemDrive Return 0.8.0: console first = guaranteed zero latency.** Route
  the console's track into the Return track's input (Ableton: *Audio From* =
  the console's track, *Monitor* = In). The DAW then has to process the console
  first, so the stem for this buffer is always ready: no waiting, no fallback.
  The Return checks the order on every buffer and shows it in green ("Console
  runs first"); it ignores whatever arrives at its input.
- **Same-thread fallback.** When the console is queued behind a Return on the
  same thread, waiting cannot help: the Return no longer waits (it used to
  spend up to 70 % of a buffer, 4 times, before giving up) and switches to
  Low (1 block) after 2 buffers.
- **Zero comes back by itself** once the console runs first for 64 buffers in
  a row (backing off up to 4096 if the DAW keeps changing the order).
- The Return window shows the order (console first / other core / Return
  first) and a routing tip.
- Send bus: the console now publishes its audio thread in what was padding, so
  the bus layout and size are unchanged and older consoles and Returns still
  work with the new ones (older consoles just don't get the same-thread
  fallback).

## New in 0.7.1

- **SlimmableContainer captures run on the GPU.** This newer NAM format (used
  by the Tone Junkie A2 packs and many recent amp captures) ran only on the
  CPU in 0.7.0.
- WaveNets with `"slimmable": null` are treated as normal WaveNets, as in the
  NAM core, so they run on the GPU too.

## New in 0.7.0: StemDrive NAM on the GPU

![StemDrive NAM](docs/stemdrive-nam.png)

**StemDrive NAM** is a built-in insert for any channel or the master. It plays
**NAM** (`.nam`), **AIDA-X / RTNeural** and **GuitarML** (`.json`) captures of
preamps, amps, pedals and EQs, using the engines of
[Aether NAM](https://github.com/NutsoSix/aether-nam) 0.6.1:

- **GPU Accel**: WaveNet, LSTM and GRU models run on the graphics card, after
  checks against the CPU engine. If a check fails the model runs on the CPU,
  and the window says why. The GPU adds 512 samples of latency, which the
  console compensates.
- **Many channels at once**: the models share compute queues, and each channel's
  GPU work runs while the console does the rest.
- **Eco CPU**, **Model Knob** (knob-conditioned GuitarML models),
  **Auto Level** (loudness match) and **Mono** (one model for both sides).

Measured on a Ryzen 5 4500U with a 512 MB integrated Radeon (A1 WaveNet,
stereo, 48 kHz, 512-sample blocks; each block must finish in 10.7 ms):

| StemDrive Split + StemDrive NAM on | CPU, multi-core | GPU |
|---|---|---|
| 6 channels | 8.5 ms per block | 4.7 ms per block |
| 14 channels | 18.7 ms (too slow) | 11.9 ms |

## What it does

- **Stem splitters**: the built-in **StemDrive Split** (14 stems) and
  **StemDrive Drums** (6 drum stems) have zero latency. They use filter DSP,
  not machine learning: frequency bands, split into attacks and sustain, with
  the sustain split into centre and sides. With every channel left at 0 dB
  they sum back to the original mix. StemDrive can also host LALAL.AI Stem
  Separator, Acon Digital Remix / Remix Drums, or any VST3 with stem output
  buses, if you own them.
- **A drive channel per stem**: Clean, Classic, Asymmetric and Hard
  saturation, level compensated, with parallel Blend, HPF, fader, mute and
  solo.
- **Stem-to-stem sidechain**: any channel can be keyed by another stem or by
  the DAW's sidechain. Push adds drive on each hit; Duck lowers the level.
- **Inserts**: one per channel plus a master insert. Each can hold any VST3 or
  StemDrive NAM. The insert engine on every slot offers 2x-16x oversampling,
  gain staging to -18 dBFS, band split, Mid/Side and a delay-compensated mix.
- **StemDrive Return**: puts any stem on its own track in Cubase, Nuendo or
  Ableton, sample-exact, with a zero-latency mode.
- **Multi-core**: channels and their inserts run spread across your CPU cores,
  with output bit-identical to single core.

The full manual is in [docs/USER_MANUAL.md](docs/USER_MANUAL.md), and it is
also installed with the plugin.

## License

GNU AGPLv3, see [LICENSE](LICENSE). JUCE is used under its AGPLv3 option.
The source of every release is attached to it (`StemDriveConsole-x.y.z-source.zip`,
with build steps in `BUILD.md`). Third-party components are listed in
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

LALAL.AI, Acon Digital and Remix are trademarks of their owners. StemDrive
Console is not affiliated with them.
