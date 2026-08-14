# RAD Studio OTA Compatibility Strategy

> 이 문서는 구현 전에 실제 설치된 RAD Studio의 `ToolsAPI.pas` 및 관련 unit과 함께 검증해야 한다.

## 1. 중요한 버전 흐름

### RAD Studio 11.3

공식 문서상 11.3부터 Code Editor를 customize하기 위한 comprehensive ToolsAPI 세트가 제공되기 시작했다.

이 시점을 legacy 하한 후보로 본다.

### RAD Studio 12.x

11.3에서 시작된 modern Code Editor ToolsAPI를 기반으로 Agent 구현에 필요한 editor buffer / paint / event 기능을 사용할 수 있다.

12.3에서는 64-bit IDE의 initial release가 추가되었지만 32-bit IDE와 완전한 feature parity가 아니었다.

### RAD Studio 13.x

Code Editor API가 더 강화되었고 `INTACodeEditorEvents370` 계열을 이용해 key/caret/mouse 관련 이벤트를 더 직접적으로 다룰 수 있다.

Ghost Text의 Tab accept / Esc cancel 같은 UX에 유리하다.

## 2. Product Support Plan

| RAD Studio | IDE bitness | Strategy | Priority |
|---|---|---|---:|
| 13.x | Win32 | Primary MVP | P0 |
| 13.x | Win64 | Native follow-up | P1 |
| 12.3 | Win32 | Compatibility | P2 |
| 12.3 | Win64 | Feasibility first | P2/P3 |
| 12.0–12.2 | Win32 | Compatibility | P2 |
| 11.3 | Win32 | Optional legacy | P3 |

## 3. Editor Capability Matrix

정확한 minor release별 signature는 build-time 확인이 필요하지만 설계 기준은 다음과 같다.

| Capability | 11.3 | 12.x | 13.x |
|---|---:|---:|---:|
| Active editor/module | Yes | Yes | Yes |
| Buffer read/write | Yes | Yes | Yes |
| Editor paint hooks | Yes | Yes | Yes |
| Mouse/editor events | Yes | Yes | Yes |
| Modern code editor services | Yes | Yes | Yes |
| Direct key event handling | fallback/limited | fallback/limited | Strong |
| Caret-specific event | fallback/poll/event mix | fallback/poll/event mix | Strong |
| Mouse handling interception | version-specific | version-specific | Strong |
| Win64 IDE | No | 12.3 initial | Yes |

## 4. Interface Boundary

Feature code에서 특정 OTA version interface를 직접 QueryInterface하지 않는다.

```text
IEditorHost
├─ GetActiveDocument
├─ ReadBuffer
├─ ApplyEdits
├─ GetSelection
├─ GetCaret
├─ SubscribeChanges
├─ SubscribeInput
├─ PaintOverlay
└─ ShowLocation
```

구현:

```text
TRad13EditorHost
TRad12EditorHost
TRad113EditorHost
```

## 5. Ghost Text Compatibility

### RAD 13

권장:

- editor paint callback
- key down/up
- caret event
- interceptable mouse event

### RAD 12/11.3

fallback 후보:

- paint callback
- editor change event
- IDE key binding/action hook
- caret state sampling on editor events
- non-invasive accept command

**원칙:** 구버전 때문에 RAD 13 구현을 약화하지 않는다. compatibility adapter에서 별도 workaround를 둔다.

## 6. Win32 / Win64 Plugin

RAD Studio IDE bitness와 design-time BPL bitness가 일치해야 한다.

권장:

```text
common Delphi sources
     │
     ├─ package-rad13-win32
     ├─ package-rad13-win64
     └─ package-rad12-win32
```

Agent runtime은 별도 process이므로 IDE bitness와 독립적으로 x64 runtime 하나로 유지할 수 있다.

## 7. OTA Spike Tests

각 target IDE에서 구현 전에 아래를 작은 test expert로 검증한다.

### S1 — Lifecycle
- register expert
- add/remove notifier
- IDE shutdown
- package unload

### S2 — Editor read
- ASCII
- Korean UTF-8/Unicode text
- CRLF
- large unit
- unsaved changes

### S3 — Editor write
- insertion
- replacement
- undo
- caret
- selection
- modified flag

### S4 — Events
- typing
- Tab
- Esc
- caret move
- mouse click
- scroll
- editor switch

### S5 — Build
- compile success
- syntax error
- multi-error
- project switch
- cancel

## 8. Compatibility Rule

지원 여부는 "compile된다"가 아니라 다음 기준으로 결정한다.

```text
Plugin load
+ editor safety
+ diff apply
+ build diagnostics
+ clean shutdown
= supported
```
