# Codex Runbook — Cline for Delphi

## 1. Windows 설치

PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

또는 Node/npm 환경을 이미 사용한다면:

```powershell
npm install -g @openai/codex
```

확인:

```powershell
codex --version
```

시작:

```powershell
codex
```

## 2. Superpowers 설치

Codex CLI를 실행한 뒤:

```text
/plugins
```

Marketplace에서 `superpowers`를 검색하고 Install Plugin을 선택한다.

설치 후 새 Codex session을 시작하는 것을 권장한다.

## 3. UI/UX Pro Max 설치

프로젝트 밖 또는 프로젝트 root에서:

```powershell
npm install -g uipro-cli
cd C:\work\cline-for-delphi
uipro init --ai codex
```

UI 작업 때 명시적으로 호출하고 싶으면 prompt에:

```text
$ui-ux-pro-max
```

를 포함한다.

## 4. Repository 시작

```powershell
cd C:\work\cline-for-delphi
codex
```

Codex는 repo의 `AGENTS.md`를 기본 프로젝트 지침으로 사용한다.

## 5. 첫 세션 — 코딩 금지 / Architecture

Codex 입력:

```text
Use Superpowers.

This is a design/research session. Do not write production code.

Read:
- AGENTS.md
- README.md
- docs/00_VIBE_CODING_GUIDE.md
- docs/01_PRD.md
- docs/02_ARCHITECTURE.md
- docs/03_CLINE_FEATURE_PARITY.md
- docs/04_OTA_COMPATIBILITY.md
- docs/08_DECISIONS.md

Then inspect the current Cline upstream repository structure.

Goal:
Validate the architecture for Cline for Delphi as a RAD Studio-native plugin:
- Delphi BPL / OTA host
- dockable WebView UI
- SDK-backed Cline runtime
- versioned IPC
- editor-buffer-first semantics
- build/diagnostics integration

Use the Superpowers brainstorming workflow.
Do not implement.
Write the approved design findings into docs/architecture-review.md.
If a decision conflicts with docs/08_DECISIONS.md, propose a new ADR rather than silently changing the architecture.
```

## 6. 두 번째 세션 — Cline Source Archaeology

```text
Use Superpowers and perform repository archaeology only. Do not implement.

Analyze current upstream Cline source by capability, not by directory alone.

For each capability, identify:
1. entry points
2. SDK/core code that is IDE independent
3. VS Code host dependencies
4. WebView dependencies
5. persistence/config dependencies
6. Delphi replacement capability
7. files we should reuse unchanged
8. files we should avoid modifying
9. tests we can reuse

Capabilities:
- chat/session
- Plan/Act
- tool execution
- read/search/edit
- diff/approval
- checkpoints
- build/diagnostics
- rules/skills
- MCP
- providers
- settings
- WebView UI
- queued prompts
- cancellation

Write:
docs/CLINE_SOURCE_PORTING_MATRIX.md

Important:
Prefer the current shared Cline SDK runtime introduced by newer upstream architecture.
Do not design against obsolete legacy task internals if SDK-backed equivalents exist.
```

## 7. UI/UX 세션

```text
Use Superpowers brainstorming and $ui-ux-pro-max.
Do not write Delphi production code yet.

Use only publicly documented Kai behavior as a RAD Studio UX reference.
Also inspect Cline's current VS Code WebView UX.

Design "Cline for Delphi" as a native RAD Studio docking experience.

Required states:
- empty/new task
- chat streaming
- planning
- acting/tool execution
- approval request
- file diff
- compile running
- compiler diagnostics
- retry/fix loop
- disconnected runtime
- model/provider settings
- narrow dock width
- dark/light RAD Studio theme
- Ghost Text interaction
- Suggestions/alternatives

Constraints:
- must feel native to RAD Studio rather than a web app pasted into the IDE
- preserve Cline's high-value interaction patterns
- use Kai only as a public UX reference; do not clone branding or protected assets
- Delphi developers often work in dense desktop layouts; optimize for compact width
- design must work inside TEdgeBrowser/WebView2 hosted by a dockable form

Produce:
docs/UI_UX_SPEC.md
docs/UI_STATE_MATRIX.md
docs/DESIGN_TOKENS.md

Then stop for review.
```

## 8. Bootstrap 구현 세션

```text
Use Superpowers.
Read prompts/01_BOOTSTRAP_PLUGIN.md and execute only that slice.

Target:
RAD Studio 13.x Win32 IDE.

Before coding:
- create/use an isolated git worktree
- confirm acceptance criteria
- identify exact OTA lifecycle APIs needed

Implement:
- design-time package
- expert registration
- menu/action
- dockable Cline panel
- lifecycle logging
- static WebView placeholder

Do not:
- integrate LLM
- implement editor read/write
- implement build
- implement Ghost Text

Verify every acceptance criterion.
Request code review before finishing the branch.
```

## 9. 이후 세션 순서

각각 새 session 또는 최소한 명확히 분리된 task로 실행:

```text
prompts/02_RUNTIME_HANDSHAKE.md
prompts/03_EDITOR_CONTEXT.md
prompts/04_DIFF_EDIT.md
prompts/05_BUILD_FIX_LOOP.md
prompts/06_GHOST_TEXT.md
prompts/07_DFM_FMX.md
prompts/08_PORT_12X_64BIT.md
```

항상:

```text
Use Superpowers.
Read <task prompt>.
Execute only this vertical slice.
```

를 앞에 붙인다.

## 10. Non-interactive Codex 예시

계획이 이미 확정된 작은 task만 headless로 돌린다.

```powershell
codex exec --sandbox workspace-write -C C:\work\cline-for-delphi `
  "Use Superpowers. Read AGENTS.md and prompts/03_EDITOR_CONTEXT.md. Implement only the approved vertical slice. Run available tests and report exact verification evidence."
```

주의:

- 현재 Codex CLI에서 과거 `--full-auto` 사용 방식은 deprecated 경로가 있으므로 `--sandbox workspace-write`를 우선한다.
- Windows sandbox behavior는 버전별 이슈가 있을 수 있으므로 실제 설치 버전의 `codex exec --help`와 작은 write smoke test를 먼저 확인한다.
- RAD Studio 실제 IDE verification은 headless task가 아니라 사람이 확인하는 단계로 남긴다.

## 11. Codex용 반복 Prompt 템플릿

```text
Use Superpowers.

Read:
- AGENTS.md
- TASKS.md
- <relevant docs>
- <task prompt>

Current task:
<TASK ID and goal>

Constraints:
- keep upstream Cline modifications minimal
- product-specific code belongs under apps/delphi whenever possible
- editor buffer is authoritative over disk
- never block IDE UI thread with network/LLM
- do not apply stale patches
- no Kai reverse engineering
- no GExperts source copying

Before implementation:
1. summarize the slice
2. list files likely to change
3. list risks
4. define verification

Then implement using TDD where possible.
For OTA behavior that cannot be unit tested first, create a minimal spike, record observed behavior, then extract a testable abstraction.

After implementation:
- run tests/build
- request code review
- update TASKS.md
- update ADR only if architecture changed
- list exact manual RAD Studio verification
```
