# Vibe Coding Execution Guide

## 1. 왜 이 프로젝트는 일반 Vibe Coding과 다르게 해야 하는가

`Cline for Delphi`는 세 종류의 위험이 동시에 존재한다.

1. **IDE host 위험** — OTA callback 오류가 RAD Studio 자체를 불안정하게 만들 수 있다.
2. **두 runtime의 결합** — Delphi/VCL/OTA와 TypeScript/Cline runtime이 IPC로 연결된다.
3. **Agent 자기수정 위험** — 코딩 Agent가 Plugin 자체를 수정하고, 그 Plugin이 다시 Agent를 실행한다.

따라서 "프롬프트 한 번으로 전체 구현" 방식은 피한다.

## 2. 권장 Vibe Coding 루프

```text
문서에서 다음 Task 선택
        ↓
Acceptance Criteria를 더 작게 쪼갬
        ↓
Agent가 관련 코드/문서만 읽음
        ↓
최소 구현
        ↓
Build
        ↓
RAD Studio Smoke Test
        ↓
Failure 수정
        ↓
Docs/TASKS 갱신
        ↓
Git checkpoint
        ↓
다음 Task
```

## 3. Vertical Slice 원칙

잘못된 작업:

> Cline의 모든 VS Code API를 Delphi OTA로 포팅해.

좋은 작업:

> RAD Studio 13.x Win32에서 현재 열린 editor의 저장되지 않은 text를 읽어 runtime으로 보내고, Dock Panel에 byte/line count를 표시해. 파일 수정은 하지 마.

이 작업 하나에는 다음이 모두 포함된다.

- OTA read
- IPC
- runtime message
- UI display
- failure handling

따라서 실제 시스템 경계가 조기에 검증된다.

## 4. 매 Task Prompt 형식

```text
Goal:
이번 작업의 사용자 관점 결과.

Read first:
- AGENTS.md
- docs/...
- 관련 source

In scope:
- ...

Out of scope:
- ...

Constraints:
- OTA UI thread
- no disk overwrite
- no architecture redesign

Acceptance criteria:
1. ...
2. ...

Verification:
- Build:
- Manual:
- Logs:

After completion:
- TASKS.md 체크
- 새 결정이 있으면 ADR 추가
```

## 5. Vibe Coding에서 AI에게 맡길 것 / 사람이 볼 것

### AI에게 적극적으로 맡김

- Cline source 구조 탐색
- VS Code dependency inventory
- Adapter interface 제안
- boilerplate
- protocol DTO
- test fixtures
- logging
- build 오류 반복 수정
- 문서 동기화
- 작은 refactor

### 사람이 반드시 확인

- OTA lifecycle
- design-time package 설치/제거
- IDE shutdown crash
- thread affinity
- unsaved buffer 손상 가능성
- diff approval UX
- external process execution permission
- credential storage
- 라이선스 의사결정

## 6. Context Budget 관리

Agent가 매번 Cline 전체 저장소를 읽게 하지 않는다.

기능별 Context Pack을 만든다.

예:

```text
Context Pack: editor-read
├─ AGENTS.md
├─ docs/02_ARCHITECTURE.md
├─ docs/04_OTA_COMPATIBILITY.md
├─ host/editor interface
├─ existing OTA wrapper
└─ upstream Cline의 관련 editor/tool 파일 목록
```

이를 통해 hallucination과 대규모 불필요 수정이 줄어든다.

## 7. "Research Commit"을 허용한다

기능 구현 전에 확실하지 않은 OTA가 있으면 코드부터 만들지 않는다.

예:

```text
research/rad13-editor-buffer
```

브랜치 또는 작은 spike에서:

- interface availability
- event order
- encoding
- buffer update
- undo
- caret behavior

를 검증하고 결과를 문서로 남긴다.

그 다음 production implementation을 한다.

## 8. Upstream Cline 분석 방법

Cline을 파일 단위가 아니라 capability 단위로 분석한다.

```text
Capability
  ├─ UI
  ├─ host dependency
  ├─ agent/runtime dependency
  ├─ storage
  ├─ permissions
  └─ Delphi replacement
```

`docs/03_CLINE_FEATURE_PARITY.md`가 이 작업의 기준이다.

## 9. Git Strategy

권장:

```text
main
 ├─ feat/plugin-bootstrap
 ├─ feat/runtime-handshake
 ├─ feat/editor-context
 ├─ feat/diff-approval
 └─ feat/build-fix-loop
```

각 branch는 하나의 vertical slice만 담당한다.

Checkpoint commit 예:

```text
feat(ota): expose active unsaved editor buffer
test(ota): add buffer encoding fixtures
docs: record editor-buffer behavior on RAD 13
```

## 10. 실패 시 Agent에게 주는 프롬프트

좋지 않은 방식:

> 안 되는데 고쳐.

좋은 방식:

```text
현재 실패를 새 기능 추가 없이 해결해.

Expected:
- RAD Studio closes cleanly.

Actual:
- IDE AV occurs during shutdown.

Evidence:
- attached log
- stack indicates notifier callback after runtime disconnect

Constraints:
- do not change IPC protocol
- do not disable notifier feature
- inspect notifier registration/unregistration lifecycle first

Return:
1. root cause
2. minimal patch
3. regression test/smoke scenario
```

## 11. 초기 5개 성공 이정표

### Slice A
Plugin이 로드되고 Dock Panel이 보인다.

### Slice B
Dock Panel과 Cline runtime이 연결된다.

### Slice C
현재 editor의 **unsaved** text가 runtime에 전달된다.

### Slice D
Agent의 patch가 Diff로 표시되고 승인 후 editor에 반영된다.

### Slice E
Agent가 프로젝트를 compile하고 compiler error를 받아 수정한 뒤 재compile한다.

Slice E까지 되면 이미 제품의 핵심 가치가 증명된다.

## 12. 하지 말아야 할 것

- 첫 단계에서 모든 Cline 기능 복제
- 첫 단계에서 Ghost Text 구현
- OTA를 feature code에서 직접 호출
- Agent가 disk를 직접 수정하게 두기
- IDE thread에서 LLM 호출
- Cline upstream을 무계획으로 대규모 fork
- GExperts source를 라이선스 검토 없이 복사
- Kai reverse engineering을 개발 프로세스에 포함
