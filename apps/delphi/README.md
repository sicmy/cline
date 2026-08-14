# apps/delphi

Delphi product code stays here. Do not put RAD Studio / OTA / WebView host code into Cline SDK or `apps/vscode`.

Layout:

```text
apps/delphi/
├─ radstudio/   # BPL, OTA, dock panel
├─ runtime/     # sidecar host adapter
├─ webview/     # dock UI
├─ protocol/    # BPL ↔ runtime contract
└─ docs/        # host-local notes
```

---

# Cline for Delphi — Vibe Coding Starter Pack

> 목표: **Cline과 같은 Agentic Coding 경험을 RAD Studio IDE 안에서 직접 제공하는 Delphi IDE Plugin**을 만든다.

이 저장소의 제품 방향은 "외부 Cline/CLI가 Delphi를 조작하는 도구"가 아니다.

사용자 경험은 다음과 같아야 한다.

```text
RAD Studio
├─ Cline Dock Panel
├─ Chat / Plan / Act
├─ Diff / Approval
├─ Agent Session
├─ Editor Context
├─ Build / Diagnostics
├─ Ghost Text
└─ Delphi-aware Tools
```

Agent runtime이 별도 프로세스로 실행되더라도 이는 **Plugin 내부 구현 세부사항**이다. 사용자는 RAD Studio에 설치한 `Cline for Delphi`만 사용한다.

## 핵심 설계

```text
┌──────────────────────── RAD Studio ─────────────────────────┐
│                                                            │
│  ClineForDelphi.bpl                                        │
│   ├─ Dock UI (TEdgeBrowser / WebView2)                     │
│   ├─ OTA Host Adapter                                      │
│   ├─ Editor / Project / Build / Diagnostics / Designer     │
│   └─ Local Runtime Client                                  │
│                      │                                     │
└──────────────────────┼─────────────────────────────────────┘
                       │ localhost IPC / WebSocket
                       ▼
┌──────────────── Cline for Delphi Runtime ──────────────────┐
│  @cline/core / @cline/agents / @cline/llms / shared        │
│  session / tools / approvals / rules / skills / MCP        │
│  provider / checkpoints / event streaming                  │
└────────────────────────────────────────────────────────────┘
```

## Vibe Coding의 핵심 원칙

1. **큰 기능을 한 번에 만들지 않는다.**
2. 매 작업은 RAD Studio에서 눈으로 검증할 수 있는 **세로 슬라이스(vertical slice)** 로 끝낸다.
3. AI Agent가 작업을 시작하기 전에 `AGENTS.md`와 관련 `docs/` 문서를 읽게 한다.
4. OTA 호출은 RAD Studio UI thread 규칙을 지킨다.
5. 디스크 파일보다 **열려 있는 IDE editor buffer를 우선**한다.
6. Agent가 수정할 때는 가능한 한 **Diff → Approval → Apply** 흐름을 거친다.
7. Cline은 Agent Engine과 UX의 기능 기준으로 사용한다.
8. GExperts는 OTA 구현 패턴의 참고 자료로만 사용하고, 라이선스가 허용되지 않는 제품에서는 소스를 복사하지 않는다.
9. Kai 바이너리의 디컴파일/역공학을 프로젝트 방법론으로 사용하지 않는다.
10. 한 단계가 빌드/스모크 테스트를 통과한 뒤 다음 단계로 이동한다.

## 권장 문서 읽기 순서

1. `AGENTS.md`
2. `docs/00_VIBE_CODING_GUIDE.md`
3. `docs/01_PRD.md`
4. `docs/02_ARCHITECTURE.md`
5. `docs/03_CLINE_FEATURE_PARITY.md`
6. `docs/04_OTA_COMPATIBILITY.md`
7. `docs/05_ROADMAP.md`
8. `TASKS.md`

## 첫 시작

처음에는 `prompts/01_BOOTSTRAP_PLUGIN.md`부터 실행한다.

MVP의 첫 성공 조건은 **RAD Studio 13.x에서 Plugin이 로딩되고, Dock Panel이 열리고, Runtime 상태가 표시되는 것**이다.

그다음 Active Editor → Unsaved Buffer → Diff Edit → Build/Fix Loop 순서로 기능을 쌓는다.

## 기본 지원 전략

- Primary: RAD Studio 13.x / Win32 IDE
- Next: RAD Studio 13.x / Win64 IDE
- Compatibility: RAD Studio 12.x / Win32 IDE
- Legacy optional: RAD Studio 11.3+

버전 호환성은 `docs/04_OTA_COMPATIBILITY.md`에서 관리한다.

## Reference date

이 문서 팩의 외부 기술 정보는 **2026-08-14** 기준으로 확인했다.
## 2026-08-14 Runbook Extension

이 Starter Pack에는 이제 Codex / Claude Code / Cursor용 개발 운영 가이드가 포함되어 있다.

- `docs/10_DEVELOPMENT_RUNBOOK_OVERVIEW.md`
- `docs/11_CODEX_RUNBOOK.md`
- `docs/12_CLAUDE_CODE_RUNBOOK.md`
- `docs/13_CURSOR_RUNBOOK.md`
- `docs/14_CLINE_FORK_UPSTREAM_SYNC.md`
- `docs/15_KAI_TO_DELPHI_UI_UX.md`
- `docs/16_DELPHI_CLINE_SYSTEM_PROMPT.md`
- `docs/17_SKILLS_SETUP.md`
- `docs/18_MASTER_SEQUENCE.md`
- `CLAUDE.md`
- `.cursor/rules/`
- `.cursor/commands/`

가장 먼저 `docs/18_MASTER_SEQUENCE.md`를 읽고, 사용하는 도구별 Runbook을 따른다.
