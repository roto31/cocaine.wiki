# Running apps

## Launcher

The main window uses a **sidebar**: Install, Keys, Run.

```mermaid
flowchart LR
  sidebar[Sidebar] --> install[Install]
  sidebar --> keys[Keys]
  sidebar --> run[Run]
  install --> sysroot[Import Leopard / CLT status]
  keys --> osk[Save OSK0 OSK1]
  run --> pick[Choose or drop app]
  pick --> mode[Auto / PowerPC / Intel]
  mode --> engine[Bundled cocaine]
  engine --> session[Guest session + viewer]
```

1. Finish [First-Run Setup](First-Run-Setup) (or use Install + Keys in the sidebar).
2. **Run** — Choose… or drop an `.app` / binary.
3. **Run as** — Auto, PowerPC, or Intel.
4. **Run** — Closing the cocaine window ends the session. **Stop** / **Kill All** end processes.

Auto prefers PowerPC on universal binaries. Intel apps with windows need keys; command-line Intel may run without them.

## Runtime signal path from the Run pane

```mermaid
sequenceDiagram
  participant User
  participant UI as Cocaine.app Run pane
  participant Eng as Resources/engine/bin/cocaine
  participant Sess as Session server
  participant Guest as Guest app
  participant View as Viewer

  User->>UI: Choose app and Run
  UI->>Eng: argv + COCAINE_SYSROOT
  Eng->>Sess: Start session
  Sess->>Guest: Map and translate
  Sess->>View: Publish framebuffer
  View-->>User: Guest screen
  User->>View: Mouse keys
  View->>Sess: Input pipe
  Sess->>Guest: IOKit events
  User->>View: Close window
  View->>Sess: Terminate session
```

## Command line (developers with source)

```bash
export COCAINE_SYSROOT=$PWD/sysroots/10.5
./build/cocaine sysroots/10.5/Applications/Calculator.app
./build/cocaine --arch i386 /path/to/VLC.app
```

Packaged users run the engine from inside the app; the launcher sets `COCAINE_SYSROOT` to the imported system root under Application Support.

## Display tips

- Ghost Recon Demo: launcher uses 800×600 and doubled pixels unless overridden.
- Halo / Halo Demo: legacy texture filter enabled by the launcher when appropriate.
- View menu: Actual Size (⌘1), Integer Scale (⌘2), Fit (⌘3).
- ⌘⌥M captures/releases the mouse in the guest window.
