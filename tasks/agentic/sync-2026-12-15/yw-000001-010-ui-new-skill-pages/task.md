# yw-000001-010-ui-new-skill-pages — Implementation Checklist

## Prerequisites
- [ ] branch `content/sync-2026-12-15` 위에서 작업한다
- [ ] local develop-with-llm source checkout(`fresh-check` 의 기본 `FRESH_CHECK_SOURCE` 위치)에 접근할 수 있다

## Allowed Edit Scope
- [ ] `README.md` 의 Ownership 안에서만 수정한다
- [ ] snapshot·사실 메모는 저장소 밖(`${TMPDIR:-/tmp}/dwl-guide-sync-20261215/`)에만 둔다. 저장소에 원본을 복사하지 않는다 (RA002)

## Stop Conditions
- [ ] snapshot 의 `tools/codex-skill/VERSION` 이 `0.16.217-candidate.217` 이 아니면 멈추고 보고한다
- [ ] 새 skill 의 `SKILL.md` 가 snapshot 에 없으면 멈추고 보고한다
- [ ] 다른 task 의 Ownership(예: 기존 option 표, Claude Code 전용 목록)을 고쳐야 하면 멈추고 보고한다

## Implementation Steps
- [ ] FR-1 snapshot 준비 (저장소 밖)
  - source checkout 에서 `git fetch origin` 후 `git rev-list -1 --first-parent --before='2026-12-16T00:00:00+09:00' origin/main` 으로 12/15 마지막 merge commit 을 구한다
  - `git archive <commit> tools | tar -x -C "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src"` 로 `tools/` 만 푼다
  - `src/tools/codex-skill/VERSION` = `0.16.217-candidate.217` 확인, `FRESH_CHECK_SOURCE=<그 src> pnpm fresh-check` 로 차이 목록을 저장소 밖에 저장
- [ ] 사실 메모 작성 (저장소 밖 `memos/<skill>.md`)
  - 새 skill 3개 각각: 사용 case, 도구별 option 이름·형식·기본값, 위치 인자, 산출물, `userInvoked`(Claude Code `disable-model-invocation`, Codex `agents/openai.yaml`), 위임 전용 후보
  - 자기 말로 요약한다. `SKILL.md` 문장을 옮기지 않는다
- [ ] 새 page 3개 작성
  - `src/content/docs/skills/ywc-release-fuzz.mdx`: `tools: [claude-code]`, `sourceVersion: { claude-code: 1.0.1 }`, category `test`, Codex 대체 방법 안내 포함
  - `ywc-issue-intake.mdx`: 두 도구, category `git`, `sourceVersion` 두 key (`codex: 0.16.217-candidate.217`)
  - `ywc-pr-review-post.mdx`: 두 도구, category `review`
  - 기존 page 구성 그대로: SkillCard → 사용 case → Options(`<OptionTable />`) → 쓰지 말아야 할 때 → 관련 흐름 → VerifiedStamp. `verifiedAt: "2026-12-15"` 처럼 따옴표 필수. `userInvoked` 는 메모가 false 이면 생략
  - `pnpm build` 를 통과시킨 뒤 다음 단계로 간다
- [ ] 흐름 page 에 FlowStep 추가
  - `flows/testing-verification.mdx`, `flows/release-repo-ops.mdx` 에 `ywc-release-fuzz`(`tools={['claude-code']}`), `flows/release-repo-ops.mdx`(issue-triage 다음)·`flows/autonomous-goal.mdx` 에 `ywc-issue-intake`, `flows/pr-review-merge.mdx` 에 `ywc-pr-review-post`
  - 추가 후 page 의 FlowStep 수에서 `titleBlock.steps`·`required`·`optional` 을 다시 센다 (현재 5/0/5, 4/2/2, 1/1/0, 5/3/2). 필요하면 `titleBlock.outputs`, "언제 쓰나", 실행 예시, "건너뛸 수 있는 조건" 절도 맞춘다
  - `docs/specification/02-features.md` 의 흐름 표에 세 skill 을 넣는다
- [ ] crosslink
  - `ywc-issue-triage` → `ywc-issue-intake`, `ywc-impl-review`·`ywc-handle-pr-reviews`·`ywc-receive-review` → `ywc-pr-review-post`, `ywc-verification-map` → `ywc-release-fuzz` (`next` 또는 "쓰지 말아야 할 때"), 새 page 쪽에서도 반대 방향 link
  - `guides/cheat-sheet.mdx`, `guides/choosing-skills.mdx` 에 해당 구분이 있으면 추가
  - 내부 link 는 base path `/develop-with-llm-guide/` 를 포함하고 anchor 는 실제 heading 에서 만든다

## Acceptance Coverage
Covers: AC2, AC7, AC9, AC10, AC14 (새 page 로 가는 link 중 issue-triage, impl-review, handle-pr-reviews, receive-review, verification-map), AC1 (새 page 3개의 차이 해소)

## Task Verify
- [ ] `pnpm build` → exit 0, `98 page(s) built`
- [ ] `pnpm guard` → exit 0
- [ ] `grep -rnE 'FlowStep skill="ywc-(release-fuzz|issue-intake|pr-review-post)"' src/content/docs/flows | cut -d'"' -f2 | sort -u | wc -l` → `3`
- [ ] `grep -oE 'release-fuzz|issue-intake|pr-review-post' docs/specification/02-features.md | sort -u | wc -l` → `3`
- [ ] `grep -nE 'Phase|Step [0-9]|subagent' src/content/docs/skills/ywc-release-fuzz.mdx src/content/docs/skills/ywc-issue-intake.mdx src/content/docs/skills/ywc-pr-review-post.mdx | wc -l` → `0`
- [ ] `{ grep -L ywc-issue-intake src/content/docs/skills/ywc-issue-triage.mdx; grep -L ywc-pr-review-post src/content/docs/skills/ywc-impl-review.mdx src/content/docs/skills/ywc-handle-pr-reviews.mdx src/content/docs/skills/ywc-receive-review.mdx; grep -L ywc-release-fuzz src/content/docs/skills/ywc-verification-map.mdx; } | wc -l` → `0`
- [ ] `FRESH_CHECK_SOURCE=<snapshot src> pnpm fresh-check` 출력에 `skill page 없음` 이 없다

## Verification
- [ ] app builds without error (`pnpm build`)
- [ ] public guard passes (`pnpm guard`)
- [ ] (lint/typecheck/test script 는 이 project 에 없다 — build 가 schema·link 검증을 겸한다)

## Implementation Notes (optional)
