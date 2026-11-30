# cocaine

Runs Mac OS X 10.5 **PowerPC** and **32-bit Intel** programs on Apple Silicon — not a VM. cocaine loads the guest into a host process, translates old CPU code to ARM64, runs Apple’s Leopard libraries from a system root you import, and answers their kernel calls itself. The guest screen appears in a macOS window.

As of launcher **1.7**, [Releases](https://github.com/roto31/cocaine/releases) ship the translator inside `Cocaine.app`. You import Leopard and install Xcode Command Line Tools; you do not need Homebrew cmake/ninja to run apps.

| | |
|--|--|
| **Releases** | [github.com/roto31/cocaine/releases](https://github.com/roto31/cocaine/releases) |
| **Source (private)** | [roto31/Cocaine-Source](https://github.com/roto31/Cocaine-Source) |
| **Public repo** | Releases, notes, wiki, and docs only — [REPO_POLICY](Repository-Policy) |

## Guides

- [First-Run Setup](First-Run-Setup) — processor, SMC keys, Leopard disc, import, Command Line Tools, run
- [Installation Guide](Installation-Guide) — package contents, system root, scripts
- [How It Works](How-It-Works) — design of each piece
- [Architecture Diagrams](Architecture) — full package, first-run, runtime, and signal-flow Mermaid diagrams
- [Running Apps](Running-Apps) — launcher sidebar Run pane and command line
- [Environment Variables](Environment-Variables)
- [Troubleshooting](Troubleshooting)
- [Repository Policy](Repository-Policy)

## What works (short)

Apps with windows on both CPUs, many games (OpenGL/OpenAL to the Mac), sound via Core Audio passthrough, copy/paste, mounted disk images, Leopard CLI tools, basic networking. See the public [README](https://github.com/roto31/cocaine/blob/main/README.md) for the current list and gaps.
