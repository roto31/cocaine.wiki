# Installation guide

## Preferred: signed package

1. Download the latest launcher from [Releases](https://github.com/roto31/cocaine/releases) (`.pkg` or `.dmg`).
2. Install. The package places `Cocaine.app` in Applications (**translator included**) and copies scripts to:
   `~/Library/Application Support/Cocaine/scripts/`
3. Complete [First-Run Setup](First-Run-Setup).

## Package contents and install process

```mermaid
flowchart TD
  release[Public release assets] --> choice{User picks}
  choice --> pkg[Cocaine-version.pkg]
  choice --> dmg[Cocaine-version-macos.dmg]
  choice --> zip[Cocaine.zip in-app updater]
  pkg --> installer[macOS Installer]
  dmg --> drag[Drag to Applications]
  installer --> app[/Applications/Cocaine.app]
  drag --> app
  installer --> post[postinstall]
  post --> supportScripts["~/Library/Application Support/Cocaine/scripts"]
  app --> engine[Resources/engine/bin/cocaine]
  app --> linen[Resources/engine/images/linen.jpeg]
  app --> bundled[Resources/scripts]
  bundled -->|on launch if needed| supportScripts
  app --> firstRun[First-run wizard]
  firstRun --> sysroot["~/Library/Application Support/Cocaine/sysroots/10.5"]
```

## What you need

- Apple Silicon Mac, macOS 14+
- Xcode Command Line Tools (the app offers Apple's installer on first run)
- Retail **Mac OS X 10.5 Leopard** install DVD image (universal)
- For **Intel guest apps with windows**: SMC keys (OSK0 + OSK1), kept only on your Mac
- The vintage apps themselves (none ship with cocaine)

## Command line tools

```bash
xcode-select --install
```

CMake and Ninja are for **building cocaine from source** (developers / CI), not for running the packaged app.

## System root

The importer unpacks selected packages from the Leopard disc into `~/Library/Application Support/Cocaine/sysroots/10.5` (or the path you choose). Ready when `usr/lib/dyld` exists. Apple’s files stay untouched; cocaine’s files live under `.cocaine/`.

```mermaid
flowchart LR
  disc[Leopard install DVD image] --> import[import-sysroot.sh]
  import --> pkgs[BaseSystem Essentials BSD AdditionalEssentials AdditionalFonts]
  pkgs --> root[sysroots/10.5]
  root --> dyld[usr/lib/dyld ready]
  root --> osk[.cocaine/osk Intel keys]
  root --> art[.cocaine/art menu logo]
```

## Scripts the package installs

| Script | Role |
|--------|------|
| `import-sysroot.sh` | Unpack Leopard into the system root |
| `ppc-dis.py` | PowerPC disassembly helper |
| `find-mig-stub.py` | MIG stub helper |

The app also installs these on launch if the postinstall did not run.

## Developer builds

From private Cocaine-Source:

```bash
cmake -S . -B build -G Ninja
cmake --build build
bash gui/build.sh          # stages build/cocaine when present
# Release package (requires engine):
bash scripts/release_sign_notarize_staple.sh
```

See [macOS release CI](https://github.com/roto31/Cocaine-Source/blob/main/docs/macos-release-ci.md) in the private tree for signing and notarization.
