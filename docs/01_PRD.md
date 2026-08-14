# Product Requirements Document — Cline for Delphi

## 1. Product Vision

Delphi/RAD Studio 개발자가 IDE를 떠나지 않고 Cline 수준의 Agentic Coding 기능을 사용할 수 있게 한다.

제품은 **RAD Studio Plugin**으로 설치되어야 한다.

## 2. Primary User

- Delphi / RAD Studio 전문 개발자
- 대규모 legacy Delphi codebase 유지보수 팀
- VCL/FMX 프로젝트 개발 팀
- 외부 SaaS를 제한하는 사내/폐쇄망 개발 조직

## 3. Core User Jobs

### J1 — 코드베이스 이해

> "이 프로젝트에서 고객 조회 로직이 어디에 있는지 찾아줘."

Agent는 active project, project files, open buffers, search 결과를 이용한다.

### J2 — 안전한 코드 변경

> "이 함수의 예외 처리를 개선해."

Agent는 변경을 제안하고 Diff를 보여주며 사용자의 승인 후 editor buffer에 반영한다.

### J3 — Build/Fix Loop

> "현재 프로젝트 빌드해서 오류를 수정해."

Agent가 compile → diagnostics → source read → patch → compile을 반복한다.

### J4 — Delphi-aware 변경

> "이 Form에 조회 버튼을 추가하고 이벤트 핸들러를 만들어."

장기적으로 `.pas`와 `.dfm/.fmx`, components/events의 관계를 이해한다.

### J5 — Inline Completion

사용자가 코드를 입력할 때 project/editor context 기반 Ghost Text를 제공한다.

## 4. P0 — MVP Requirements

### IDE Integration

- Dockable Cline panel
- menu/action
- active project detection
- active editor detection
- current selection/caret
- open editor list
- unsaved buffer read

### Agent

- chat/session
- Plan/Act equivalent
- streaming output
- cancel
- model/provider configuration
- OpenAI-compatible local/self-hosted endpoint

### Code Tools

- list/read/search project files
- read active editor buffer
- propose edit
- diff review
- approve/reject
- apply edit to editor buffer
- run command/process with permission

### Build

- compile/rebuild active project
- normalize compiler errors/warnings
- send diagnostics back to Agent
- navigate to diagnostic
- bounded compile-fix loop

### Safety

- user approval policy
- auto-approve configurable
- cancellation
- timeout
- structured logs
- runtime crash isolation
- no IDE crash on runtime failure

## 5. P1 Requirements

- checkpoints/revert
- rules / skills
- MCP
- project context optimizations
- multi-file coordinated edit
- Git diff/status integration
- inline/Ghost Text
- RAD Studio 13 Win64 support

## 6. P2 Requirements

- RAD Studio 12.x compatibility
- `.dproj/.groupproj/.dpk` semantic context
- `.pas ↔ .dfm/.fmx` relationship
- designer component inventory
- safe designer operation prototype
- debugger context
- advanced symbol/context service
- optional multi-agent features

## 7. Non-goals for MVP

- Kai binary reverse engineering
- cloning proprietary prompts
- replacing DelphiLSP
- full AST/compiler front-end implementation
- pixel-perfect Cline UI parity
- automatic destructive designer changes
- remote SaaS dependency as a mandatory requirement

## 8. UX Principles

1. Cline 사용자에게 익숙한 interaction model.
2. IDE 안에서 모든 주요 흐름 완료.
3. Agent가 무엇을 하려는지 항상 보임.
4. edit/command approval이 명확함.
5. failure가 IDE failure로 번지지 않음.
6. offline/local model 구성이 first-class.

## 9. Success Metrics

MVP success:

- Plugin load success rate > 99% in supported test environment.
- runtime disconnect가 IDE crash를 만들지 않는다.
- unsaved editor buffer read 정확성 100% in test cases.
- approved patch가 expected text에 반영되고 undo 가능.
- compile diagnostics의 file/line/message mapping 정확.
- 대표 compile-fix 시나리오 10개 중 8개 이상 성공.
- local OpenAI-compatible endpoint로 core workflow 실행 가능.

## 10. MVP Demo Scenario

사용자가 RAD Studio에서 기존 Delphi 프로젝트를 열고 Cline panel에 입력한다.

> 현재 프로젝트를 컴파일하고 컴파일 오류가 있으면 원인을 분석해서 수정안을 보여줘. 바로 수정하지 말고 Diff로 먼저 보여줘.

Expected flow:

```text
User
 ↓
Agent
 ↓
project.getState
 ↓
build.compile
 ↓
diagnostics
 ↓
editor.readBuffer
 ↓
proposePatch
 ↓
Diff
 ↓
User Approve
 ↓
editor.applyPatch
 ↓
build.compile
 ↓
Success
```
