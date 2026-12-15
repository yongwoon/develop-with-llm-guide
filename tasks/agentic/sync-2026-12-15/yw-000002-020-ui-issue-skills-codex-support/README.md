# yw-000002-020-ui-issue-skills-codex-support

## Purpose
12/15 시점에 Codex 에서도 쓸 수 있게 된 `ywc-issue-triage`·`ywc-issue-intake` 를 두 도구 skill 로 표시하고, 사이트 전체의 "Claude Code 전용" 표기에서 빼며 `ywc-release-fuzz` 를 넣는다 (SC002, SC005).

## Scope
- FR-5: `ywc-issue-triage` 의 `tools`·`sourceVersion`·Codex option·Codex Tab, Claude Code 전용 목록(`tool-differences.mdx:28`, `troubleshooting.mdx:50`), `choosing-skills.mdx:163`, `flows/release-repo-ops.mdx` 의 issue-triage 표기, `02-features.md:102`, `01-overview.md:17`
- FR-2 중 `ywc-issue-intake` 부분: `tools`·`sourceVersion`·FR-3 표의 option(Claude Code `--stop-after`, Codex `--dry-run`, `--issue`, `--non-interactive`, `--stop-after`)·Codex Tab(`:45,60` 교체), `flows/release-repo-ops.mdx:37,108-109,117`, `flows/autonomous-goal.mdx:59`, `choosing-skills.mdx:61,164`, `cheat-sheet.mdx:37`
- FR-3 표의 `ywc-issue-intake`·`ywc-issue-triage` 행, AC20 점검 표 중 이 두 page 의 행

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-5-ywc-issue-triage-의-codex-지원-ac8` — 수정 위치 목록
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-2-새-skill-page-3개-ac1-ac2-ac7-ac9-ac10` — `ywc-issue-intake` 행과 crosslink·전용 표기 위치
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-3-기존-skill-page-의-option-동기화-ac1` — 두 skill 의 option 행, OQ-10 합치기, 위치 인자 표기
- `docs/specification/03-data.md` — option 필드, OQ-10

### Summary
두 page 의 `tools` 에 codex 를 넣고 `sourceVersion` 에 `codex: 0.16.217-candidate.217` key 를 추가한다 (`content.config.ts:71-81` 은 두 key 집합이 같아야 build 가 통과한다). "Codex 에는 이 skill 이 없습니다" 문장은 지우고 Codex 사용 예시로 교체한다(추가가 아니다). Codex `userInvoked` 는 snapshot 의 skill 별 `agents/openai.yaml` 로 사실 메모에서 정한다. 같은 수정 범위에서 두 Claude Code 전용 목록에 `ywc-release-fuzz` 를 넣는다.

### Out of Scope (from spec)
- 다른 skill 의 option 동기화 — `yw-000002-030`, `yw-000002-040`
- `ywc-issue-intake`·`ywc-issue-triage` 외 version 일괄 갱신 — `yw-000002-060` (이 두 page 의 codex key 추가는 이 task)

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000002-010-ui-release-fuzz-page` — `ywc-release-fuzz` page 가 있어야 SkillLink 로 목록에 넣을 수 있고, `flows/release-repo-ops.mdx`·`02-features.md` 수정을 이어받는다

### Depended By
- `yw-000002-030-ui-sync-options-workflow` — `guides/troubleshooting.mdx`·`choosing-skills.mdx`·`cheat-sheet.mdx`·`01-overview.md` 를 이어서 수정
- `yw-000002-050-ui-agent-roster-sync` — `docs/specification/02-features.md` 를 이어서 수정

## Key Files
- `src/content/docs/skills/ywc-issue-triage.mdx` (`:46`, `:63` Codex Tab)
- `src/content/docs/skills/ywc-issue-intake.mdx` (`:45`, `:60` Codex Tab)
- `src/content/docs/flows/release-repo-ops.mdx` (`:36-37`, `:95-96`, `:108-109`, `:116-117`), `flows/autonomous-goal.mdx:59`
- `src/content/docs/getting-started/tool-differences.mdx:28`, `guides/troubleshooting.mdx:50`
- `src/content/docs/guides/choosing-skills.mdx:61,163,164`, `guides/cheat-sheet.mdx:37`
- `docs/specification/02-features.md:102`, `docs/specification/01-overview.md:17`

(줄 번호는 spec 측정 시점 기준이며, 010 의 수정으로 `release-repo-ops.mdx` 등의 줄이 밀릴 수 있다.)

## Notes
- 사실 메모 `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/memos/ywc-issue-triage.md`, `memos/ywc-issue-intake.md` 에 Codex option·형식·기본값·`userInvoked` 를 적는다. 위치 인자는 원본 표기 그대로(`<issue-or-pr-number>`).
- 두 도구 option 이 이름·형식·기본값까지 같으면 한 항목(`tools: [claude-code, codex]`)으로 합치고, 하나라도 다르면 나눈다 (OQ-10). 합칠 때 `name` 문자열은 바꾸지 않는다.
- `troubleshooting.mdx:50` 은 각 page 에 Codex 대체 방법이 있다고 안내하므로 `ywc-release-fuzz` page 의 대체 안내(010)가 있는지 확인한다.
- AC20: 이 두 page 의 작업 전 줄(`ac20-before.txt` 의 `ywc-issue-*` 행)과 작업 후 새로 나온 줄을 유지/수정으로 판정해 `pr-notes.md` 의 점검 표에 행으로 남긴다.

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default

### Ownership
- `src/content/docs/skills/ywc-issue-triage.mdx`, `ywc-issue-intake.mdx`
- `src/content/docs/flows/release-repo-ops.mdx` — issue-triage·issue-intake 부분, `flows/autonomous-goal.mdx:59`
- `src/content/docs/getting-started/tool-differences.mdx`, `guides/troubleshooting.mdx` — Claude Code 전용 목록(`:50`)만
- `src/content/docs/guides/choosing-skills.mdx`, `guides/cheat-sheet.mdx` — issue-triage·issue-intake 표기만
- `docs/specification/02-features.md:102`, `docs/specification/01-overview.md:17`

### Owned Interface
- (None)

### Shared Surfaces
- Content collection schema (`src/content.config.ts`) — read only
- `guides/troubleshooting.mdx`, `guides/cheat-sheet.mdx` — 030 이 다른 줄을 수정
- `docs/specification/02-features.md` — 010, 050, 060 이 다른 줄을 수정

### Conflicts With
- `yw-000002-010-ui-release-fuzz-page` — `release-repo-ops.mdx`, guide 2개, `02-features.md`
- `yw-000002-030-ui-sync-options-workflow` — `troubleshooting.mdx`, `cheat-sheet.mdx`, `01-overview.md`

### Parallelizable After
- `yw-000002-010-ui-release-fuzz-page` merged

### Task Verify
- `pnpm build` (exit 0, `98 page(s) built`), `pnpm guard` (exit 0)
- AC8 grep 7종 → 모두 `0`, AC14 → `0` (task.md 참조)

## Out of Scope
- schema·component·script 변경
- skill 내부 동작 서술 (CN004)
