# Cline Fork & Upstream Sync Strategy

## 1. 목표

Cline source를 적극 활용하면서 upstream update를 지속적으로 받을 수 있어야 한다.

핵심 원칙:

> **upstream source tree를 가능한 그대로 유지하고 Delphi 전용 기능은 `apps/delphi/` 아래에 격리한다.**

현재 Cline은 SDK-backed shared runtime 방향으로 이동했고 VS Code extension도 `apps/vscode` 구조로 이동했다. 이 구조에 맞춰 Delphi를 또 하나의 app/host로 추가한다.

## 2. 권장 Repository Topology

GitHub에서 `cline/cline`을 조직 계정으로 Fork한다.

예:

```text
upstream:
github.com/cline/cline

origin:
github.com/YOUR-ORG/cline
```

로컬:

```text
C:\work\cline-for-delphi
```

## 3. Clone/Fork

GitHub CLI 사용 예:

```powershell
gh repo fork cline/cline --org YOUR-ORG --clone
cd cline
```

remote 확인:

```powershell
git remote -v
```

`upstream`이 없다면:

```powershell
git remote add upstream https://github.com/cline/cline.git
```

## 4. Branch Policy

### `main`

**순수 upstream mirror**

- Delphi custom commit 금지
- 항상 `upstream/main`을 fast-forward
- upstream baseline 확인용

### `delphi/main`

**제품 integration branch**

- 모든 Delphi product release가 여기에서 나온다.
- upstream update를 정기 merge한다.
- feature branch의 base.

### `feat/*`, `fix/*`, `research/*`

Superpowers worktree workflow에 사용.

예:

```text
main
  └ upstream mirror

delphi/main
  ├ feat/plugin-bootstrap
  ├ feat/runtime-handshake
  ├ feat/editor-context
  ├ feat/diff-approval
  └ research/rad13-editor-events
```

## 5. 초기 Branch 생성

```powershell
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main

git switch -c delphi/main
git push -u origin delphi/main
```

GitHub 기본 branch를 `delphi/main`으로 변경하는 것을 고려한다.

## 6. Delphi Directory

새 코드는 우선 다음에만 추가:

```text
apps/delphi/
├─ README.md
├─ AGENTS.md
├─ runtime/
│  ├─ package.json
│  └─ src/
├─ radstudio/
│  ├─ packages/
│  ├─ src/
│  └─ tests/
├─ webview/
│  └─ src/
├─ protocol/
└─ docs/
```

프로젝트 전체 문서가 별도 starter pack에서 들어올 경우:

```text
docs/delphi/
```

로 이동하는 것도 가능하다.

## 7. Upstream 파일 수정 원칙

선호 순서:

### 1 — 수정 없음

`apps/delphi`에서 SDK public API를 사용.

### 2 — Extension point 추가

upstream-compatible한 generic hook/interface를 작게 추가.

### 3 — Delphi-specific patch

최후의 수단.

Delphi-specific conditional이 upstream core에 퍼지면 안 된다.

나쁜 예:

```ts
if (host === "delphi") ...
```

가 SDK 여러 파일에 반복.

좋은 예:

```ts
HostCapabilities
HostClient
ToolAdapter
```

를 통해 주입.

## 8. Upstream Update

정기 sync:

```powershell
git fetch upstream --tags

git switch main
git merge --ff-only upstream/main
git push origin main

git switch delphi/main
git merge --no-ff main
```

충돌 해결 후:

```powershell
bun install
```

현재 Cline contributing/build 문서에 맞춰 SDK/VS Code baseline을 검증한다.

예:

```powershell
cd sdk
bun run build
cd ..

cd apps\vscode
bun run install:all
bun run test
cd ..\..
```

그 다음 Delphi target regression.

## 9. Upstream Sync 전용 Agent Prompt

```text
Use Superpowers.

This is an upstream synchronization task.

Read:
- AGENTS.md
- docs/14_CLINE_FORK_UPSTREAM_SYNC.md
- upstream CHANGELOG since our last sync

Do not add new product features.

Steps:
1. fetch upstream
2. summarize upstream changes that affect SDK, apps/vscode, webview, providers, tools, protocol
3. identify likely conflicts with apps/delphi
4. merge main into delphi/main
5. resolve conflicts preserving upstream behavior first
6. run upstream baseline tests
7. run Delphi-specific tests
8. update docs/UPSTREAM_SYNC_LOG.md

If upstream added a better public SDK interface that replaces one of our patches, refactor toward upstream and delete our patch.
```

## 10. Sync Log

`docs/UPSTREAM_SYNC_LOG.md`:

```text
Date:
From upstream commit:
To upstream commit:
Cline version/changelog:
Conflicts:
SDK/API changes:
WebView changes:
Provider changes:
Delphi changes required:
Tests:
Outstanding follow-up:
```

## 11. Update Frequency

권장:

- active development: 주 1회
- upstream major release: 즉시 research branch에서 검증
- release stabilization: upstream freeze window 설정 가능

## 12. Upgrade Rule

새 upstream release를 무조건 즉시 product branch에 넣지 않는다.

```text
fetch
 ↓
research/upstream-<version>
 ↓
impact analysis
 ↓
baseline tests
 ↓
Delphi tests
 ↓
merge delphi/main
```

## 13. Cline 4.x 계열에서 특히 볼 것

현재 upstream changelog에서 shared SDK session layer가 VS Code runtime의 주요 기능을 담당하는 방향이 강화되었다.

따라서 sync 때 다음 변화는 우선 검토:

- SDK session/tool contract
- Plan/Act coordination
- MCP
- checkpoints
- provider settings
- task history
- marketplace/plugin/skill APIs
- WebView message contracts

Delphi 구현이 legacy VS Code internals에 결합되면 upstream update 비용이 급격히 증가한다.
