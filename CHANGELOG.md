# StemDrive Console changelog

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
