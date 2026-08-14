# Vibe Workflow Rules

For every implementation request:

1. State the smallest end-to-end goal.
2. List the files you will read.
3. List the files you expect to modify.
4. Identify OTA/threading/data-loss risks.
5. Implement only the requested slice.
6. Build/test.
7. Provide exact manual RAD Studio verification steps.
8. Update `TASKS.md`.
9. If architecture changed, update `docs/08_DECISIONS.md`.

Do not opportunistically redesign unrelated modules.
