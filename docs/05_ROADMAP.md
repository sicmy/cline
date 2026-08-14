# Implementation Roadmap

## Phase 0 — Research & Bootstrap

목표: RAD Studio 안에서 안전하게 살아 있는 Plugin shell.

Deliverables:

- repository skeleton
- RAD 13 Win32 design-time package
- Expert registration
- Dock Panel
- WebView static UI
- lifecycle logging
- clean shutdown

Exit criteria:

> IDE를 20회 열고 닫아도 Plugin 관련 crash/AV가 없다.

## Phase 1 — Cline Runtime Inside the Product

목표: 사용자가 RAD Studio Cline panel에서 Agent session을 시작한다.

Deliverables:

- sidecar lifecycle
- IPC/WebSocket
- protocol version
- reconnect
- Cline SDK minimal runtime
- streamed assistant output

Exit:

> RAD Studio panel → prompt → Cline SDK → streaming response.

## Phase 2 — Editor Context

목표: Agent가 실제 IDE state를 안다.

Deliverables:

- active project
- active file
- open editors
- selection/caret
- unsaved state
- editor buffer
- project files

Exit:

> 저장하지 않은 수정까지 Agent가 정확히 설명한다.

## Phase 3 — Safe Editing

목표: Agent가 IDE 안에서 안전하게 수정한다.

Deliverables:

- patch proposal
- diff
- approval
- editor apply
- undo
- base revision validation
- multi-file queue

Exit:

> Agent patch가 disk overwrite 없이 IDE buffer에 반영되고 한 번에 되돌릴 수 있다.

## Phase 4 — Compile/Fix Loop

목표: Kai/Cline급 핵심 agent workflow.

Deliverables:

- compile/rebuild
- diagnostics
- navigation
- Agent diagnostic context
- bounded auto fix loop

Exit:

> 의도적으로 만든 Delphi compile error를 Agent가 찾아 수정하고 compile success까지 도달한다.

## Phase 5 — Cline Parity Core

Deliverables:

- Plan/Act
- permissions
- auto approve
- checkpoint/revert
- rules
- skills
- MCP
- providers
- local/self-hosted presets
- command execution
- search

## Phase 6 — Delphi Intelligence

Deliverables:

- dproj/groupproj context
- Delphi unit context
- pas/dfm/fmx association
- component/event metadata
- Delphi-specific system guidance

## Phase 7 — Inline AI

Deliverables:

- completion scheduling
- Ghost Text
- Tab/Esc
- caret invalidation
- FIM context
- optional inline edit decorations

## Phase 8 — Compatibility

Deliverables:

- RAD 13 Win64
- RAD 12 Win32
- 12.3 Win64 feasibility
- optional 11.3

## Phase 9 — Productization

Deliverables:

- installer
- onboarding
- credential store
- offline preset
- logs/diagnostic export
- updates
- license notice
- release pipeline

## Recommended Vibe Coding Cadence

각 Phase를 Sprint라고 생각하지 말고, **1~3일 단위의 검증 가능한 slice**로 쪼갠다.

예:

```text
P2 Editor Context
  2.1 active file only
  2.2 read saved buffer
  2.3 read unsaved buffer
  2.4 selection
  2.5 editor switch event
```

AI에게는 2.1~2.5를 한 번에 맡기지 않는다.
