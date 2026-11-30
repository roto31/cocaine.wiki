# How cocaine works

User-facing summary of the design. Full engineering notes live in private Cocaine-Source. See also [Architecture](Architecture) for Mermaid diagrams of package install, first-run, runtime process flow, and full guest→JIT→kernel signal paths.

The public **Cocaine.app** package (1.7+) embeds the `cocaine` translator. Setup is: import a Leopard system root, install Xcode Command Line Tools if needed, then Run. Building from source remains a developer path only.

## Guest memory

A native Apple Silicon process cannot use addresses below 4 GB — exactly where a 32-bit program lives. cocaine reserves a 4 GB window; guest address `A` is host address `base + A`.

## CPU: interpreters and translators

- One interpreter per architecture (`ppc`, `x86`) as the exact reference.
- PowerPC normally runs translated to ARM64 a block at a time; busy registers stay in host registers; AltiVec common ops map to NEON; rare ops fall back to the interpreter. Tests run both ways and must agree.
- Intel translator is similar, with x86-specific flag optimization, SSE in host FP/vector ops, and careful handling of self-modifying stubs. Atomics use real compare-and-swap so plain stores cannot lose a locked update.

## System libraries

Old apps need Cocoa, Carbon, and friends in PowerPC/32-bit form. cocaine runs Apple’s own libraries from your imported Leopard system root as guest code. Paths under `/System`, `/usr`, `/Library` redirect into that root; most other paths are this Mac’s files. PEF goes through Leopard’s `LaunchCFMApp`.

## Fake kernel

`src/kernel` stands in for BSD syscalls, Mach traps/messages, IOKit, the comm page, signals, and path translation. Most BSD calls map to host Darwin after calling-convention and endian fixes. Where today’s kernel differs, cocaine answers as Leopard did when that matters for apps.

## Mach ports and sessions

Guest port names are real host ports. Guest messages ride inside host messages with translated rights. A session server stands in for `launchd`: starts known Apple daemons as guests on demand, hands out service ports, and ends when the run’s first program ends. Windowed apps wait until loginwindow is in front before service lookups proceed.

## Desktop and viewer

Dock cannot launch yet, so cocaine draws a wallpaper from loginwindow. The Apple menu logo can be swapped via a copied CoreUI art file. The window server draws into a VirtualDisplay; updates go to a shared file and `cocaine --view`. Mouse and keys return through an input queue. Viewer sizing: Actual / Integer / Fit.

## File panels

Guest open/save panels are this Mac’s picker via a helper process (`cocaine --pick`), because Leopard’s panel cannot be built safely inside the guest. Paths are checked so Library, system folders, and escapes stay blocked.

## OpenGL, OpenAL, sound

Leopard GL finds no usable GPU on Apple Silicon, so cocaine hooks GL/AGL/CGL/OpenAL and calls the Mac’s libraries (byte-swap where needed). Core Audio’s hardware layer is replaced with a “cocaine output” device; a guest worker fills a ring that a host unit plays. MIDI used by NSSound can be rendered on the Mac when Leopard’s AudioFile rejects it.

## Identity and home

The session adds you to the guest user database. Guests see your real home for documents, but `Library` and dot-files redirect into the system root so old apps cannot corrupt modern settings.
