# Architecture Decision Log

## ADR-001 — Product is a RAD Studio Plugin

**Status:** Accepted

외부 Cline/CLI를 사용자가 직접 실행하는 구조를 제품 UX로 채택하지 않는다.

`Cline for Delphi`는 RAD Studio 안에서 설치/실행되는 Plugin이다.

## ADR-002 — Sidecar Runtime is an Implementation Detail

**Status:** Accepted

Agent/Cline runtime을 별도 process로 분리해도 제품은 하나다.

이 결정은 IDE 안정성, Node runtime, Win32/Win64 compatibility를 위한 것이다.

## ADR-003 — Editor Buffer First

**Status:** Accepted

열려 있는 파일은 disk보다 RAD Studio editor buffer가 authoritative하다.

## ADR-004 — Primary Target RAD Studio 13.x Win32

**Status:** Accepted for MVP

초기 구현에서 OTA 버전 차이와 process bitness 차이를 동시에 해결하지 않는다.

순서:

1. RAD 13 Win32
2. RAD 13 Win64
3. RAD 12 Win32
4. optional legacy

## ADR-005 — Cline SDK over Reimplementing Agent Core

**Status:** Accepted

Agent loop/provider/session/tools 기능은 Cline SDK public surface를 우선 재사용한다.

VS Code host-specific 부분만 RAD Studio host로 치환한다.

## ADR-006 — GExperts as Reference, Not Product Dependency

**Status:** Accepted

OTA pattern을 학습할 수 있으나 source license가 commercial/proprietary 사용과 충돌할 수 있으므로 제품 dependency/source copy로 사용하지 않는다.

## ADR-007 — No Kai Reverse Engineering

**Status:** Accepted

공개 기능/공개 API를 기준으로 독립 구현한다.

## ADR-008 — Semantic Host Capabilities

**Status:** Accepted

Agent에게 `IOTA*` method를 직접 노출하지 않는다.

예:

```text
editor.readBuffer
build.compile
diagnostics.get
```

로 제공한다.
