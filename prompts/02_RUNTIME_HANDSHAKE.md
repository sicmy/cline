# Task Prompt 02 — Runtime Handshake

## Goal

RAD Studio Plugin에서 bundled `Cline for Delphi Runtime`을 시작하고 양방향 연결 상태를 Dock Panel에 표시한다.

## In scope

- sidecar process lifecycle
- localhost IPC/WebSocket
- protocol version
- request id
- hello/ready
- heartbeat
- reconnect
- graceful shutdown
- runtime stdout/stderr logging
- Cline SDK minimal initialization

## Out of scope

- editor
- files
- patch
- build

## Acceptance criteria

1. Cline panel을 열면 runtime이 자동 시작된다.
2. Connected/Disconnected 상태가 UI에 보인다.
3. runtime kill 후 자동 또는 사용자 액션으로 reconnect 가능.
4. IDE 종료 시 runtime이 정상 종료된다.
5. runtime failure가 IDE crash를 만들지 않는다.
6. protocol mismatch가 명확한 error로 표시된다.

## Required design

BPL ↔ runtime interface는 versioned protocol이어야 한다.

RAD Studio UI thread에서 process output/network wait를 block하지 않는다.
