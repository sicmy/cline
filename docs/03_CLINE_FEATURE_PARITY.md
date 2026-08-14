# Cline Feature Parity Map

> 목적: Cline 기능을 "재사용 / Delphi adapter / Delphi 신규구현 / 후순위"로 분류한다.

## 1. Legend

- **Reuse**: Cline SDK/runtime을 그대로 활용
- **Adapt**: Cline behavior는 유지하고 RAD Studio host adapter 구현
- **Rebuild UI**: UI host 차이 때문에 새 bridge/UI 필요
- **Delphi+**: Delphi 전용 추가 가치
- **Defer**: MVP 이후

## 2. Core Agent Features

| Capability | Cline for Delphi | Priority | Notes |
|---|---|---:|---|
| Chat streaming | Reuse + UI bridge | P0 | SDK event stream |
| Session/history | Reuse | P0 | local persistence |
| Agent loop | Reuse | P0 | SDK |
| Plan/Act model | Reuse/UX adapt | P0 | Cline workflow 유지 |
| Cancellation | Reuse + bridge | P0 | IDE cancel action |
| Token/usage display | Reuse | P1 | UI |
| Provider abstraction | Reuse | P0 | SaaS/local |
| OpenAI-compatible | Reuse | P0 | 폐쇄망 핵심 |
| Rules | Reuse | P1 | project rules |
| Skills | Reuse | P1 | Delphi skill 추가 가능 |
| MCP | Reuse | P1 | optional external tools |
| Multi-agent | Reuse/Defer | P2 | 제품 성숙 후 |
| scheduled agents | Defer | P3 | IDE core 아님 |
| connectors | Defer | P3 | IDE core 아님 |

## 3. Workspace / File Features

| Capability | Strategy | Priority |
|---|---|---:|
| file list | Adapt | P0 |
| read file | Adapt, buffer-first | P0 |
| write/edit | Adapt, editor-first | P0 |
| multi-file edit | Adapt | P1 |
| search text/files | Reuse + workspace adapter | P0 |
| ignore rules | Reuse/adapt | P1 |
| open file in IDE | Adapt | P0 |
| current file context | Delphi host | P0 |
| open tabs/context | Delphi host | P0 |
| selection/caret | Delphi host | P0 |

## 4. Edit UX

| Capability | Strategy | Priority |
|---|---|---:|
| proposed diff | Rebuild UI/Adapt | P0 |
| accept/reject | Rebuild UI | P0 |
| auto-approve | Reuse policy + host | P1 |
| checkpoint | Reuse + host integration | P1 |
| revert | Reuse + editor/git integration | P1 |
| diagnostics after edit | Delphi adapter | P0 |

## 5. Terminal / Commands

VS Code의 integrated terminal과 RAD Studio가 동일하지 않으므로 Cline의 "shell tool" 개념은 유지하되 구현을 분리한다.

P0:

```text
command.execute
├─ executable
├─ args
├─ cwd
├─ env whitelist
├─ timeout
├─ stdout/stderr stream
└─ cancel
```

향후 IDE-specific build는 shell이 아니라 `build.compile` capability를 우선한다.

## 6. Build / Diagnostics

| Capability | Strategy |
|---|---|
| linter/compiler errors | Delphi OTA diagnostics |
| build | Delphi OTA build |
| rebuild | Delphi OTA build |
| navigate error | IDE host |
| auto fix loop | Cline agent + Delphi build tools |

이 영역이 Cline for Delphi의 핵심 차별점이다.

## 7. UI

| Cline VS Code UX | Delphi 대응 |
|---|---|
| sidebar/webview | dockable form + TEdgeBrowser/WebView2 |
| extension messages | JS ↔ Delphi bridge |
| VS Code theme vars | RAD theme → CSS vars |
| VS Code commands | RAD action/menu |
| VS Code diff | Delphi custom diff / editor integration |
| settings UI | WebView + native persisted settings |
| notifications | RAD notification/status UI |

## 8. Inline / Completion

Cline core parity와 별도로 Kai/Copilot 수준 UX를 위한 확장 기능.

- Ghost Text
- Tab accept
- Esc cancel
- completion debounce
- prefix/suffix context
- inline diff/decorations
- optional FIM-specific provider

이 기능은 P1/P2로 둔다. 먼저 Agent edit/build loop를 안정화한다.

## 9. Delphi-specific Capabilities

Cline upstream에는 없는 영역.

### Project

- active `.dproj`
- `.groupproj`
- target platform
- configuration
- defines
- search/library paths (노출 가능한 범위)
- packages

### Language

- unit/interface/implementation
- uses
- class/method
- symbol context
- compiler diagnostics

### Forms

- `.pas ↔ .dfm`
- `.pas ↔ .fmx`
- components
- properties
- events
- inherited forms

### IDE

- unsaved edit buffer
- design-time Form Designer
- RAD messages
- debugger state

## 10. Cline Source Analysis Checklist

Cline upstream을 분석할 때 각 feature마다 기록:

```text
Feature:
Entry UI:
VS Code APIs:
Core SDK APIs:
Persistence:
Tool schema:
Approval behavior:
Events:
Delphi replacement:
Can reuse source?:
Tests to port:
```

## 11. 기능 우선순위 원칙

"전체 Cline 기능"을 목표로 하되 구현 순서는 다음과 같다.

```text
Agent usefulness
  > Editor safety
  > Build feedback
  > Session/product UX
  > Advanced Cline parity
  > Inline completion
  > Designer automation
```
