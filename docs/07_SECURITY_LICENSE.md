# Security & License Guardrails

## 1. Legal Development Boundary

이 프로젝트는 공개 API와 공개 오픈소스를 이용한 독립 구현을 원칙으로 한다.

하지 않는다:

- Kai binary decompilation
- protected prompt extraction
- proprietary implementation copying
- license 우회

## 2. Cline

Cline repository/SDK는 현재 Apache License 2.0으로 공개되어 있다.

재사용 시:

- LICENSE 보존
- NOTICE가 있다면 요구사항 확인
- 수정한 파일/배포물의 attribution 검토
- third-party dependencies는 각각 별도 license inventory 유지

실제 release 전에는 dependency SBOM/license scan을 수행한다.

## 3. GExperts

GExperts는 OTA 구현 사례를 이해하는 좋은 참고 자료지만 자체 license 조건을 가진다.

특히 공개된 GExperts license/Developer FAQ에는 source code를 proprietary/commercial 제품에 사용하는 것에 제한이 명시되어 있다.

따라서 이 프로젝트가 commercial/proprietary 가능성을 유지해야 한다면:

- GExperts source code copy 금지
- GExperts unit linking 금지
- public behavior, OTA API pattern, documentation만 참고
- 필요한 helper는 독립 구현

## 4. Credentials

보호 대상:

- OpenAI/Anthropic/etc. API keys
- internal gateway token
- proxy credentials
- MCP credentials

규칙:

- source/config plain text commit 금지
- log에 credential 금지
- UI에서 mask
- secure local storage 사용
- export diagnostics에서 secret redaction

## 5. Agent Permissions

Tool을 최소 위험 등급으로 구분한다.

### Read

자동 허용 가능:

- project info
- editor read
- search
- diagnostics

### Write

기본 approval:

- editor edit
- new file
- delete/rename
- designer edit

### Execute

기본 approval:

- process command
- build
- tests
- scripts

### High Risk

명시 approval:

- delete tree
- registry
- package install
- deploy
- DB mutation
- credential access

## 6. Closed-network Requirement

core workflow는 다음 환경에서도 동작해야 한다.

```text
RAD Studio
 + Plugin
 + bundled runtime
 + internal/OpenAI-compatible LLM
```

외부 SaaS가 없어도:

- chat
- project context
- edit
- diff
- build
- diagnostics
- rules
- local MCP

가 동작해야 한다.

## 7. Logging

기본적으로 source 전체를 로그에 남기지 않는다.

로그:

- request id
- tool name
- duration
- result status
- file path (configurable)
- error category

선택적 debug 모드에서만 payload를 기록하고 redaction을 적용한다.
