# Architecture diagrams

Derived from the design notes in Cocaine-Source (`.claude/skills/cocaine/how-it-works.md`). Source stays private; this page documents behaviour only.

## End-to-end process flow

```mermaid
flowchart LR
  subgraph host["Apple Silicon Mac"]
    app[Vintage .app / binary]
    launcher[Cocaine.app launcher]
    cocaine[cocaine host process]
    viewer[Viewer window]
    macGL[Host OpenGL / Audio]
  end
  subgraph guest["Guest (Leopard)"]
    libs[10.5 libraries]
    ws[WindowServer + daemons]
    gapp[Guest app code]
  end
  launcher -->|first run / Run| cocaine
  app --> cocaine
  cocaine -->|map + translate| gapp
  gapp --> libs
  libs --> cocaine
  cocaine -->|session| ws
  ws -->|framebuffer| viewer
  gapp -->|GL / AL / Core Audio hooks| macGL
```

## Signal flow: guest code → ARM64 → kernel

```mermaid
sequenceDiagram
  participant App as Guest app (PPC/i386)
  participant JIT as Translator / interpreter
  participant Kernel as Fake kernel
  participant Host as Host Darwin / GPU / audio

  App->>JIT: Execute guest instruction block
  JIT->>JIT: Translate to ARM64 (or interpret)
  alt Syscall / Mach / IOKit
    JIT->>Kernel: Trap / message
    Kernel->>Host: Mapped host call / answer
    Host-->>Kernel: Result
    Kernel-->>JIT: Guest-shaped result
  else OpenGL / OpenAL / Core Audio hook
    JIT->>Host: Native passthrough
    Host-->>JIT: Result
  end
  JIT-->>App: Continue guest code
```

## Session and window server

```mermaid
flowchart TD
  root[Session server stand-in for launchd] --> lookup{Service lookup}
  lookup -->|known daemon| start[Start Apple daemon as guest]
  lookup -->|unknown| refuse[No such service]
  start --> notifyd[notifyd / DirectoryService / …]
  start --> ws[WindowServer + ATSServer + loginwindow + hidd]
  ws --> fb[VirtualDisplay + shared framebuffer]
  fb --> view[cocaine --view]
  view -->|mouse / keys pipe| iokit[IOKit input queue]
  iokit --> ws
```

## Path and isolation model

```mermaid
flowchart TD
  guestPath[Guest path] --> host_path[Process::host_path]
  host_path -->|/System /usr /Library …| sysroot[Leopard system root]
  host_path -->|home Library / dotfiles| private[Private home under sysroot]
  host_path -->|documents etc.| realHome[Real user home]
  host_path -->|/.cocaine art wallpaper| cocaineFiles[sysroot/.cocaine]
```

## OpenGL presentation path

```mermaid
flowchart LR
  game[Guest GL / AGL / CGL] --> hooks[Host call hooks]
  hooks --> gpu[Mac GPU offscreen FBO]
  gpu --> readback[Pixel pack readback]
  readback --> qd[Guest window pixels / QuickDraw or CG]
  qd --> ws[WindowServer]
  ws --> viewer[Viewer]
```

## First-run vs runtime

```mermaid
stateDiagram-v2
  [*] --> FirstRun: not ready
  FirstRun --> Processor
  Processor --> Keys: Intel
  Processor --> Leopard: M-Series
  Keys --> Leopard
  Leopard --> Import
  Import --> Build
  Build --> Ready
  Ready --> Run
  Run --> Ready: stop / quit viewer
```
