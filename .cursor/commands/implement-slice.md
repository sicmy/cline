Use Superpowers.

Read AGENTS.md, TASKS.md, approved architecture docs, and the task prompt named by the user.

Execute one vertical slice only.

Before coding:
- summarize goal
- list files
- identify OTA/thread/data-loss/upstream risks
- define verification

During work:
- use a feature branch/worktree
- TDD where practical
- for uncertain OTA behavior, use a minimal research spike first
- keep upstream modifications minimal

After:
- run tests/build
- request code review
- update TASKS.md
- list exact manual RAD Studio verification
