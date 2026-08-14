# Task Prompt 04 — Diff / Approval / Editor Apply

## Goal

Agent의 수정안을 바로 disk에 쓰지 않고 RAD Studio 안에서 Diff로 보여준 뒤 사용자 승인 후 editor buffer에 반영한다.

## Required flow

```text
read buffer revision A
  ↓
propose patch based on A
  ↓
show diff
  ↓
user approves
  ↓
verify current revision == A
  ↓
apply editor edit
  ↓
restore caret/selection
```

## In scope

- proposed patch DTO
- revision validation
- Diff UI
- approve/reject
- editor buffer write
- undo transaction
- stale patch rejection

## Acceptance criteria

1. Agent patch가 apply 전에 보인다.
2. Reject하면 editor가 바뀌지 않는다.
3. Accept하면 editor buffer가 바뀐다.
4. 변경은 undo 가능하다.
5. 사용자가 patch 대기 중 직접 입력하면 stale patch가 blind apply되지 않는다.
6. unsaved editor content를 disk write로 덮지 않는다.

## Out of scope

- multi-file transaction
- Git checkpoint
- build loop
