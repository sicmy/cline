# Task Prompt 08 — Compatibility Port

## Goal

RAD Studio 13 Win32에서 안정화된 기능을 다른 IDE target으로 포팅한다.

## Order

1. RAD Studio 13 Win64
2. RAD Studio 12.x Win32
3. RAD Studio 12.3 Win64 feasibility
4. optional 11.3

## Constraints

- common feature code를 fork하지 않는다.
- OTA version differences는 adapter에서 처리한다.
- RAD 13 기능을 lowest-common-denominator로 약화하지 않는다.
- Ghost Text input interception은 구버전 fallback을 별도 구현한다.

## Required output per target

- compile result
- package load
- editor read/write
- diff apply
- build diagnostics
- runtime IPC
- clean shutdown
- unsupported capability list

## Acceptance

지원 target은 `docs/06_TEST_STRATEGY.md`의 support definition을 모두 통과해야 한다.
