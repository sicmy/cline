# Task Prompt 06 — Ghost Text Prototype

## Goal

RAD Studio 13.x에서 editor overlay 기반 Ghost Text prototype을 만든다.

## Preconditions

다음이 먼저 안정적이어야 한다.

- runtime
- editor buffer
- editor events
- cancellation

## In scope

- completion debounce
- prefix/suffix context
- async completion request
- paint ghost text
- Tab accept
- Esc dismiss
- caret move invalidation
- editor switch invalidation

## Out of scope

- RAD 12 fallback
- multi-line complex partial acceptance
- designer

## Acceptance criteria

1. typing 후 debounce 시 completion request.
2. response 동안 IDE가 block되지 않는다.
3. ghost text는 actual buffer에 들어가지 않는다.
4. Tab 승인 시 text가 editor buffer에 들어간다.
5. Esc 시 사라진다.
6. 사용자가 다른 위치로 이동하면 stale ghost text가 사라진다.
7. completion request cancellation이 동작한다.

## Important

RAD 13-specific editor event interface 사용은 `TRad13EditorHost` 내부에만 둔다.
