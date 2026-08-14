# Upstream Sync Log

Add one entry per upstream synchronization.

---

## 2026-08-14 — Initial fork baseline

Date: 2026-08-14

Upstream from: `225f65cc0` (`chore(sdk): release v0.0.75`)

Upstream to: `ad442cbb6` (`chore(cli): release v3.0.55`)

Relevant Cline version / changelog: CLI v3.0.55; `main` fast-forwarded from `upstream/main` with no Delphi commits on `main`.

### Important upstream changes

- SDK: none in this 1-commit delta
- VS Code host: none
- WebView: none
- Providers: none
- Tools: none
- Rules/Skills/MCP: none
- Protocol: none

Delta was `apps/cli` changelog/version only.

### Conflicts

- none

### Delphi impact

- none. Product files live only on `delphi/main`.
- Upstream `AGENTS.md` is preserved. Delphi constitution is `AGENTS.delphi.md`.

### Our patches removed

- none

### Verification

- upstream tests: not run in this bootstrap (docs/config import only)
- Delphi runtime tests: n/a
- RAD Studio smoke: n/a
- notes: fork `sicmy/cline`, remotes `origin` + `upstream`, branch policy `main` = mirror, `delphi/main` = product

---

## Template

Date:

Upstream from:

Upstream to:

Relevant Cline version / changelog:

### Important upstream changes

- SDK:
- VS Code host:
- WebView:
- Providers:
- Tools:
- Rules/Skills/MCP:
- Protocol:

### Conflicts

- none / list

### Delphi impact

- none / list

### Our patches removed

- none / list

### Verification

- upstream tests:
- Delphi runtime tests:
- RAD Studio smoke:
- notes:
