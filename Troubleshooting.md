# Troubleshooting

## First launch / Gatekeeper

Signed notarized builds should open normally. If macOS blocks an older zip: control-click → Open, or `xattr -dr com.apple.quarantine Cocaine.app`.

## Blank screen / loginwindow crash (Intel)

Incorrect SMC keys can crash Leopard’s login window and font server. Re-enter keys on the Keys tab, or remove them and use PowerPC / Auto.

## “not built” / “system root not imported”

Complete Install: build tools present, source built, Leopard imported until status is ready. Scripts should exist under Application Support (`import-sysroot.sh`).

## Missing build tools

Install Xcode CLT, CMake, Ninja, git. The Install tab lists what is missing.

## App won’t run / wrong architecture

Run tab shows architectures in the binary. PEF/CFM is experimental. 64-bit-only Mac apps are not for cocaine.

## Kill stuck sessions

Run tab **Kill All**, or `pkill -x cocaine`.

## Disk space

Importing Leopard needs several GB free. Builds and notarization also need headroom.
