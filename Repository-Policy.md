# Repository policy (hard rule)

| Repo | Role |
|------|------|
| [roto31/Cocaine-Source](https://github.com/roto31/Cocaine-Source) | **Private.** 100% of source code. Always. |
| [roto31/cocaine](https://github.com/roto31/cocaine) | **Public.** Releases, release notes, Wiki, and documentation only. |

Source is never published to the public repo. Do not dual-home the tree.

This matches StreamTV: private `StreamTV-source` builds and signs; public `StreamTV` carries releases, wiki, and docs.

## Remotes (developers)

```bash
git remote -v
# origin  → https://github.com/roto31/Cocaine-Source.git
# public  → https://github.com/roto31/cocaine.git
```

## Publish paths

| Action | Where |
|--------|--------|
| Everyday development | `origin` → Cocaine-Source |
| Signed release | CI on Cocaine-Source → artifacts on public Releases |
| Docs / wiki | Sync to public `roto31/cocaine` and this Wiki |
