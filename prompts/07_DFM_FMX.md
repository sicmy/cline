# Task Prompt 07 — Delphi Form Awareness

## Goal

Agent가 Delphi Form을 단순히 두 파일로 보지 않고 `.pas + .dfm/.fmx` 관계와 component/event metadata를 하나의 logical context로 볼 수 있게 한다.

## Phase 1 only — Inspect, not mutate

먼저 read-only inspector를 구현한다.

## In scope

- associated form resource detection
- form class
- component names/types
- selected safe properties
- event handler names
- `.pas` method association
- context DTO

## Out of scope

- automatic component creation
- property mutation
- designer write
- binary resource editing

## Acceptance criteria

Agent가 `TCustomerForm`에 대해 다음과 유사한 context를 받을 수 있다.

```text
Form: TCustomerForm
Resource: CustomerForm.dfm
Components:
- btnSearch: TButton
  Caption=Search
  OnClick=btnSearchClick
- edtName: TEdit
Code handlers:
- btnSearchClick
```

읽기 전용 단계가 안정화된 뒤 designer mutation을 별도 task로 진행한다.
