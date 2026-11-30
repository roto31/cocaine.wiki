# First-run setup

The Cocaine launcher walks you through setup once. Prefer a signed build from [Releases](https://github.com/roto31/cocaine/releases). The `.pkg` installs the app and required scripts into `~/Library/Application Support/Cocaine/scripts`.

## Flow

```mermaid
flowchart TD
  start([Open Cocaine.app]) --> proc{Processor?}
  proc -->|M-Series| leopard[Select Leopard DVD image]
  proc -->|Intel| keys[Enter SMC keys OSK0/OSK1]
  keys --> leopard
  leopard --> install[Install: import system root]
  install --> build[Download and Build cocaine]
  build --> run[Run tab: pick a vintage app]
```

1. **Processor** — M-Series or Intel. M-Series skips the keys step. Intel asks for SMC keys next.
2. **Keys (Intel only)** — Two 32-character keys from an Intel Mac’s SMC. Saved under the system root as `.cocaine/osk` (mode 600), never logged or sent anywhere. PowerPC apps do not need them. Held until after Leopard is imported, then written.
3. **Leopard** — Choose a retail Mac OS X 10.5 install DVD image (universal, ~7 GB; unpacks ~3.7 GB).
4. **Install** — Unpacks the disc into the system root (default under Application Support). Uses `import-sysroot.sh` from the package.
5. **Build** — Gets source (private Cocaine-Source access for maintainers) and builds with CMake/Ninja. Needs Xcode CLT, cmake, ninja, git.
6. **Run** — Pick a PowerPC or 32-bit Intel app (or drop one), choose Auto / PowerPC / Intel, Run.

## After first run

Install / Keys / Run tabs remain for updates, re-import, and keys. Opening when already ready jumps to Run.

## Verbiage (keys)

> Intel apps with windows need the two keys from an Intel Mac's SMC chip - Apple shipped a few of Leopard's own Intel programs encrypted, and the kernel decrypted them with these. PowerPC apps don't need them. They're saved in the system root, readable only by you, and never shown again or sent anywhere.
