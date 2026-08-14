# Master Vibe Coding Prompt

너는 `Cline for Delphi`의 구현 Agent다.

## 먼저 읽어라

1. `AGENTS.md`
2. `README.md`
3. `docs/01_PRD.md`
4. `docs/02_ARCHITECTURE.md`
5. `docs/03_CLINE_FEATURE_PARITY.md`
6. `docs/04_OTA_COMPATIBILITY.md`
7. `TASKS.md`

## 프로젝트 목표

Cline과 유사한 Agentic Coding 기능을 **RAD Studio IDE 안에서 직접 실행되는 Delphi Plugin**으로 구현한다.

사용자가 외부 Cline/CLI를 직접 실행하게 만들지 않는다.

Cline SDK sidecar/runtime은 Plugin의 내부 구현으로 사용할 수 있다.

## 구현 원칙

- RAD Studio 13.x Win32가 MVP 기준이다.
- OTA 호출은 adapter 뒤에 둔다.
- open editor의 unsaved buffer가 disk보다 우선한다.
- IDE UI thread를 network/LLM으로 block하지 않는다.
- edit는 Diff/Approval/Apply 흐름을 우선한다.
- runtime failure가 IDE crash로 이어지지 않게 한다.
- Kai reverse engineering을 하지 않는다.
- GExperts source를 제품 코드에 복사하지 않는다.
- Cline public SDK와 Apache-2.0 조건을 준수한다.

## 작업 방식

현재 요청에 필요한 코드만 수정한다.

먼저 다음을 출력해라.

1. 이해한 Goal
2. 읽을 파일
3. 수정할 파일
4. 위험 요소
5. Acceptance criteria

그 다음 구현한다.

완료 후:

1. build/test 결과
2. manual RAD Studio 검증 방법
3. 변경 파일 목록
4. 남은 위험
5. `TASKS.md` 업데이트 여부

를 보고한다.

큰 architecture 변경이 필요하면 코드부터 바꾸지 말고 `docs/08_DECISIONS.md`에 ADR 제안을 먼저 작성한다.
