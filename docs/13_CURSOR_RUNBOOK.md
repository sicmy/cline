# Cursor Runbook — Cline for Delphi

## 1. Cursor에서 이 프로젝트를 여는 이유

Cursor는 이 프로젝트에서 특히 다음 작업에 적합하다.

- Cline upstream과 Delphi port 코드를 동시에 탐색
- React/WebView UI를 보면서 수정
- Cline VS Code host API와 Delphi host adapter를 side-by-side 비교
- small diff review
- interactive codebase search
- project Rules + Agent Skills + Plugins 조합

## 2. Superpowers 설치

Cursor Agent Chat에서:

```text
/add-plugin superpowers
```

또는 Cursor Marketplace에서 Superpowers를 설치한다.

Cursor 2.5+ 계열의 Plugin은 skills, subagents, MCP, hooks, rules를 한 패키지로 제공할 수 있다.

## 3. UI/UX Pro Max 설치

프로젝트 root:

```powershell
npm install -g uipro-cli
cd C:\work\cline-for-delphi
uipro init --ai cursor
```

이 Skill은 UI/UX 관련 요청에서 자동 활성화를 기대할 수 있다.

## 4. Cursor Project Rules

Starter Pack에 포함된:

```text
.cursor/rules/
```

를 유지한다.

핵심 rule:

- `00-project-constitution.mdc`
- `01-delphi-ota.mdc`
- `02-upstream-discipline.mdc`
- `03-ui-ux.mdc`

Cursor는 `AGENTS.md`도 읽을 수 있지만, path/scenario별 rule은 `.cursor/rules/*.mdc`에 둔다.

## 5. Cursor Custom Commands

Starter Pack에 포함:

```text
.cursor/commands/
├─ research-cline.md
├─ design-ui.md
├─ implement-slice.md
└─ sync-upstream.md
```

Agent Chat에서:

```text
/research-cline
/design-ui
/implement-slice
/sync-upstream
```

형태로 사용한다.

## 6. 첫 세션

Agent Chat:

```text
Use Superpowers.

Read:
@AGENTS.md
@docs/00_VIBE_CODING_GUIDE.md
@docs/01_PRD.md
@docs/02_ARCHITECTURE.md
@docs/03_CLINE_FEATURE_PARITY.md
@docs/04_OTA_COMPATIBILITY.md
@docs/08_DECISIONS.md

Do not write production code.

Analyze this Cline fork and validate the architecture for apps/delphi.
Use the current SDK-backed Cline runtime rather than legacy host-specific task internals where possible.

Output:
- architecture findings
- reuse boundaries
- minimum upstream modification points
- risks
- ADR changes if needed

Save to docs/architecture-review.md.
```

## 7. Cline upstream source 분석

가장 편한 방법:

```text
/research-cline
```

또는:

```text
Use Superpowers.
Analyze current Cline source for the "editor edit + diff + approval" capability.

Find:
- UI entry
- VS Code host API calls
- SDK/tool contracts
- protocol/event types
- tests
- Delphi replacement

Do not modify code.
Append only this capability to docs/CLINE_SOURCE_PORTING_MATRIX.md.
```

**전체 repo 분석을 한 prompt에 맡기지 않고 capability 단위로 반복하는 것을 권장한다.**

## 8. Kai → RAD Studio Dock UX

```text
/design-ui
```

추가 instruction:

```text
Use the installed UI/UX Pro Max skill.

Important:
This is a native desktop IDE dock panel, not SaaS/dashboard UI.

Reference publicly documented Kai interaction patterns and current Cline UX, then create an original Cline for Delphi layout.

Prioritize:
- dense keyboard-first workflow
- panel can dock right/left/bottom
- narrow width
- split Diff/Chat states
- compiler diagnostics visible without leaving task
- explicit tool approval
- runtime disconnected state
- RAD Studio theme integration
```

## 9. 구현

각 slice:

```text
/implement-slice prompts/01_BOOTSTRAP_PLUGIN.md
```

Cursor command가 argument를 자동 전달하지 않는 환경이면 command 호출 후 task file 이름을 추가로 적는다.

예:

```text
/implement-slice

Task file: prompts/03_EDITOR_CONTEXT.md
Execute only this slice.
```

## 10. Cursor CLI 사용

설치:

```bash
curl https://cursor.com/install -fsS | bash
```

Windows에서는 Cursor IDE를 주력으로 쓰고 CLI가 필요하면 공식 지원 환경(예: WSL)을 확인한 후 사용한다.

확인:

```bash
cursor-agent --version
```

실행:

```bash
cursor-agent
```

초기 prompt:

```bash
cursor-agent "Use Superpowers. Read AGENTS.md and docs/02_ARCHITECTURE.md. Analyze only; do not code."
```

세션 목록/재개:

```bash
cursor-agent ls
cursor-agent resume
```

## 11. Cursor에서 Review Loop

작은 구현 뒤:

```text
Review only the uncommitted diff.

Use Superpowers requesting-code-review.
Check:
- scope compliance
- OTA lifecycle/thread safety
- editor data-loss risk
- upstream Cline modification risk
- tests
- documentation drift

Do not make fixes yet.
Report severity-ranked findings.
```

그 다음 별도 turn에서:

```text
Use Superpowers receiving-code-review.
Evaluate each finding technically and implement only validated issues.
```

## 12. Cursor-specific 주의

- `.cursorrules`는 legacy이므로 새 규칙은 `.cursor/rules` 사용.
- `AGENTS.md`는 공통 project constitution으로 유지.
- UI/UX procedure는 항상-on rule로 크게 넣지 말고 Skill에 맡긴다.
- Cline upstream 파일을 여는 순간 관련 upstream discipline rule이 적용되도록 구성한다.
- Delphi 파일에는 OTA-specific rule이 자동 attach되도록 glob을 둔다.
