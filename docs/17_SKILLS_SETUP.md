# Skills Setup — Superpowers + UI/UX Pro Max

## 1. Why both

### Superpowers

Controls **how engineering work is performed**.

- brainstorm before code
- explicit design
- detailed plan
- worktrees
- TDD
- systematic debugging
- code review
- verification

### UI/UX Pro Max

Provides **design intelligence**.

Use for:

- Dock Panel IA
- Chat UX
- diff/approval
- visual hierarchy
- spacing/density
- accessibility
- theme
- component/state consistency

둘은 경쟁 관계가 아니다.

```text
Superpowers = development methodology
UI/UX Pro Max = design expertise
```

## 2. Claude Code

Superpowers:

```text
/plugin install superpowers@claude-plugins-official
```

UI/UX Pro Max:

```text
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

프로젝트 단위 CLI 설치 대안:

```powershell
uipro init --ai claude
```

## 3. Codex

Superpowers:

```text
/plugins
```

에서 `superpowers` 검색 후 Install Plugin.

UI/UX Pro Max:

```powershell
uipro init --ai codex
```

explicit prompt:

```text
$ui-ux-pro-max
```

## 4. Cursor

Superpowers:

```text
/add-plugin superpowers
```

UI/UX Pro Max:

```powershell
uipro init --ai cursor
```

## 5. Recommended Invocation

Architecture:

```text
Use Superpowers brainstorming.
Do not code until the design is approved.
```

Implementation:

```text
Use Superpowers writing-plans and test-driven-development.
```

Bug:

```text
Use Superpowers systematic-debugging.
```

Review:

```text
Use Superpowers requesting-code-review.
```

UI:

```text
Use Superpowers brainstorming and UI/UX Pro Max.
This is a native RAD Studio IDE toolwindow, not a website/dashboard.
```

## 6. Avoid Skill Overload

한 turn에서 모든 skill을 강제로 부르지 않는다.

예:

### OTA crash bug

필요:

- systematic-debugging

불필요:

- ui-ux-pro-max

### Dock layout

필요:

- brainstorming
- ui-ux-pro-max

아직 불필요:

- test-driven-development

### 구현

필요:

- writing-plans
- TDD
- verification

## 7. Project-specific custom Skills는 나중에

초기에는 Superpowers + UI/UX Pro Max + `AGENTS.md`로 충분하다.

반복 절차가 명확해진 뒤에만 다음 custom skills를 별도 생성하는 것을 고려:

- `delphi-ota`
- `radstudio-plugin-smoke-test`
- `cline-upstream-sync`
- `delphi-build-fix`
- `dfm-fmx-safety`

먼저 실제로 3~5회 반복해 workflow가 안정된 뒤 skill로 승격한다.
