# Running apps

## Launcher

1. Finish [First-Run Setup](First-Run-Setup) (or Install + Keys tabs).
2. **Run** — Choose… or drop an `.app` / binary.
3. **Run as** — Auto, PowerPC, or Intel.
4. **Run** — Closing the cocaine window ends the session. **Stop** / **Kill All** end processes.

Auto prefers PowerPC on universal binaries. Intel apps with windows need keys; command-line Intel may run without them.

## Command line (developers with source)

```bash
export COCAINE_SYSROOT=$PWD/sysroots/10.5
./build/cocaine sysroots/10.5/Applications/Calculator.app
./build/cocaine --arch i386 /path/to/VLC.app
```

## Display tips

- Ghost Recon Demo: launcher uses 800×600 and doubled pixels unless overridden.
- Halo / Halo Demo: legacy texture filter enabled by the launcher when appropriate.
- View menu: Actual Size (⌘1), Integer Scale (⌘2), Fit (⌘3).
- ⌘⌥M captures/releases the mouse in the guest window.
