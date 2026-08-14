# Task Prompt 01 — RAD Studio Plugin Bootstrap

## Goal

RAD Studio 13.x Win32 IDE에 설치할 수 있는 `Cline for Delphi` design-time package를 만들고 Dockable Cline 창을 표시한다.

## Read first

- `AGENTS.md`
- `docs/02_ARCHITECTURE.md`
- `docs/04_OTA_COMPATIBILITY.md`
- `TASKS.md`

## In scope

- design-time BPL skeleton
- Expert/plugin registration
- Cline action/menu
- dockable form
- minimal logging
- clean unregister/shutdown
- static placeholder UI

## Out of scope

- Cline SDK
- LLM
- WebSocket
- editor read/write
- build
- Ghost Text

## Acceptance criteria

1. RAD Studio 13.x Win32에서 package가 설치된다.
2. IDE 메뉴/액션에서 `Cline` panel을 열 수 있다.
3. panel을 닫고 다시 열 수 있다.
4. IDE 종료 시 AV/exception이 없다.
5. Plugin startup/shutdown 로그가 남는다.
6. exception이 OTA callback 밖으로 전파되지 않는다.

## Verification

- Debug build
- RAD Studio 20회 open/close smoke test
- package install/uninstall
- dock open/close 반복

## After completion

- `TASKS.md` T100~T104 갱신
- 사용한 OTA lifecycle pattern을 문서화
