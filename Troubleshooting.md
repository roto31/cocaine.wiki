# Troubleshooting

## First launch / Gatekeeper

Signed notarized builds should open normally. If macOS blocks an older zip: control-click → Open, or `xattr -dr com.apple.quarantine Cocaine.app`.

## Blank screen / loginwindow crash (Intel)

Incorrect SMC keys can crash Leopard’s login window and font server. Re-enter keys on the **Keys** sidebar pane, or remove them and use PowerPC / Auto.

## Engine missing / system root not imported

The packaged app includes the translator at `Contents/Resources/engine/bin/cocaine`. If Install says the engine is missing, use a release build rather than a launcher compiled without staging `build/cocaine`. Import Leopard until the system root is ready (`usr/lib/dyld`). Scripts should exist under Application Support (`import-sysroot.sh`).

## Command line tools

First run offers Apple's installer (`xcode-select --install`). The Tools step stays blocked until that finishes. CMake and Ninja are only for building from source.

## First-run wizard keeps returning

Finish with **Open Run**, choose **Skip**, or close the window. Any of those records that setup was shown. Leftover import or keys work stays in the sidebar.

## App won’t run / wrong architecture

The Run pane shows architectures in the binary. PEF/CFM is experimental. 64-bit-only Mac apps are not for cocaine.

## Kill stuck sessions

Run pane **Kill All**, or `pkill -x cocaine`.

## Disk space

Importing Leopard needs several GB free. Developer builds and notarization also need headroom.

## Process check

```mermaid
flowchart TD
  problem{What failed?}
  problem -->|Wizard every launch| fr[Mark completed via Open Run Skip or close]
  problem -->|not ready| eng[Engine present?]
  eng -->|no| release[Install a gui-v1.7+ release]
  eng -->|yes| root[Sysroot has usr/lib/dyld?]
  root -->|no| import[Install pane: import disc]
  root -->|yes| clt[xcode-select -p]
  clt -->|fail| tools[Install Command Line Tools]
  problem -->|Blank Intel desktop| keys[Re-enter OSK keys]
  problem -->|Stuck window| kill[Kill All / pkill -x cocaine]
```

