# blood-drip

An animated dripping **BLOOD** ASCII art CLI written in [Blood](https://github.com/anomalyco/blood).

<p align="center">
  <img src="assets/preview.gif" alt="Animated dripping BLOOD ASCII preview" width="506">
</p>

## Features
- Bold block-letter `BLOOD` banner with a 24-bit ANSI arterial crimson gradient and subtle heartbeat pulse.
- Multi-stage dripping blood physics: swelling buds, stretching crimson strands, detaching falling droplets with gravity, splash ripples, and a glistening blood pool.
- Flicker-free single-buffer rendering with alternate-screen enter/restore.
- Pure 7-bit ASCII mode (`--ascii`), `--no-color`, `--once` snapshot mode, and deterministic `--seed`.

## Usage

```powershell
blood run
```

Or build a standalone native binary:

```powershell
blood build blood_drip.main -o blood-drip.exe
.\blood-drip.exe
```

### Options
- `--frames N` — Run `N` frames and exit (`0` = infinite, default: `0`)
- `--fps N` — Frames per second, `1..60` (default: `18`)
- `--seed N` — Deterministic PRNG seed
- `--once` — Render a single mid-drip snapshot without alternate screen
- `--ascii` — Pure 7-bit ASCII characters
- `--no-color` — Disable ANSI TrueColor output
- `-h`, `--help` — Show help
