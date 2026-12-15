# yw-000001-010-ui-new-skill-pages

## Purpose
2026-12-15 시점 develop-with-llm 에 새로 생긴 skill 3개(`ywc-release-fuzz`, `ywc-issue-intake`, `ywc-pr-review-post`)의 guide page 를 만들고, 흐름 page 와 관련 skill page 에서 1 클릭으로 도달하게 한다 (SC001, SC003, SC005).

## Scope
- FR-1: 12/15 시점 source snapshot 과 사실 메모를 저장소 밖에 준비 (이후 task 가 재사용)
- FR-2: 새 skill page 3개, 흐름 page 의 FlowStep·`titleBlock`, `docs/specification/02-features.md` 흐름 표, 관련 skill page 의 crosslink, `guides/cheat-sheet.mdx`·`guides/choosing-skills.mdx` 반영

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-1-기준-고정과-사실-메모-ac1` — snapshot 고정, 사실 메모 규칙
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-2-새-skill-page-3개-ac1-ac2-ac7-ac9-ac10` — 새 page 구성, 흐름 배치, crosslink
- `docs/specification/03-data.md` — skill page 본문 구성, option 필드, 작성 규칙
- `docs/specification/02-features.md` — 흐름 등장 규칙 (`:30`)
- `docs/design/design-system.md` — token·component mapping

### Summary
새 skill 3개의 page 를 기존 skill page 와 같은 구성(SkillCard → 사용 case → Options(`<OptionTable />`) → 쓰지 말아야 할 때 → 관련 흐름 → VerifiedStamp)으로 만든다. 본문은 저장소 밖 사실 메모에서 쓰고 `SKILL.md` 문장을 옮기지 않는다(CN001, RA002). 흐름 page 에 FlowStep 을 넣을 때 `titleBlock` 수치를 다시 센다. page 를 먼저 만들고 build 통과 후 crosslink 를 넣는다.

### Out of Scope (from spec)
- 기존 skill page 의 option 동기화 — `yw-000001-020-ui-sync-skill-options`
- `tool-differences.mdx`·`troubleshooting.mdx` 의 Claude Code 전용 목록 수정(release-fuzz 추가 포함) — `yw-000001-030-ui-issue-triage-codex-support`
- 기존 page 의 `sourceVersion`·`verifiedAt` 일괄 갱신, 개수 표기 — `yw-000001-050-ui-baseline-versions-counts`

## Criticality
`normal` — 정적 문서 content 이며 보안 surface 가 없다 (공개 가드는 AC3 로 확인).

## Dependencies

### Depends On
- (None — root task)

### Depended By
- `yw-000001-020-ui-sync-skill-options` — 새 page 가 존재해야 같은 skill page(impl-review 등)의 후속 수정이 충돌 없이 이어진다
- `yw-000001-030-ui-issue-triage-codex-support` — `ywc-release-fuzz` page 가 있어야 Claude Code 전용 목록에 넣을 수 있다

## Key Files
- `src/content/docs/skills/ywc-release-fuzz.mdx` — 새 page (claude-code)
- `src/content/docs/skills/ywc-issue-intake.mdx` — 새 page (claude-code, codex)
- `src/content/docs/skills/ywc-pr-review-post.mdx` — 새 page (claude-code, codex)
- `src/content/docs/flows/{testing-verification,release-repo-ops,autonomous-goal,pr-review-merge}.mdx` — FlowStep·`titleBlock`
- `src/content/docs/skills/{ywc-issue-triage,ywc-impl-review,ywc-handle-pr-reviews,ywc-receive-review,ywc-verification-map}.mdx` — crosslink (`next`·"쓰지 말아야 할 때")
- `src/content/docs/guides/{cheat-sheet,choosing-skills}.mdx` — 해당 구분이 있으면 추가
- `docs/specification/02-features.md` — 흐름 표

## Notes
- snapshot 위치: `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src`, 사실 메모: `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/memos/<skill>.md`. 둘 다 저장소 밖이며 이후 task 가 재사용한다. 없으면 각 task 가 같은 방법으로 다시 만든다.
- `ywc-release-fuzz` FlowStep 은 `tools={['claude-code']}` 와 Codex 대체 방법을 둔다 (선례 `flows/pr-review-merge.mdx:35`).
- FlowStep 은 `kind="loop"` 쌍 사이에 넣지 않는다. `desc` 는 평문.
- 새 page 에 private 경로, `develop-with-llm/` 문자열, `.ywc-*` file 이름, 실제 issue 본문을 쓰지 않는다.

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default

### Ownership
- `src/content/docs/skills/ywc-release-fuzz.mdx`, `ywc-issue-intake.mdx`, `ywc-pr-review-post.mdx` (new)
- `src/content/docs/flows/testing-verification.mdx`, `release-repo-ops.mdx`, `autonomous-goal.mdx`, `pr-review-merge.mdx`
- `src/content/docs/skills/ywc-issue-triage.mdx`, `ywc-impl-review.mdx`, `ywc-handle-pr-reviews.mdx`, `ywc-receive-review.mdx`, `ywc-verification-map.mdx` — crosslink 부분만
- `src/content/docs/guides/cheat-sheet.mdx`, `guides/choosing-skills.mdx`
- `docs/specification/02-features.md` — 흐름 표 부분만

### Owned Interface
- skill page slug `/skills/ywc-release-fuzz/`, `/skills/ywc-issue-intake/`, `/skills/ywc-pr-review-post/` 와 각 page 의 `#options` anchor

### Shared Surfaces
- Content collection schema (`src/content.config.ts`) — read only
- `docs/specification/02-features.md` — 030, 040 도 다른 줄을 수정
- `flows/release-repo-ops.mdx` — 030 이 issue-triage 표기를 수정

### Conflicts With
- `yw-000001-020-ui-sync-skill-options` — 같은 skill page(impl-review, handle-pr-reviews, cheat-sheet)
- `yw-000001-030-ui-issue-triage-codex-support` — `release-repo-ops.mdx`, `ywc-issue-triage.mdx`, `02-features.md`

### Parallelizable After
- (Root task — no predecessor required)

### Task Verify
- `pnpm build` (exit 0, `98 page(s) built`)
- `pnpm guard` (exit 0)
- `grep -rnE 'FlowStep skill="ywc-(release-fuzz|issue-intake|pr-review-post)"' src/content/docs/flows | cut -d'"' -f2 | sort -u | wc -l` → `3`
- `grep -nE 'Phase|Step [0-9]|subagent' src/content/docs/skills/ywc-release-fuzz.mdx src/content/docs/skills/ywc-issue-intake.mdx src/content/docs/skills/ywc-pr-review-post.mdx | wc -l` → `0`

## Out of Scope
- schema·component·script 변경
- 새 page 종류 추가, 디자인 변경
- skill 의 내부 단계·판정 규칙·subagent 동작 서술 (CN004)
