# TASKS — Cline for Delphi

> Vibe Coding에서는 이 문서를 실행 큐로 사용한다. 하나를 끝내고 검증한 뒤 다음으로 이동한다.

## M0 — Repository / Architecture

- [x] T000 Repository skeleton 생성 (`delphi/main`, `apps/delphi/`, starter pack import, 2026-08-14)
- [ ] T001 Delphi design-time package 프로젝트 생성
- [ ] T002 Runtime package/workspace 생성
- [ ] T003 versioned IPC protocol skeleton 생성
- [ ] T004 structured logging 도입

## M1 — Visible Plugin

- [ ] T100 RAD Studio 13.x Win32에서 BPL 설치/로드
- [ ] T101 Cline menu/action 등록
- [ ] T102 Dockable Cline window 생성
- [ ] T103 TEdgeBrowser/WebView2에서 정적 UI 표시
- [ ] T104 IDE shutdown/load 안정성 smoke test

**Exit:** RAD Studio에서 Cline 창을 열고 닫을 수 있으며 IDE가 안정적이다.

## M2 — Runtime Connection

- [ ] T200 runtime sidecar 시작/종료 lifecycle
- [ ] T201 WebSocket/IPC handshake
- [ ] T202 protocol version negotiation
- [ ] T203 heartbeat / reconnect
- [ ] T204 runtime logs 표시
- [ ] T205 Cline SDK minimal session 연결

**Exit:** Dock UI에서 runtime Connected 상태와 간단한 streaming response를 볼 수 있다.

## M3 — IDE Context

- [ ] T300 active project
- [ ] T301 active module/file
- [ ] T302 cursor/selection
- [ ] T303 open editor list
- [ ] T304 unsaved/modified state
- [ ] T305 active editor buffer read
- [ ] T306 project file list
- [ ] T307 IDE context event subscription

**Exit:** Chat이 현재 Delphi 프로젝트와 저장되지 않은 현재 편집 내용을 정확히 컨텍스트로 사용할 수 있다.

## M4 — Edit / Diff / Approval

- [ ] T400 proposed patch protocol
- [ ] T401 diff preview UI
- [ ] T402 approve/reject
- [ ] T403 editor buffer apply
- [ ] T404 caret/selection restore
- [ ] T405 undo transaction
- [ ] T406 modified buffer disk-overwrite 방지
- [ ] T407 multi-file edit queue

**Exit:** Agent 수정 제안을 IDE 안에서 검토하고 editor buffer에 안전하게 반영/취소할 수 있다.

## M5 — Build / Diagnostics / Fix Loop

- [ ] T500 compile active project
- [ ] T501 rebuild
- [ ] T502 build configuration/platform query
- [ ] T503 compiler diagnostics normalize
- [ ] T504 diagnostic → file/line navigation
- [ ] T505 Agent receives diagnostics
- [ ] T506 edit → compile → diagnose → fix loop
- [ ] T507 loop limit / cancellation

**Exit:** "현재 프로젝트 빌드하고 컴파일 오류를 수정해"가 end-to-end로 동작한다.

## M6 — Cline Feature Parity Core

- [ ] T600 workspace search
- [ ] T601 file read/list tool
- [ ] T602 command/process runner
- [ ] T603 permission/auto-approve
- [ ] T604 Plan/Act
- [ ] T605 session/history
- [ ] T606 checkpoint/revert
- [ ] T607 rules
- [ ] T608 skills
- [ ] T609 MCP
- [ ] T610 provider configuration
- [ ] T611 local/OpenAI-compatible provider preset

## M7 — Delphi-specific Intelligence

- [ ] T700 .dproj / .groupproj context
- [ ] T701 unit/interface/implementation awareness
- [ ] T702 uses clause helper
- [ ] T703 .pas ↔ .dfm association
- [ ] T704 .pas ↔ .fmx association
- [ ] T705 component/property/event inventory
- [ ] T706 designer change prototype
- [ ] T707 Delphi-specific prompt/context rules

## M8 — Inline / Ghost Text

- [ ] T800 editor paint prototype
- [ ] T801 completion scheduler/debounce
- [ ] T802 FIM context
- [ ] T803 Ghost Text rendering
- [ ] T804 Tab accept
- [ ] T805 Esc dismiss
- [ ] T806 caret/mouse invalidation
- [ ] T807 RAD 12 fallback event strategy

## M9 — Compatibility

- [ ] T900 RAD 13.x Win64 build
- [ ] T901 shared source package strategy
- [ ] T902 runtime architecture independence
- [ ] T903 RAD 12.x Win32 adapter
- [ ] T904 RAD 12.3 Win64 feasibility test
- [ ] T905 optional RAD 11.3 adapter
- [ ] T906 automated compatibility smoke checklist

## M10 — Productization

- [ ] T1000 installer
- [ ] T1001 first-run onboarding
- [ ] T1002 secure credential storage
- [ ] T1003 offline/self-hosted preset
- [ ] T1004 crash recovery
- [ ] T1005 diagnostics bundle
- [ ] T1006 update strategy
- [ ] T1007 license/NOTICE packaging
