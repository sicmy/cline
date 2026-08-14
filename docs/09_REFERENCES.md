# References — Verified 2026-08-14

## Cline

### Main repository
https://github.com/cline/cline

확인 사항:

- Cline은 IDE/terminal coding agent.
- VS Code extension, JetBrains plugin, CLI, SDK를 동일 agent engine 계열로 제공.
- repository는 Apache-2.0.
- Rules/Skills/MCP/provider/local model 등을 제공.

### SDK README
https://github.com/cline/cline/blob/main/sdk/README.md

확인 사항:

- `@cline/core`
- `@cline/agents`
- `@cline/llms`
- `@cline/shared`
- custom tools / events / ClineCore
- IDE integration에 사용할 수 있는 public SDK

### SDK Hub-Spoke Architecture
https://docs.cline.bot/sdk/architecture/hub-spoke

확인 사항:

- hub / spoke / client 분리
- custom client가 capability를 등록
- capability 예로 open-file / reveal-diff / run-build 등 제시
- process isolation
- WebSocket 기반 client 연결

## RAD Studio

### ToolsAPI Support for Code Editor — Florence
https://docwiki.embarcadero.com/RADStudio/Florence/en/ToolsAPI_Support_for_the_Code_Editor

확인 사항:

- RAD Studio 11.3부터 comprehensive Code Editor ToolsAPI
- editor paint/state/events
- Florence의 key event 관련 API

### INTACodeEditorEvents370
https://docwiki.embarcadero.com/Libraries/Florence/en/ToolsAPI.Editor.INTACodeEditorEvents370

### RAD Studio 12.3 — 64-bit IDE
https://docwiki.embarcadero.com/RADStudio/Athens/en/64-bit_IDE

확인 사항:

- 12.3에서 64-bit IDE initial release
- 당시 32-bit IDE와 완전한 feature parity가 아님

## GExperts

### Open Tools API FAQ
https://www.gexperts.org/open-tools-api-faq/

OTA expert/wizard 및 ToolsAPI 학습 참고.

### License
https://gexperts.github.io/license/

### Developer FAQ
https://www.gexperts.org/developer-faq/

주의:

- GExperts source code의 commercial/proprietary 사용에는 제한이 있다.
- 제품 코드에 복사하기 전에 license 검토가 필요하다.

## Implementation Rule

문서와 public API는 참고하되, 실제 지원할 RAD Studio 버전의 설치 디렉터리에 포함된 `ToolsAPI.pas` 및 관련 interface 정의를 build-time source of truth로 확인한다.
