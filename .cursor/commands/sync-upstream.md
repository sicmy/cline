Use Superpowers.

Read docs/14_CLINE_FORK_UPSTREAM_SYNC.md.

This task is only for syncing cline/cline upstream into the maintained fork.

Do not add product features.

- fetch upstream and tags
- inspect CHANGELOG/API changes
- fast-forward mirror main
- merge main into delphi/main on a safe branch/worktree
- resolve conflicts preserving upstream semantics
- prefer deleting our old patch when upstream now exposes a suitable API
- run upstream baseline tests
- run Delphi regression tests
- update docs/UPSTREAM_SYNC_LOG.md
