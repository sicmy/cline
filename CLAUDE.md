# Claude Code Entry — Cline for Delphi

Read `AGENTS.delphi.md` first. It is the Cline for Delphi project constitution.

Keep upstream `AGENTS.md` for the Cline monorepo toolchain (Bun, SDK, CLI, VS Code). Do not overwrite it.

Then read only the documents relevant to the current task.

## Required Workflow

Use installed Superpowers skills for software development methodology.

- design/creative feature work: brainstorming first
- approved design: writing-plans
- implementation: TDD where practical
- bugs: systematic-debugging
- completion: verification-before-completion
- meaningful changes: code review

For UI/UX work, also use the installed UI/UX Pro Max skill.

## Project Identity

This repository is a maintained fork of Cline used to build **Cline for Delphi**, a RAD Studio-native IDE plugin.

Product-specific implementation should remain under `apps/delphi/` whenever possible.

Do not treat an external Cline/CLI process as the product UX. A sidecar runtime is an internal implementation detail.

## First documents

- `docs/10_DEVELOPMENT_RUNBOOK_OVERVIEW.md`
- `docs/14_CLINE_FORK_UPSTREAM_SYNC.md`
- `docs/18_MASTER_SEQUENCE.md`

Do not reverse engineer Kai. Use only public documentation/UI behavior as reference.
