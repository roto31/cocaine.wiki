# Architecture diagrams

Derived from the design notes in Cocaine-Source (`.claude/skills/cocaine/how-it-works.md`). Source stays private; this page documents behaviour only.

As of launcher **1.7**, the packaged app ships the translator (`Contents/Resources/engine/bin/cocaine`). Users import Leopard and install Xcode Command Line Tools; they do not clone or build from source.

## Package and install process

```mermaid
flowchart TD
  src[Cocaine-Source CI or local release script] --> cmake[cmake build cocaine]
  cmake --> stage[Stage engine into Cocaine.app Resources/engine]
  stage --> signEng[codesign engine with allow-jit]
  signEng --> signApp[codesign Cocaine.app hardened runtime]
  signApp --> notary[notarytool + stapler]
  notary --> assets[zip pkg dmg]
  assets --> public[Public roto31/cocaine Releases]
  public --> userPkg[User installs .pkg or .dmg]
  userPkg --> apps[/Applications/Cocaine.app]
  userPkg --> scripts["~/Library/Application Support/Cocaine/scripts"]
  apps --> engine[Resources/engine/bin/cocaine]
  apps --> linen[Resources/engine/images/linen.jpeg]
```

## Launcher UI and first-run process

```mermaid
flowchart TD
  open([Open Cocaine.app]) --> check{firstRunCompleted or ready?}
  check -->|no| wizard[First-run wizard]
  check -->|yes| shell[Sidebar shell]
  wizard --> proc{Processor}
  proc -->|M-Series| leopard[Leopard disc]
  proc -->|Intel| keys[SMC keys held]
  keys --> leopard
  leopard --> import[Install: import-sysroot.sh]
  import --> writeKeys[Write pending keys into sysroot]
  writeKeys --> clt{Xcode CLT present?}
  clt -->|no| appleInstall[xcode-select --install]
  appleInstall --> poll[Poll xcode-select -p]
  poll --> clt
  clt -->|yes| done[Open Run]
  done --> mark[Mark firstRunCompleted]
  wizard -->|Skip or close window| mark
  mark --> shell
  shell --> installPane[Install pane]
  shell --> keysPane[Keys pane]
  shell --> runPane[Run pane]
  runPane --> engine[Bundled or checkout cocaine]
```

## End-to-end runtime process flow

```mermaid
flowchart LR
  subgraph host["Apple Silicon Mac"]
    app[Vintage .app / binary]
    launcher[Cocaine.app sidebar]
    cocaine[cocaine host process]
    viewer[Viewer window]
    macGL[Host OpenGL / Audio]
  end
  subgraph guest["Guest Leopard"]
    libs[10.5 libraries]
    ws[WindowServer + daemons]
    gapp[Guest app code]
  end
  launcher -->|Run + COCAINE_SYSROOT| cocaine
  app --> cocaine
  cocaine -->|map + translate| gapp
  gapp --> libs
  libs --> cocaine
  cocaine -->|session| ws
  ws -->|framebuffer| viewer
  gapp -->|GL / AL / Core Audio hooks| macGL
```

## Full signal flow: guest instruction → ARM64 → kernel / host

```mermaid
sequenceDiagram
  participant User as User / launcher
  participant Eng as cocaine engine
  participant Mem as Guest memory 4GB window
  participant App as Guest app PPC or i386
  participant JIT as Translator or interpreter
  participant Kernel as Fake kernel
  participant Sess as Session server
  participant Host as Host Darwin GPU audio

  User->>Eng: Run target with COCAINE_SYSROOT
  Eng->>Mem: Reserve guest address window
  Eng->>Sess: Start session stand-in for launchd
  Sess->>Sess: On-demand Apple daemons as guests
  Eng->>App: Map Mach-O or PEF into guest memory
  loop Guest execution
    App->>JIT: Next instruction block
    JIT->>JIT: Translate to ARM64 or interpret
    alt Syscall / Mach / IOKit
      JIT->>Kernel: Trap or Mach message
      Kernel->>Host: Mapped host call or answer
      Host-->>Kernel: Result
      Kernel-->>JIT: Guest-shaped result
    else OpenGL / OpenAL / Core Audio hook
      JIT->>Host: Native passthrough
      Host-->>JIT: Result
    else Window / input
      JIT->>Sess: WindowServer update or input wait
      Sess->>Host: Viewer framebuffer / mouse keys
      Host-->>Sess: Input events
      Sess-->>JIT: Delivered to guest
    end
    JIT-->>App: Continue
  end
  User->>Eng: Close viewer or Stop
  Eng->>Sess: Tear down session
```

## Session, daemons, and window signals

```mermaid
flowchart TD
  root[Session server stand-in for launchd] --> lookup{Service lookup}
  lookup -->|known daemon| start[Start Apple daemon as guest]
  lookup -->|unknown| refuse[No such service]
  start --> notifyd[notifyd / configd / DirectoryService / …]
  start --> pboard[pboard pasteboard]
  start --> ws[WindowServer + ATSServer + loginwindow + hidd]
  ws -->|CGXUpdateDisplay| fb[VirtualDisplay + shared framebuffer file]
  fb --> view[cocaine --view]
  view -->|mouse / keys / scroll pipe| iokit[IOKit input queue]
  iokit --> ws
  view -->|clipboard bridge| pboard
  view -->|window close kind-0| term[SIGTERM session root]
```

## Path and isolation model

```mermaid
flowchart TD
  guestPath[Guest path] --> host_path[Process::host_path]
  host_path -->|/System /usr /Library …| sysroot[Leopard system root]
  host_path -->|home Library / dotfiles| private[Private home under sysroot]
  host_path -->|documents etc.| realHome[Real user home]
  host_path -->|/.cocaine art wallpaper| cocaineFiles[sysroot/.cocaine and engine linen]
  host_path -->|/Volumes| volumes[Mounted disk images]
```

## OpenGL presentation path

```mermaid
flowchart LR
  game[Guest GL / AGL / CGL] --> hooks[Host call hooks]
  hooks --> gpu[Mac GPU offscreen FBO]
  gpu --> readback[Pixel pack readback]
  readback --> qd[Guest window pixels QuickDraw or CG]
  qd --> ws[WindowServer]
  ws --> viewer[Viewer]
```

## Audio signal path

```mermaid
flowchart LR
  guestAudio[Guest Core Audio / NSSound] --> hook[Host audio hooks]
  hook --> ring[Host ring buffer]
  ring --> unit[Host AudioUnit]
  unit --> speakers[Mac speakers]
  guestAL[Guest OpenAL] --> alHook[OpenAL hooks]
  alHook --> hostAL[Host OpenAL]
```

## First-run state machine

```mermaid
stateDiagram-v2
  [*] --> FirstRun: not completed and not ready
  FirstRun --> Processor
  Processor --> Keys: Intel
  Processor --> Leopard: M-Series
  Keys --> Leopard
  Leopard --> Import
  Import --> Tools
  Tools --> Tools: wait for CLT
  Tools --> Done: CLT ready
  Done --> Ready: Open Run marks completed
  FirstRun --> Ready: Skip or close window
  Ready --> Sidebar
  Sidebar --> InstallPane
  Sidebar --> KeysPane
  Sidebar --> RunPane
  RunPane --> Running: Run
  Running --> RunPane: stop or quit viewer
```

## Where binaries and data live after install

```mermaid
flowchart TB
  subgraph appBundle["/Applications/Cocaine.app"]
    launcherBin[Contents/MacOS/Cocaine]
    eng[Contents/Resources/engine/bin/cocaine]
    wall[Contents/Resources/engine/images/linen.jpeg]
    bundledScripts[Contents/Resources/scripts]
  end
  subgraph support["~/Library/Application Support/Cocaine"]
    installedScripts[scripts/]
    sysroot[sysroots/10.5]
    osk[sysroots/10.5/.cocaine/osk]
  end
  bundledScripts -->|postinstall or first launch| installedScripts
  eng -->|Run| session[Guest session]
  sysroot -->|COCAINE_SYSROOT| session
  wall -->|default wallpaper| session
```
