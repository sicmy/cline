# Master Development Sequence

이 파일 하나를 보고 순서대로 진행할 수 있게 만든 실행 목록이다.

## Stage 0 — Environment

- [ ] RAD Studio 13.x 설치
- [ ] Git for Windows
- [ ] GitHub CLI (`gh`) optional/recommended
- [ ] Node LTS
- [ ] Bun
- [ ] Codex / Claude Code / Cursor 중 사용할 도구 설치
- [ ] Superpowers 설치
- [ ] UI/UX Pro Max 설치

## Stage 1 — Fork

- [ ] `cline/cline` Fork
- [ ] local clone
- [ ] `upstream` remote
- [ ] `main` upstream mirror
- [ ] `delphi/main` product branch
- [ ] starter pack import

Checkpoint:

```text
git status clean
main == upstream/main
delphi/main contains only Delphi project bootstrap docs/config
```

## Stage 2 — Analysis Only

### 2.1 Architecture

Use Superpowers brainstorming.

Deliver:

```text
docs/architecture-review.md
```

### 2.2 Cline Porting Matrix

Deliver:

```text
docs/CLINE_SOURCE_PORTING_MATRIX.md
```

### 2.3 UI/UX

Use Superpowers + UI/UX Pro Max.

Deliver:

```text
docs/UI_UX_SPEC.md
docs/UI_STATE_MATRIX.md
docs/DESIGN_TOKENS.md
```

No production code before these three are reviewed.

## Stage 3 — Source Layout

Create only:

```text
apps/delphi/
├─ radstudio/
├─ runtime/
├─ webview/
├─ protocol/
└─ README.md
```

Avoid touching SDK core until a proven missing extension point exists.

## Stage 4 — Plugin Bootstrap

Use:

```text
prompts/01_BOOTSTRAP_PLUGIN.md
```

Exit:

- BPL loads
- Dock window opens
- shutdown safe

## Stage 5 — Runtime

Use:

```text
prompts/02_RUNTIME_HANDSHAKE.md
```

Exit:

- sidecar starts/stops
- protocol handshake
- reconnect
- minimal Cline SDK response

## Stage 6 — Editor Context

Use:

```text
prompts/03_EDITOR_CONTEXT.md
```

Exit:

- active project
- active file
- selection/caret
- unsaved buffer reaches runtime

## Stage 7 — Diff/Edit

Use:

```text
prompts/04_DIFF_EDIT.md
```

Exit:

- patch preview
- approval/reject
- apply to editor buffer
- undo
- stale revision protection

## Stage 8 — Build/Fix

Use:

```text
prompts/05_BUILD_FIX_LOOP.md
```

Exit:

- compile
- normalized diagnostics
- patch
- recompile
- bounded loop

**여기까지가 핵심 MVP 기술검증.**

## Stage 9 — Cline Parity

Capability 단위:

- search
- command
- permissions
- Plan/Act
- history
- checkpoint
- rules
- skills
- MCP
- provider settings

한 feature = 한 branch/slice.

## Stage 10 — Delphi Intelligence

- dproj
- groupproj
- packages
- unit sections
- pas/dfm/fmx association
- form read-only inspection

## Stage 11 — Ghost Text

Use:

```text
prompts/06_GHOST_TEXT.md
```

RAD 13 first.

## Stage 12 — Designer

Use read-only Form awareness first.

그 다음에만 mutation.

## Stage 13 — Compatibility

- RAD 13 Win64
- RAD 12 Win32
- optional older

## Stage 14 — Upstream Sync

주기적으로:

```text
fetch upstream
main ff
research impact
merge delphi/main
upstream baseline test
Delphi regression
```

## Stage 15 — Productization

- installer
- settings
- credential store
- internal/OpenAI-compatible preset
- logs
- recovery
- NOTICE/licenses

## Golden Rule

새로운 Phase가 재미있어 보여도 현재 Stage의 Exit Criteria가 통과하지 않았으면 넘어가지 않는다.
