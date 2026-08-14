# Architecture — Cline for Delphi

## 1. Architectural Goal

RAD Studio를 **Cline의 새로운 IDE host/client**로 만든다.

Cline의 Agent runtime/provider/tool orchestration을 최대한 재사용하면서 IDE-specific 부분을 RAD Studio OTA로 구현한다.

## 2. High-level Architecture

```text
┌──────────────────────────── RAD Studio ────────────────────────────┐
│                                                                   │
│  ClineForDelphi.bpl                                               │
│                                                                   │
│  ┌───────────────────────┐   ┌─────────────────────────────────┐  │
│  │ Dock UI / WebView     │   │ Delphi Host Capabilities       │  │
│  │ Chat / Diff / Approve │   │                                 │  │
│  └──────────┬────────────┘   │ EditorAdapter                   │  │
│             │                │ ProjectAdapter                  │  │
│             │                │ BuildAdapter                    │  │
│             │                │ DiagnosticAdapter               │  │
│             │                │ CommandAdapter                  │  │
│             │                │ DesignerAdapter                 │  │
│             │                └──────────────┬──────────────────┘  │
│             │                               │ OTA                 │
│             └───────────────┬───────────────┘                     │
│                             │                                     │
└─────────────────────────────┼─────────────────────────────────────┘
                              │
                       local IPC/WebSocket
                              │
                              ▼
┌──────────────────── Cline for Delphi Runtime ─────────────────────┐
│                                                                  │
│  Cline SDK                                                       │
│  ├─ @cline/core                                                  │
│  ├─ @cline/agents                                                │
│  ├─ @cline/llms                                                  │
│  └─ @cline/shared                                                │
│                                                                  │
│  session / approvals / tools / rules / skills / MCP             │
│  event streaming / persistence / provider abstraction            │
└─────────────────────────────┬────────────────────────────────────┘
                              │
                ┌─────────────┼────────────────┐
                ▼             ▼                ▼
            SaaS LLM       Internal API    Ollama/vLLM/etc.
```

## 3. 왜 Sidecar Runtime인가

Delphi IDE process 안에 Node/V8/Cline runtime 전체를 직접 embed하지 않는다.

이유:

- IDE crash isolation
- Win32/Win64 IDE와 runtime architecture 분리
- Cline SDK 업데이트 독립성
- network/LLM 작업의 UI thread 분리
- runtime restart 가능
- 로그 및 troubleshooting 분리

**중요:** Sidecar는 별도 제품이 아니다. Plugin installer가 함께 배포하고 Plugin이 lifecycle을 관리한다.

## 4. Cline Hub/Spoke 활용

현재 Cline SDK는 production architecture로 hub/spoke/client 모델을 제공한다.

개념적으로:

```text
Delphi Plugin = Client
Cline Hub     = Coordinator
Cline Spoke   = Agent Worker
```

Delphi Client가 다음 capability를 광고한다.

```text
ide.get-state
editor.get-active
editor.read-buffer
editor.get-selection
editor.open-file
editor.apply-patch
diff.reveal
project.list-files
project.search
build.compile
build.rebuild
diagnostics.get
command.execute
designer.inspect
```

Agent runtime은 OTA를 알 필요가 없다.

## 5. Native Plugin Layers

권장 소스 구조:

```text
radstudio/
├─ Package/
│  ├─ ClineForDelphi.dpk
│  └─ ClineForDelphi.dproj
│
├─ Core/
│  ├─ Cline.Expert.pas
│  ├─ Cline.Lifecycle.pas
│  ├─ Cline.Settings.pas
│  └─ Cline.Logging.pas
│
├─ UI/
│  ├─ Cline.DockForm.pas
│  ├─ Cline.WebView.pas
│  ├─ Cline.DiffView.pas
│  └─ Cline.Actions.pas
│
├─ Host/
│  ├─ Cline.Host.Intf.pas
│  ├─ Cline.Host.Registry.pas
│  └─ Cline.Host.Dispatcher.pas
│
├─ OTA/
│  ├─ Cline.OTA.Common.pas
│  ├─ Cline.OTA.Editor.Intf.pas
│  ├─ Cline.OTA.Editor.Rad13.pas
│  ├─ Cline.OTA.Editor.Rad12.pas
│  ├─ Cline.OTA.Project.pas
│  ├─ Cline.OTA.Build.pas
│  ├─ Cline.OTA.Diagnostics.pas
│  └─ Cline.OTA.Designer.pas
│
└─ IPC/
   ├─ Cline.Protocol.pas
   ├─ Cline.Transport.pas
   └─ Cline.RuntimeProcess.pas
```

## 6. Runtime Layers

```text
runtime/
├─ src/
│  ├─ main.ts
│  ├─ cline/
│  │  ├─ core.ts
│  │  ├─ session.ts
│  │  └─ providers.ts
│  ├─ host/
│  │  ├─ capabilities.ts
│  │  └─ delphi-client.ts
│  ├─ protocol/
│  └─ logging/
└─ package.json
```

Cline upstream 전체 VS Code extension을 그대로 embedding하기보다 **public SDK packages + 필요한 UI/behavior를 선택적으로 reuse**하는 전략을 우선한다.

## 7. Editor Source of Truth

가장 중요한 규칙:

```text
read(file)
   │
   ├─ RAD Studio에서 열려 있음?
   │       │
   │       ├─ YES → editor buffer
   │       └─ NO  → filesystem
```

Agent가 열린 파일의 disk version을 읽으면 사용자의 저장되지 않은 변경을 잃거나 잘못된 patch를 만들 수 있다.

## 8. Edit Flow

```text
Agent proposes change
      ↓
runtime creates patch
      ↓
Plugin asks current editor revision/hash
      ↓
Diff preview
      ↓
Approval
      ↓
Revalidate base revision
      ↓
Apply to editor buffer
      ↓
Preserve caret/selection
      ↓
Undo transaction/checkpoint
```

base revision이 바뀌면 자동 apply하지 않고 rebase/recompute한다.

## 9. Build/Fix Flow

```text
Agent
 ↓
build.compile
 ↓
OTA compile service
 ↓
compiler messages
 ↓
normalized diagnostics
 ↓
Agent
 ↓
read relevant editor buffer
 ↓
propose patch
 ↓
approval/apply
 ↓
compile again
```

무한 루프를 막기 위해 기본 max iteration을 둔다.

## 10. Threading

### IDE main thread

- OTA interface access
- VCL UI
- editor modification
- actions/menu
- dock form
- designer manipulation

### background / runtime

- LLM calls
- code reasoning
- file indexing
- network
- model discovery
- long process monitoring

Plugin은 UI thread에서 synchronous LLM/HTTP wait를 하지 않는다.

## 11. IPC Requirements

- protocol version
- request id
- cancellation
- timeout
- event streaming
- reconnect
- capability discovery
- runtime version
- IDE version/bitness
- error classification

예:

```json
{
  "protocolVersion": 1,
  "id": "req-123",
  "method": "editor.readBuffer",
  "params": {
    "file": "Unit1.pas"
  }
}
```

## 12. Compatibility Boundary

version-specific OTA는 아래 계층 밖으로 새지 않는다.

```text
Feature
  ↓
IClineEditorHost
  ↓
Rad13EditorHost / Rad12EditorHost
  ↓
ToolsAPI
```

## 13. Architecture Decisions

### ADR-01
Product UX는 native RAD Studio Plugin이다.

### ADR-02
Cline runtime은 process isolation을 허용한다.

### ADR-03
open editor buffer가 disk보다 authoritative하다.

### ADR-04
RAD 13.x Win32를 첫 integration target으로 하고 Win64/12.x를 adapter 방식으로 추가한다.

### ADR-05
GExperts source는 proprietary 가능성이 있는 product code에 복사하지 않는다.

### ADR-06
Kai reverse engineering은 하지 않는다.
