# Kai / Cline → Cline for Delphi UI/UX Translation Guide

## 1. 원칙

Kai를 "복제"하지 않는다.

공개적으로 확인 가능한 interaction pattern을 분석하고 Cline의 UX와 결합해 **독자적인 RAD Studio-native UX**를 만든다.

## 2. Public Kai Reference Features

공개 문서상 Kai에서 참고할 수 있는 주요 UX:

- dockable Agent Chat
- Ghost Text
- Tab accept / Esc dismiss
- CodeInsight completion
- Suggestions panel
- multiple suggestion alternatives
- project file reference
- model selection
- compile / diagnostics / fix workflow
- UI/form generation request
- IDE 내부 작업 흐름

## 3. Cline에서 가져올 UX

- conversation/task timeline
- reasoning/plan separation
- tool call activity
- human-in-the-loop approval
- edit diff
- terminal/command activity
- checkpoint/revert
- settings/provider model selection
- rules/skills/MCP customization
- queued prompts
- cancellation

## 4. RAD Studio Native Transformation

### Main Dock Panel

```text
┌────────────────────────────────┐
│ Cline                    ●     │
│ [model ▼]   [Plan|Act]   [...] │
├────────────────────────────────┤
│                                │
│ conversation                   │
│                                │
│  User                          │
│  Compile and fix errors        │
│                                │
│  Cline                         │
│  ● Reading project             │
│  ✓ Compile                     │
│  ! 2 compiler errors           │
│  ● Proposing edit              │
│                                │
│ ┌────────────────────────────┐ │
│ │ Unit1.pas        -2 +3     │ │
│ │ [View Diff]               │ │
│ └────────────────────────────┘ │
│                                │
├────────────────────────────────┤
│ @ file   / command             │
│ Ask Cline...                   │
│                    [Send]      │
└────────────────────────────────┘
```

## 5. Dock Width Modes

### Compact — 280–360

- conversation
- compact tool rows
- Diff는 modal/secondary view
- labels 최소화

### Standard — 360–520

- 기본 권장
- inline tool cards
- expandable diagnostics
- provider/model display

### Wide / Bottom Dock

- split chat + diff
- compiler diagnostics table
- multi-file changes

## 6. Main Views

1. Chat
2. Diff Review
3. Suggestions
4. History
5. Settings
6. MCP/Tools
7. Runtime Diagnostics

전체를 tab으로 상시 노출하지 않는다.
자주 쓰는 Chat 중심으로 두고 secondary navigation 사용.

## 7. Tool Activity Card

```text
✓ Read Unit1.pas
✓ Search "TCustomer"
● Compile ERP.dproj
! Compiler errors (2)
● Edit CustomerForm.pas
```

Tool detail은 expand 가능.

Approval 필요 시:

```text
┌ Change requested ──────────────┐
│ CustomerForm.pas               │
│ +12 -4                         │
│                                │
│ [Review Diff]                  │
│                                │
│ [Reject]          [Approve]    │
└────────────────────────────────┘
```

## 8. Compiler Diagnostics UX

일반 shell text로 보여주지 않는다.

```text
Build failed · 2 errors · 1 warning

E2003  CustomerForm.pas:184
Undeclared identifier 'CustNm'

[Open] [Ask Cline to fix]
```

Agent가 자동 fix loop 중이면:

```text
Attempt 1/3
Compile → 2 errors
Patch → approved
Compile → 1 error
...
```

## 9. Ghost Text

RAD Studio editor 안에서:

- faint/non-destructive overlay
- actual buffer와 분리
- Tab accept
- Esc dismiss
- caret/file change 시 invalidate
- streaming 중 stale completion 금지

Chat Dock과 Ghost Text를 하나의 "상태"로 강하게 결합하지 않는다.
Inline completion provider와 Agent Chat provider를 별도로 설정할 수 있게 고려한다.

## 10. Suggestions Panel

Kai public UX의 multiple alternatives 개념은 유용하다.

Cline for Delphi 버전:

```text
Suggestions

[1] Minimal fix
    ...
    [Insert] [Copy] [Explain]

[2] Safer refactor
    ...
    [Insert] [Copy] [Explain]

[Refresh]
```

MVP 이후.

## 11. Native IDE Feel

웹 dashboard처럼 보이면 안 된다.

규칙:

- 작은 corner radius
- 과도한 card stacking 금지
- RAD Studio font/density 존중
- theme CSS vars를 IDE theme에서 주입
- keyboard shortcut 적극 사용
- hover animation 최소화
- build/compile state는 desktop toolwindow처럼 명확하게 표시
- narrow width에서 icon-only action 허용

## 12. Settings IA

```text
Cline for Delphi
├─ General
├─ Models
│  ├ Agent Chat
│  └ Inline Completion
├─ Agent
│  ├ Approval
│  ├ Auto approve
│  └ Max fix iterations
├─ Editor
│  ├ Ghost Text
│  └ Suggestions
├─ Tools / MCP
├─ Runtime
└─ Privacy / Logs
```

## 13. Offline UX

폐쇄망 환경에서는 "Cloud login required"가 제품 중심이 되면 안 된다.

첫 실행:

```text
Choose Provider

○ Internal OpenAI-compatible
○ Ollama
○ vLLM
○ Anthropic
○ OpenAI
...
```

Internal endpoint를 first-class로 취급.

## 14. UI/UX Agent Prompt

```text
Use Superpowers brainstorming and UI/UX Pro Max.

You are designing a native developer tool window inside RAD Studio.

Do not create a generic SaaS dashboard.

Use publicly documented Kai patterns only as interaction references.
Use Cline as the feature/agent UX baseline.

For every screen, specify:
- user goal
- information hierarchy
- keyboard interaction
- narrow/standard/wide dock behavior
- loading state
- error state
- disconnected state
- permission state
- RAD theme behavior
- implementation feasibility with WebView2 + Delphi host bridge

Produce original Cline for Delphi UX.
```
