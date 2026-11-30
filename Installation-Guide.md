# Installation guide

## Preferred: signed package

1. Download the latest launcher from [Releases](https://github.com/roto31/cocaine/releases) (`.pkg` or `.dmg`).
2. Install. The package places `Cocaine.app` in Applications and copies scripts to:
   `~/Library/Application Support/Cocaine/scripts/`
3. Complete [First-Run Setup](First-Run-Setup).

## What you need

- Apple Silicon Mac, macOS 14+
- Xcode Command Line Tools, CMake, Ninja, git
- Retail **Mac OS X 10.5 Leopard** install DVD image (universal)
- For **Intel guest apps with windows**: SMC keys (OSK0 + OSK1), kept only on your Mac
- The vintage apps themselves (none ship with cocaine)

## Build tools

```bash
xcode-select --install
brew install cmake ninja
```

## System root

The importer unpacks selected packages from the Leopard disc into `sysroots/10.5` (or the path you choose). Ready when `usr/lib/dyld` exists. Apple’s files stay untouched; cocaine’s files live under `.cocaine/`.

## Scripts the package installs

| Script | Role |
|--------|------|
| `import-sysroot.sh` | Unpack Leopard into the system root |
| `ppc-dis.py` | PowerPC disassembly helper |
| `find-mig-stub.py` | MIG stub helper |

The app also installs these on launch if the postinstall did not run.
