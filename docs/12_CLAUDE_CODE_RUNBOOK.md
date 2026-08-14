# Claude Code Runbook — Cline for Delphi

## 1. Windows 설치

PowerShell:

```powershell
irm https://claude.ai/install.ps1 | iex
```

확인/시작:

```powershell
claude
```

Native Windows에서는 Git for Windows 설치를 권장한다.

## 2. Superpowers 설치

Claude Code 안에서 공식 marketplace plugin:

```text
/plugin install superpowers@claude-plugins-official
```

대안으로 Superpowers marketplace를 직접 등록할 수도 있지만, 가능하면 official marketplace 설치를 우선한다.

## 3. UI/UX Pro Max 설치

Claude Code 안에서:

```text
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

또는 CLI installer:

```powershell
npm install -g uipro-cli
cd C:\work\cline-for-delphi
uipro init --ai claude
```

둘 중 하나만 사용해 중복 installation을 피한다.

## 4. 프로젝트 시작

```powershell
cd C:\work\cline-for-delphi
claude
```

이 프로젝트는 root `AGENTS.md`를 tool-neutral constitution으로 사용하고, `CLAUDE.md`는 Claude Code 진입점으로 사용한다.

## 5. 첫 메시지

```text
Use Superpowers.

Read CLAUDE.md, then AGENTS.md and the referenced project docs.

We are building Cline for Delphi:
a Cline-class agentic coding experience installed directly into RAD Studio as a native IDE plugin.

Do not code yet.

Start with Superpowers brainstorming and validate:
- product boundary
- Cline SDK reuse boundary
- RAD Studio OTA host boundary
- BPL vs sidecar runtime
- WebView docking architecture
- source-of-truth rules for unsaved buffers
- build/diagnostics loop
- upstream synchronization strategy

Write an architecture review document and stop for approval.
```

## 6. Cline 분석은 Explore/Subagents 적극 사용

Prompt:

```text
Use Superpowers.
Use isolated exploration/subagents where useful so the main context does not fill with repository archaeology.

Research current Cline upstream in parallel:

Researcher A:
- SDK/core/runtime/session/tools

Researcher B:
- apps/vscode host integration and WebView

Researcher C:
- edit/diff/approval/checkpoint flow

Researcher D:
- provider/settings/rules/skills/MCP

Researcher E:
- build/test/release/upstream directory conventions

Merge findings into:
docs/CLINE_SOURCE_PORTING_MATRIX.md

Do not implement anything in this session.
```

## 7. UI/UX 설계

Claude Code에서는 skills를 직접 slash로 호출할 수 있다.

```text
/superpowers:brainstorm
```

설치 방식에 따라 namespace가 다를 수 있으므로 `/help`로 실제 command를 확인한다.

UI 작업은 자연어로 ui-ux-pro-max가 auto-activate되도록 요청하거나 설치된 skill 이름을 직접 호출한다.

권장 prompt:

```text
Use Superpowers brainstorming and the installed UI/UX Pro Max skill.

This is an IDE product UX design task, not a website task.

Use publicly documented Kai UX as a reference for:
- dockable Agent Chat
- Ghost Text
- CodeInsight completion
- Suggestions panel
- file references
- compile/fix workflow

Use current Cline UX as a reference for:
- task conversation
- Plan/Act
- tool activity
- permission/approval
- diff
- provider/settings
- checkpoints
- queued prompts

Transform these into a RAD Studio-native docking UX.

Optimize for:
- 320–520 px dock widths
- desktop information density
- keyboard-first Delphi developers
- dark/light RAD Studio themes
- VCL-hosted TEdgeBrowser
- disconnected/reconnecting sidecar states
- build/compiler message visibility

Do not clone Kai branding, icons, or proprietary assets.

Deliver specs only:
docs/UI_UX_SPEC.md
docs/UI_STATE_MATRIX.md
docs/DESIGN_TOKENS.md
```

## 8. 구현 전 Plan

```text
Use Superpowers writing-plans.

Read:
- AGENTS.md
- approved architecture review
- CLINE_SOURCE_PORTING_MATRIX.md
- UI_UX_SPEC.md
- prompts/01_BOOTSTRAP_PLUGIN.md

Create a detailed implementation plan for Phase 0 only.

The plan must use small tasks with:
- exact file paths
- expected API/interface
- test or smoke verification
- rollback/checkpoint
- no work from Phase 1+

Save the plan under docs/plans/.
Do not implement until the plan is approved.
```

## 9. 구현 실행

```text
Use Superpowers executing-plans or subagent-driven-development.

Execute only the approved Phase 0 plan.
Run verification after every task.
Use code review between logical slices.
Do not proceed to runtime integration until plugin bootstrap exit criteria are proven in RAD Studio.
```

## 10. OTA 버그 디버깅

```text
Use Superpowers systematic-debugging.

Problem:
<symptom>

Expected:
<expected>

Observed evidence:
<logs/stack/manual reproduction>

Constraints:
- do not redesign IPC
- do not suppress exceptions without root cause
- do not disable notifier behavior as a workaround

Trace lifecycle and callback ordering first.
Produce the smallest fix plus a regression smoke scenario.
```

## 11. Claude Code session 유지

최근 대화 계속:

```powershell
claude -c
```

특정 세션 resume:

```powershell
claude -r "<session-id>" "Continue with the next approved task only."
```

긴 연구는 subagent로 보내고 main context에는 결과 문서만 남기는 것을 권장한다.
