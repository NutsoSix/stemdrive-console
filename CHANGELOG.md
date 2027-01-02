# StemDrive Console changelog

## 0.9.0: several effects in one insert

- **Hover tips**: rest the mouse on a control and it says what it is and how to use it.

- **New: Effect Chain**, a built-in insert for a channel or the master: up to 16 effects one after
  another (VST3, NAM, Reference System), each with on / off and its own window. Mix and Output
  for the whole chain; Mix stays in phase with effects that add latency. An effect that is not
  found keeps its place and its settings in the song.
- **Fixed:** an insert's window opens again after closing it with X.

## 0.8.3: a real console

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

## 0.8.2 (2026-12-23): published by NutsoSix

The plugins and the installer now name NutsoSix as the publisher (was
Noizefield). Plugin IDs, the sound and saved sessions are unchanged. A DAW that
sorts plugins by maker lists them under NutsoSix after a rescan. StemDrive
Return is 0.8.1 for the same reason and works with every 0.8.0 console.

## 0.8.1 (2026-12-22): Browse no longer freezes

- **Fixed:** clicking **+ insert** or **Browse…** could freeze the plugin until
  you clicked outside the DAW, and then needed a second click. The insert menu
  is now part of the plugin's page, so it cannot block it, and the first click
  opens it. A click elsewhere or Esc closes it.
- **Fixed:** file windows (VST3 plugins, NAM models) now belong to the DAW
  window and come to the front, so they can no longer open behind it. A second
  click on Browse shows the open window instead of starting another.
- The channels scroll vertically when the window is too low to show them whole.
- Ships StemDrive Return 0.8.0 (unchanged).

## 0.8.0 (2026-12-21): StemDrive Reference System

- **StemDrive Reference System**, a new built-in insert: the mix (on the
  master) or one stem (on a channel insert) plays on an ultra-high-end hi-fi
  rig in a listening room. Full-range towers near the front wall, linear
  monoblocks, low-loss cabling; the same house model as Aether NAM 0.15.0's
  Cab stage and FMX StemDrive 0.2.0. Controls **Room** (early reflections,
  7 to 27 ms), **Stage** (width with a locked centre), **Wall Bass** (0 to
  +5 dB at 90 Hz), **Level** and **Mix**. Zero latency, no compression, no
  added distortion.
- Load it with the new **Ref System** button on the master slot, or from any
  channel's **+ insert** menu. It is saved with the session.
- Ships StemDrive Return 0.8.0 (unchanged).

## 0.7.2 (2026-12-21): StemDrive Return 0.8.0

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

## 0.7.1 (2026-12-15)

- StemDrive NAM: NAM SlimmableContainer files run on the GPU (the full-size
  submodel, checked against the NAM core like every GPU model). Before, they
  always ran on the CPU.
- WaveNet layers with `"slimmable": null` count as normal layers, as in the
  NAM core, so those models run on the GPU too.

## 0.7.0 (2026-12-15)

- **StemDrive NAM**: a new built-in insert for any channel or the master. It
  plays NAM (`.nam`), AIDA-X / RTNeural and GuitarML (`.json`) captures
  through Aether NAM 0.6.1's engines: GPU Accel (WaveNet, LSTM, GRU on D3D12),
  Eco CPU, Model Knob (knob-conditioned GuitarML models), Auto Level, Mono.
  Models fall back to the CPU with a reason shown when a GPU check fails. The
  console compensates the GPU's 512 samples of latency.
- The GPU engines use compute queues (shared pool) and collect each block at
  the next call, so the GPU work of every channel runs while the console does
  the rest. Measured on a 512 MB Radeon iGPU (A1 WaveNet, stereo): 6 channels
  4.7 ms per block on the GPU vs 8.5 ms on the multi-core CPU; 14 channels
  11.9 ms vs 18.7 ms.
- The **+ insert** button offers StemDrive NAM or a VST3. There is a new
  **NAM · GPU** button on the master insert.
- Licensed under the GNU AGPLv3. Source zip with the release.

## 0.6.1 (2026-12-12)

- Setup installer (Console, Return, standalone, manual, shortcuts).
- Standalone app with ASIO: picks a hardware ASIO interface on first launch,
  input live.
- New icon.

## 0.6.0 (2026-12-12)

- **StemDrive Split** (14 stems) and **StemDrive Drums** (6 stems): built-in
  splitters with zero latency (DSP: bands, attacks / sustain, centre / sides;
  the stems sum back to the mix).
- **Insert engine** on every insert and the master: 2x-16x oversampling (min
  or linear phase), gain staging to -18 dBFS, linked trims, band split,
  Mid / Side, delay-compensated mix.
- **Zero-latency Returns** (Zero / Low / Safe), with an automatic fallback.

## 0.5.0 (2026-12-11)

- Multi-core: channels and their inserts run on several CPU cores, with
  output bit-identical to single core.

## 0.4.0 (2026-12-11)

- Master insert scope **All channels**: a copy of the master insert on every
  channel, so StemDrive Returns get it too.

## 0.3.0 (2026-12-11)

- **StemDrive Return**: each channel on its own DAW track through a shared
  send bus (4 buses x 16 channels), sample-exact in Cubase, Nuendo and
  Ableton.

## 0.2.0 (2026-12-11)

- Multi-output variant (later replaced by StemDrive Return).

## 0.1.0 (2026-12-11)

- First version, grown from DriveQuad 0.2.2: hosts LALAL.AI or Acon Remix in
  slot A and Acon Remix Drums in slot B; a drive channel, sidechain key
  (Push / Duck) and VST3 insert per stem; master insert.
