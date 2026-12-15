# yw-000002-010-ui-release-fuzz-page

## Purpose
2026-12-15 시점에 새로 생긴 skill `ywc-release-fuzz` 의 guide page 를 만들고, 흐름 page·관련 skill page·spec 의 흐름 표와 F-SKILL 분류 표에서 도달할 수 있게 한다 (SC001, SC003, SC005).

## Scope
- FR-1: 저장소 밖에 준비된 snapshot 을 확인하고, 이후 task 가 재사용할 사실 메모·작업 전 기록(AC20 작업 전 grep)을 저장소 밖에 만든다
- FR-2 중 `ywc-release-fuzz` 부분: 새 page, `flows/testing-verification.mdx`·`flows/release-repo-ops.mdx` 의 FlowStep 과 `titleBlock`, `ywc-verification-map` ↔ `ywc-release-fuzz` crosslink, `guides/cheat-sheet.mdx`·`guides/choosing-skills.mdx` 의 해당 구분
- FR-2 의 `docs/specification/02-features.md` 흐름 표(`release-fuzz`, `issue-intake`, `pr-review-post`)와 F-SKILL 분류 표(`:87`, `:89-98`) 갱신 (AC7 의 02-features 확인, AC18)

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-1-기준-고정과-사실-메모-ac1` — snapshot 고정(VERSION 217), 사실 메모 항목
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-2-새-skill-page-3개-ac1-ac2-ac7-ac9-ac10` — 새 page 1개 + 기존 2개 정비, 흐름 배치, titleBlock, crosslink, 02-features 갱신
- `docs/ywc-plans/20261215-sync-2026-12-15.md#edge-cases` — SkillLink·links-validator·`verifiedAt` 따옴표 규칙
- `docs/specification/03-data.md` — skill page 본문 구성, frontmatter field
- `docs/specification/02-features.md` — 흐름 등장 규칙(`:30`), F-SKILL 분류 표
- `docs/design/design-system.md` — token·component mapping

### Summary
`ywc-release-fuzz`(tools `claude-code`, category `test`, `sourceVersion: { claude-code: 1.0.1 }`) page 를 기존 skill page 와 같은 구성(SkillCard → 사용 case → Options(`<OptionTable />`) → 쓰지 말아야 할 때 → 관련 흐름 → VerifiedStamp)으로 만든다. 본문은 저장소 밖 사실 메모에서 자기 말로 쓰고 `SKILL.md` 문장을 옮기지 않는다(CN001, RA002). 내부 단계·판정 규칙·subagent dispatch 는 쓰지 않는다(CN004). Codex 에는 없으므로 page 와 FlowStep 에 Codex 대체 방법을 둔다. page 를 먼저 만들어 build 를 통과시킨 뒤 FlowStep·SkillLink 를 넣는다.

### Out of Scope (from spec)
- `ywc-issue-intake`·`ywc-issue-triage` 의 Codex 지원과 Claude Code 전용 목록(`tool-differences.mdx`, `troubleshooting.mdx`)의 `ywc-release-fuzz` 추가 — `yw-000002-020-ui-issue-skills-codex-support`
- `ywc-pr-review-post` 의 흐름 배치 — OQ-D 로 FlowStep 을 넣지 않는다 (version·확인일만 `yw-000002-060`)
- 기존 page 의 `sourceVersion`·`verifiedAt` 일괄 갱신, 개수 표기 — `yw-000002-060-ui-versions-counts-final-gate`

## Criticality
`normal` — 정적 문서 content 이며 보안 surface 가 없다 (공개 가드는 AC3 로 확인).

## Dependencies

### Depends On
- (None — root task)

### Depended By
- `yw-000002-020-ui-issue-skills-codex-support` — `ywc-release-fuzz` page 가 있어야 Claude Code 전용 목록에 SkillLink 로 넣을 수 있다. `flows/release-repo-ops.mdx`·`02-features.md` 를 이어서 수정한다

## Key Files
- `src/content/docs/skills/ywc-release-fuzz.mdx` — 새 page
- `src/content/docs/flows/testing-verification.mdx` — FlowStep 추가 (현재 titleBlock 5/0/5)
- `src/content/docs/flows/release-repo-ops.mdx` — FlowStep 추가 (현재 titleBlock 5/2/3)
- `src/content/docs/skills/ywc-verification-map.mdx` — crosslink
- `src/content/docs/guides/cheat-sheet.mdx`, `guides/choosing-skills.mdx` — 해당 구분이 있으면 `ywc-release-fuzz` 추가
- `docs/specification/02-features.md` — 흐름 표, F-SKILL 분류 표(`:87`, `:89-98`)

## Notes
- snapshot: `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src` (이미 준비됨, Codex VERSION `0.16.217-candidate.217`, Claude Code `1.0.1`). 다시 만들지 않는다. 날짜 기준 `git rev-list --before` 는 같은 날 뒤의 Codex 218 merge 를 가리키므로 쓰지 않는다 (FR-1).
- 사실 메모: `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/memos/<skill>.md`. PR 설명 초안: `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/pr-notes.md`. 둘 다 저장소 밖이며 이후 task 가 이어 쓴다.
- 범위 밖 (owner 결정): 12/15 기준 merge 뒤에 들어온 develop-with-llm 변경(Codex `0.16.218-candidate.218` 등)은 이번 sync 에 넣지 않는다.
- `userInvoked`: 12/15 원본의 `ywc-release-fuzz` 에는 `disable-model-invocation: true` 가 없으므로 생략한다. 메모로 다시 확인한다.
- `ywc-release-fuzz` FlowStep 은 `tools={['claude-code']}` 로 두고 Codex 대체 방법을 적는다 (선례 `flows/pr-review-merge.mdx:37` 의 `ywc-resolve-conflict`). `kind="loop"` 쌍 사이에 넣지 않고 `desc` 는 평문.
- F-SKILL 분류 표: `issue-intake` → 구현·실행, `pr-review-post` → 리뷰·품질, `release-fuzz` → 테스트·검증. 합계(`:87`)를 66 으로.
- 새 page 예시에 private 경로, `develop-with-llm/` 문자열, 내부 file 이름, 실제 issue 본문을 쓰지 않는다.

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default

### Ownership
- `src/content/docs/skills/ywc-release-fuzz.mdx` (new)
- `src/content/docs/flows/testing-verification.mdx`
- `src/content/docs/flows/release-repo-ops.mdx` — `ywc-release-fuzz` 단계와 `titleBlock` 만
- `src/content/docs/skills/ywc-verification-map.mdx` — crosslink 부분만
- `src/content/docs/guides/cheat-sheet.mdx`, `guides/choosing-skills.mdx` — `ywc-release-fuzz` 항목만
- `docs/specification/02-features.md` — 흐름 표, F-SKILL 분류 표(`:87-98`)

### Owned Interface
- skill page slug `/skills/ywc-release-fuzz/` 와 `#options` anchor

### Shared Surfaces
- Content collection schema (`src/content.config.ts`) — read only
- `flows/release-repo-ops.mdx`, `guides/cheat-sheet.mdx`, `guides/choosing-skills.mdx`, `docs/specification/02-features.md` — 020 이 다른 줄을 이어서 수정

### Conflicts With
- `yw-000002-020-ui-issue-skills-codex-support` — 같은 흐름 page·guide·02-features

### Parallelizable After
- (Root task — no predecessor required)

### Task Verify
- `pnpm build` (exit 0, `98 page(s) built`)
- `pnpm guard` (exit 0, `guard: passed`)
- AC7 grep 3종, AC9 grep, AC18 awk (task.md 참조)

## Out of Scope
- schema·component·script 변경
- 새 page 종류 추가, 디자인 변경
- skill 의 내부 단계·판정 규칙·subagent 동작 서술 (CN004)
