# AGENTS.md — Cline for Delphi Project Constitution

이 파일은 모든 Coding Agent가 **코드를 수정하기 전에 반드시 읽어야 하는 최상위 규칙**이다.

## 1. Product Definition

우리가 만드는 것은 **Cline for Delphi**다.

- RAD Studio IDE에 설치되는 Native Delphi Plugin이어야 한다.
- 사용자 관점에서 별도의 외부 Cline 프로그램을 실행해야 하는 제품이면 안 된다.
- Cline SDK/runtime sidecar는 Plugin 패키지의 내부 구성요소로 사용할 수 있다.
- 목표 UX는 Cline VS Code/JetBrains 경험을 RAD Studio에서 제공하는 것이다.

## 2. Architecture Invariants

아래 규칙은 특별한 ADR 승인 없이 변경하지 않는다.

1. `ClineForDelphi.bpl`은 OTA와 RAD Studio UI integration을 담당한다.
2. Agent runtime은 IDE 프로세스 안정성을 위해 별도 process가 될 수 있다.
3. BPL과 runtime 통신은 versioned protocol을 사용한다.
4. OTA 인터페이스를 Agent runtime에 직접 노출하지 않는다.
5. Agent에는 semantic capability를 제공한다.
6. IDE에 열린 파일은 filesystem보다 editor buffer가 authoritative source다.
7. VCL/OTA 호출은 IDE main thread 요구사항을 준수한다.
8. 네트워크/LLM 요청으로 IDE UI thread를 block하지 않는다.
9. 모든 destructive edit/command는 permission 정책을 거친다.
10. RAD Studio 버전 차이는 adapter 계층에서 흡수한다.

## 3. Legal / Source Rules

- Kai 바이너리의 디컴파일, 역공학, 내부 prompt 추출을 하지 않는다.
- 공개 문서 및 공개 API 동작을 기준으로 독립 구현한다.
- Cline 코드를 재사용할 때 Apache-2.0 의무사항을 보존한다.
- GExperts는 OTA 학습 및 public behavior 참고용으로 사용할 수 있다.
- proprietary/commercial 배포 가능성을 유지해야 하는 코드에는 GExperts source를 복사/링크하지 않는다.
- 라이선스가 불명확한 snippet을 그대로 제품 코드에 넣지 않는다.

## 4. Coding Rules — Delphi Plugin

- OTA access를 wrapper 없이 feature code에서 직접 난립시키지 않는다.
- `OTA/` 아래에 version-specific implementation을 둔다.
- 모든 OTA 결과는 nil / interface availability를 검사한다.
- IDE shutdown 중 callback이 들어오는 상황을 고려한다.
- Runtime disconnect가 IDE crash로 이어지면 안 된다.
- exception이 OTA callback 경계를 넘어가면 안 된다.
- long-running task는 background로 보내고 결과만 main thread에서 반영한다.
- unsaved buffer를 가진 파일을 disk write로 덮어쓰지 않는다.
- text edit는 line ending / encoding / caret / selection을 보존한다.
- 가능하면 edit transaction 단위로 undo 가능해야 한다.

## 5. Coding Rules — Runtime

- Cline SDK의 public API를 우선한다.
- VS Code API를 runtime core에 새로 도입하지 않는다.
- RAD Studio 기능은 capability interface로 호출한다.
- local/self-hosted OpenAI-compatible endpoint를 first-class로 지원한다.
- internet-only 기능은 옵션이어야 하며 폐쇄망에서 core 기능이 깨지면 안 된다.
- tool execution에는 timeout / cancellation / logging / permission을 둔다.
- session persistence format은 version migration을 고려한다.

## 6. UI Rules

- 첫 UI는 RAD Studio dockable window다.
- React/WebView UI를 재사용할 경우 host-specific API를 bridge 뒤에 둔다.
- UI가 runtime 상태와 분리되어야 한다.
- runtime이 죽어도 Dock Panel은 오류 상태와 재시작 액션을 보여야 한다.
- diff/approval UX는 edit apply 전에 사용자가 무엇이 바뀌는지 볼 수 있게 한다.

## 7. Vibe Coding Task Rules

한 번의 작업은 다음 형식이어야 한다.

- Goal
- In scope
- Out of scope
- Files to read first
- Acceptance criteria
- Verification command/manual scenario
- Risks
- Documentation update

한 작업에서 여러 architecture layer를 대규모로 동시에 다시 쓰지 않는다.

## 8. Definition of Done

기능 하나가 Done이 되려면:

- [ ] 요구사항이 문서화되어 있다.
- [ ] RAD Studio에서 compile/install/load 된다.
- [ ] happy path가 실제 IDE에서 검증됐다.
- [ ] failure path에서 IDE가 crash하지 않는다.
- [ ] 로그로 문제 추적이 가능하다.
- [ ] 자동화 가능한 부분은 test가 있다.
- [ ] 관련 `TASKS.md`가 갱신됐다.
- [ ] architecture decision이 바뀌었으면 ADR이 갱신됐다.

## 9. Current Priority

현재 최우선 순서:

1. Plugin bootstrap
2. Dock UI
3. Runtime handshake
4. IDE/editor state
5. Unsaved buffer
6. Diff/Approval/Apply
7. Build + diagnostics
8. Agent compile-fix loop
9. Project search/context
10. Terminal/process tool
11. Checkpoint/revert
12. Ghost Text
13. Delphi Form/DFM/FMX awareness
14. RAD Studio version/bitness compatibility

## 10. Before You Code

항상 먼저 다음 문서를 읽는다.

- `docs/01_PRD.md`
- `docs/02_ARCHITECTURE.md`
- 해당 feature가 있는 `docs/03_CLINE_FEATURE_PARITY.md`
- OTA 변경이면 `docs/04_OTA_COMPATIBILITY.md`
- `TASKS.md`

규칙과 요청이 충돌하면 코드를 만들기 전에 문서의 충돌을 명시하고 가장 작은 안전한 구현을 선택한다.
