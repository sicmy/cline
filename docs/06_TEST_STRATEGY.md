# Test Strategy

## 1. Test Pyramid

이 프로젝트는 일반 library보다 **IDE integration smoke test** 비중이 높다.

```text
          Manual IDE E2E
        /                \
    Host Integration Tests
   /                      \
Protocol / Runtime Unit Tests
```

## 2. Runtime Tests

자동화 우선:

- protocol serialization
- version negotiation
- tool dispatch
- cancellation
- timeout
- approval state
- session persistence
- provider configuration
- patch generation/validation
- diagnostics normalization
- Cline SDK integration

## 3. Delphi Unit Tests

가능한 순수 logic을 OTA에서 분리한다.

- path normalization
- edit range conversion
- line/column mapping
- encoding
- protocol DTO
- diff/patch validation
- diagnostic parser
- version capability selection

## 4. OTA Integration Harness

실제 OTA를 wrapper 뒤에 두고 fake host를 제공한다.

```text
IClineEditorHost
├─ TRadEditorHost
└─ TFakeEditorHost
```

Runtime과 대부분의 edit logic은 Fake로 자동 테스트한다.

## 5. Manual IDE Matrix

각 release candidate:

| Scenario | RAD13 Win32 | RAD13 Win64 | RAD12 Win32 |
|---|---:|---:|---:|
| install plugin | Required | Required | later |
| load/unload | Required | Required | later |
| open dock | Required | Required | later |
| runtime restart | Required | Required | later |
| unsaved buffer | Required | Required | later |
| diff apply | Required | Required | later |
| undo | Required | Required | later |
| compile success | Required | Required | later |
| compile error | Required | Required | later |
| IDE shutdown | Required | Required | later |

## 6. Editor Safety Cases

필수 fixture:

- empty unit
- very large unit
- Unicode/Korean comments
- CRLF
- modified unsaved file
- readonly file
- external disk modification
- same file multiple views
- editor switch during LLM response
- user types while patch is pending

## 7. Patch Race Test

```text
Agent reads revision A
 ↓
User edits buffer → revision B
 ↓
Agent returns patch for A
 ↓
Plugin must NOT blindly apply
```

Expected:

- stale revision detect
- rebase or ask Agent to recompute
- user text preserved

## 8. Build Loop Tests

### Case 1
single syntax error

### Case 2
two dependent errors

### Case 3
Agent fix creates new error

### Case 4
build hangs/cancel

### Case 5
project switched during build

### Case 6
compiler message references generated unit

## 9. Crash Safety

항상 테스트:

- runtime killed
- WebView process killed
- IDE exits while request pending
- notifier called after teardown begins
- exception in OTA adapter
- malformed runtime message
- unsupported protocol version

Expected:

> 기능 실패는 허용하지만 RAD Studio crash는 허용하지 않는다.

## 10. Definition of Supported IDE

다음이 모두 통과해야 지원으로 표시한다.

- installation
- load
- editor read/write
- approval diff
- build diagnostics
- runtime reconnect
- clean shutdown
