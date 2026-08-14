# Task Prompt 05 — Compile / Diagnostics / Agent Fix Loop

## Goal

사용자가 "현재 프로젝트를 빌드하고 오류를 수정해"라고 요청했을 때 Cline Agent가 RAD Studio compiler 결과를 받아 수정안을 만들고 재컴파일한다.

## In scope

- active project compile
- rebuild
- target/config query
- compiler diagnostics normalization
- diagnostic file/line/column/message/severity
- navigation
- Agent tool result
- bounded repair loop
- cancellation

## Flow

```text
build.compile
 ↓
diagnostics
 ↓
Agent reads related editor buffer
 ↓
patch proposal
 ↓
approval/apply
 ↓
build.compile
```

## Acceptance criteria

1. 의도적인 Delphi syntax error를 compiler에서 잡는다.
2. error file/line/message가 Agent에 전달된다.
3. Agent가 관련 source만 읽는다.
4. 수정안이 Diff로 표시된다.
5. 승인 후 compile을 다시 실행한다.
6. success이면 loop 종료.
7. max iteration 초과 시 안전하게 종료.
8. build 취소가 가능하다.

## Safety

build callback/diagnostics 처리 중 IDE UI가 장시간 멈추면 안 된다.
