# Poros for Omarchy

A bar widget for [Omarchy](https://omarchy.org) 4 that shows the [Poros](https://github.com/Caistro-Labs/poros)
run in training: its step, loss and time left. Click it to open a panel where you can watch the
run's loss curve, stop it, start a new run, or open recent runs in a terminal. It uses your
Omarchy theme's colors.

## Install

The widget runs Poros, so install Poros first:

```bash
uv tool install --python 3.13 poros-train
```

Then add the widget:

```bash
omarchy plugin add https://github.com/Caistro-Labs/omarchy-poros --enable
```

The widget runs `poros` from the shell's `PATH`. `uv tool install` puts it in `~/.local/bin`,
which Omarchy's session includes. If Poros is installed somewhere else, run `poros omarchy install`
instead: it installs the same widget with the full path to `poros`.

Training needs an NVIDIA GPU of compute capability 8.0 or newer.

## Remove

```bash
omarchy plugin remove caistro.poros
```

## License

Apache-2.0, as Poros. The fonts in `fonts/` are Geist Mono and Geist Pixel, under the SIL Open
Font License (`fonts/OFL.txt`).
