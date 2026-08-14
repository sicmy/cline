# Development Runbook Overview — Codex / Claude Code / Cursor

> 기준일: 2026-08-14  
> 목표: `Cline for Delphi`를 Vibe Coding 방식으로 구현할 때 Codex, Claude Code, Cursor 중 어느 도구를 쓰더라도 **동일한 설계/브랜치/문서/검증 규칙**을 유지한다.

## 1. 공통 개발 원칙

개발 도구가 달라도 다음은 바꾸지 않는다.

```text
Superpowers
    ↓
brainstorm/design
    ↓
written plan
    ↓
isolated branch/worktree
    ↓
TDD / spike / vertical slice
    ↓
verification
    ↓
code review
    ↓
checkpoint
```

UI/UX 작업에는 `ui-ux-pro-max`를 추가로 사용한다.

```text
Superpowers: brainstorming
        +
ui-ux-pro-max
        ↓
RAD Studio native UX specification
        ↓
prototype
        ↓
Delphi Dock UI implementation
```

## 2. 우리가 참고하는 제품의 역할

### Kai

공개 문서/공개 UI를 **RAD Studio native UX reference**로 사용한다.

참고할 범위:

- Dockable Agent Chat
- Ghost Text
- CodeInsight completion integration
- Suggestions panel
- project file reference
- compile/fix/recompile workflow
- IDE 내부에서 작업이 끝나는 interaction model

하지 않는 것:

- 바이너리 디컴파일
- 내부 prompt 추출
- proprietary source 복제

### Cline

기능/Agent architecture의 **upstream implementation source**로 사용한다.

특히:

- Agent runtime
- Plan/Act
- tools
- approvals
- checkpoints
- rules/skills
- MCP
- provider abstraction
- session persistence
- WebView chat UX
- SDK-backed shared runtime

### GExperts

Delphi/RAD Studio OTA의 **구현 패턴 참고 자료**로만 사용한다.

제품 source에 그대로 복사하지 않는다.

## 3. 도구별 역할

### Claude Code

추천 용도:

- repository archaeology
- 큰 architecture 분석
- Superpowers 기반 design/planning
- 병렬 subagent research
- Delphi/TypeScript 경계 분석

### Codex

추천 용도:

- 계획이 확정된 작은 vertical slice 구현
- 테스트/컴파일 오류 반복 수정
- migration/refactor
- 검증 가능한 task execution
- Windows repo에서 반복 implementation

### Cursor

추천 용도:

- Cline upstream source를 보면서 interactive porting
- WebView/React UI 작업
- visual iteration
- diff/review
- 파일 간 탐색이 잦은 작업

셋 중 하나만 써도 된다. 중요한 것은 **도구를 바꿔도 AGENTS.md, TASKS.md, docs가 source of truth**라는 점이다.

## 4. 반드시 먼저 설치할 Skills

### Superpowers

Superpowers의 기본 workflow:

1. brainstorming
2. using-git-worktrees
3. writing-plans
4. subagent-driven-development / executing-plans
5. test-driven-development
6. requesting-code-review
7. finishing-a-development-branch

이 프로젝트에서는 OTA spike처럼 "테스트를 먼저 만들기 어려운 영역"은 먼저 research spike를 만들고, 검증된 behavior를 interface test로 고정한 뒤 production code로 옮긴다.

### UI/UX Pro Max

다음 작업에서 사용:

- Kai 공개 UI를 RAD Studio docking UX로 변환
- Chat panel information architecture
- approval/diff flow
- Settings UI
- model selector
- status/connection UX
- empty/loading/error state
- accessibility
- density/theme
- responsive Dock width

## 5. 개발 시작 순서

```text
STEP 0  Tool/Skill 설치
STEP 1  Cline upstream fork
STEP 2  upstream mirror branch 구성
STEP 3  Delphi product branch 생성
STEP 4  기존 Starter Pack import
STEP 5  upstream Cline source analysis
STEP 6  Kai → Delphi UI/UX design
STEP 7  apps/delphi skeleton
STEP 8  RAD Studio plugin bootstrap
STEP 9  sidecar/runtime handshake
STEP 10 editor unsaved buffer
STEP 11 diff/approval/apply
STEP 12 compile/diagnostics/fix loop
STEP 13 Cline feature parity expansion
STEP 14 Ghost Text
STEP 15 DFM/FMX awareness
STEP 16 Win64 / RAD 12 compatibility
```

## 6. 첫 3개 세션은 코딩하지 않는다

### Session A — Product/Architecture

결과:

- architecture confirmed
- Cline reuse boundary
- Delphi host capabilities
- source tree
- ADRs

### Session B — Cline upstream analysis

결과:

- source mapping
- VS Code dependencies
- reusable SDK modules
- WebView reuse boundary
- upstream modification points

### Session C — UI/UX

결과:

- Kai/Cline reference matrix
- Dock IA
- screen/state spec
- design tokens
- interaction spec

그 다음에 Bootstrap Plugin을 구현한다.

## 7. 중요한 명령 원칙

Coding Agent에게는 "전체를 만들어라" 대신 항상 다음 구조로 준다.

```text
Use Superpowers.

Read:
- AGENTS.md
- TASKS.md
- relevant docs

Use the relevant skill before implementation.

Goal:
one end-to-end vertical slice

Do not:
- redesign unrelated code
- modify upstream Cline files unless required
- write directly to disk for an open RAD Studio editor
- bypass approval policy

Verify:
specific build / test / manual IDE scenario

Update:
TASKS.md and ADR if architecture changed
```

## 8. 권장 세션 분리

하나의 대화에서 Phase 전체를 하지 않는다.

```text
session/research-cline
session/uiux
session/plugin-bootstrap
session/runtime
session/editor
session/diff
session/build
session/ghost-text
```

각 세션 종료 시 `docs/handoffs/` 또는 Git commit에 결과를 남긴다.
