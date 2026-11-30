# First-run setup

The Cocaine launcher walks you through setup **once**. Prefer a signed build from [Releases](https://github.com/roto31/cocaine/releases). The `.pkg` installs the app (**translator included**) and required scripts into `~/Library/Application Support/Cocaine/scripts`.

Finishing the wizard (**Open Run**), choosing **Skip - already set up**, or closing the window records `firstRunCompleted` so the wizard does not return every launch. Leftover import or keys work stays in the sidebar.

## Full process flow

```mermaid
flowchart TD
  start([Open Cocaine.app]) --> gate{firstRunCompleted?}
  gate -->|yes| sidebar[Sidebar: Install Keys Run]
  gate -->|no| readyAlready{engine + sysroot ready?}
  readyAlready -->|yes| sidebar
  readyAlready -->|no| wizard[Show first-run wizard]
  wizard --> proc{Processor?}
  proc -->|M-Series| leopard[Select Leopard DVD image]
  proc -->|Intel| keys[Enter SMC keys OSK0/OSK1]
  keys --> leopard
  leopard --> install[Install: unpack into sysroot]
  install --> persistKeys[Write held keys into .cocaine/osk]
  persistKeys --> tools[Tools: Xcode Command Line Tools]
  tools --> cltCheck{xcode-select -p ok?}
  cltCheck -->|no| offer[Install Command Line Tools button]
  offer --> apple[Apple installer dialog]
  apple --> poll[Poll every 2s]
  poll --> cltCheck
  cltCheck -->|yes| done[Ready to run]
  done --> openRun[Open Run]
  openRun --> mark[Mark firstRunCompleted]
  wizard -->|Skip when already ready| mark
  wizard -->|Close window| mark
  mark --> sidebar
```

## Signal flow during first run

```mermaid
sequenceDiagram
  participant User
  participant UI as Cocaine.app UI
  participant Scripts as Application Support scripts
  participant CLT as Apple xcode-select
  participant Eng as Bundled cocaine engine
  participant Disk as Leopard DVD image

  User->>UI: Open app first time
  UI->>UI: shouldPresent: not completed and not ready
  User->>UI: Choose processor
  opt Intel host
    User->>UI: Enter OSK0 / OSK1
    UI->>UI: Hold keys until after import
  end
  User->>UI: Choose Leopard disc image
  User->>UI: Install
  UI->>Scripts: import-sysroot.sh image sysroot
  Scripts->>Disk: Unpack BaseSystem Essentials BSD …
  Scripts-->>UI: usr/lib/dyld present
  UI->>UI: Write pending keys mode 600
  alt CLT missing
    User->>UI: Install Command Line Tools
    UI->>CLT: xcode-select --install
    loop Until ready
      UI->>CLT: xcode-select -p
    end
  end
  User->>UI: Open Run
  UI->>UI: firstRunCompleted = true
  User->>UI: Run vintage app
  UI->>Eng: exec with COCAINE_SYSROOT
```

## Steps

1. **Processor** — M-Series or Intel. M-Series skips the keys step. Intel asks for SMC keys next.
2. **Keys (Intel only)** — Two 32-character keys from an Intel Mac’s SMC. Saved under the system root as `.cocaine/osk` (mode 600), never logged or sent anywhere. PowerPC apps do not need them. Held until after Leopard is imported, then written.
3. **Leopard** — Choose a retail Mac OS X 10.5 install DVD image (universal, ~7 GB; unpacks ~3.7 GB).
4. **Install** — Unpacks the disc into the system root (default `~/Library/Application Support/Cocaine/sysroots/10.5`). Uses `import-sysroot.sh` from the package.
5. **Tools** — Checks for Xcode Command Line Tools and, if they are missing, starts Apple's installer. Continue stays off until `xcode-select -p` succeeds. The translator is already inside the app — no Download and Build.
6. **Run** — Pick a PowerPC or 32-bit Intel app (or drop one), choose Auto / PowerPC / Intel, Run.

## After first run

Install / Keys / Run stay in the **sidebar** for re-import and keys. Opening when already ready jumps to Run.

## Verbiage (keys)

> Intel apps with windows need the two keys from an Intel Mac's SMC chip - Apple shipped a few of Leopard's own Intel programs encrypted, and the kernel decrypted them with these. PowerPC apps don't need them. They're saved in the system root, readable only by you, and never shown again or sent anywhere.
