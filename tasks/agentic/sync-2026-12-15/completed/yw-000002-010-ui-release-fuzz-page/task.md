# yw-000002-010-ui-release-fuzz-page — Implementation Checklist

## Prerequisites
- [ ] branch `content/sync-2026-12-15` 위에서 작업한다
- [ ] 저장소 밖 snapshot 이 있다: `cat "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src/tools/codex-skill/VERSION"` = `0.16.217-candidate.217`, `cat "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src/tools/claude-code/VERSION"` = `1.0.1`

## Allowed Edit Scope
- [ ] `README.md` 의 Ownership 안에서만 수정한다
- [ ] 사실 메모·작업 기록·PR 설명 초안은 저장소 밖(`${TMPDIR:-/tmp}/dwl-guide-sync-20261215/`)에만 둔다. 저장소에 원본을 복사하지 않는다 (RA002)

## Stop Conditions
- [ ] snapshot 이 없거나 두 VERSION 이 위 값과 다르면 멈추고 보고한다. snapshot 을 다시 만들지 않는다 (날짜 기준 `rev-list --before` 는 Codex 218 을 가리킨다, FR-1)
- [ ] snapshot 의 `tools/claude-code/skills/` 에 `ywc-release-fuzz` 가 없거나, Codex 쪽에도 있으면 (spec 의 tools 전제와 다름) 멈추고 보고한다
- [ ] 다른 task 의 Ownership(Claude Code 전용 목록, 기존 option 표, agent page)을 고쳐야 하면 멈추고 보고한다

## Implementation Steps
- [ ] FR-1 기준 확인 (수정 전)
  - Prerequisites 의 VERSION 두 값 확인
  - `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check > "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/fresh-before.txt" 2>&1` 로 작업 전 차이 목록을 저장한다 (끝 줄 `fresh-check: 차이 147건 (그중 skill page 없음 1건)` 확인)
  - AC20 작업 전 줄을 저장한다 (이후 030·040·060 이 판정 표의 "작업 전" 행으로 쓴다. 59줄이어야 한다):
    `` for s in agent-legibility-audit agentic architecture-invariants auth-implement code-gen create-pr docker-compose docker-isolate finish-branch gen-testcase handoff iac-author infra-design infra-optimize infra-review issue-intake issue-triage parallel-executor project-docs release-pr-list retro sequential-executor skill-author spec-ready spec-validate task-executor tdd-ritual team-assemble tech-research verify-done worktrees; do grep -nE '(Claude Code|Codex) ?(는|도|에서(는|만)?|에만|에는|판에는|의 [^ ]+ 는)|\((Claude Code|Codex)\)' src/content/docs/skills/ywc-$s.mdx | grep -vE '<TabItem|tools:' | sed "s|^|ywc-$s.mdx:|"; done > "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/ac20-before.txt"; wc -l < "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/ac20-before.txt" ``
  - 59 가 아니면 (base branch 가 spec 측정 뒤 바뀜) 멈추고 보고한다
- [ ] 사실 메모 `memos/ywc-release-fuzz.md` 작성 (저장소 밖)
  - 사용 case, option 이름·형식·기본값·필수 여부, 위치 인자, 산출물, `userInvoked`(Claude Code `disable-model-invocation`), 위임 전용 후보, Codex 에서의 대체 방법
  - 자기 말로 요약한다. `SKILL.md` 문장을 옮기지 않는다
- [ ] 새 page `src/content/docs/skills/ywc-release-fuzz.mdx`
  - frontmatter: `title`, `description`, `kind: skill`, `verifiedAt: "2026-12-15"`(따옴표 필수), `sourceVersion: { claude-code: 1.0.1 }`, `category: test`, `tools: [claude-code]`, `summary`, `options`, 해당하면 `next`, `outputs`, `argsNote`, `excludedOptions` (`userInvoked` 는 메모가 false 이면 생략)
  - 본문: SkillCard → 사용 case → Options(`<OptionTable />` 필수: `SkillLink` 가 `#options` 로 연결) → 쓰지 말아야 할 때(`ywc-verification-map` 로 가는 SkillLink 포함) → 관련 흐름 → VerifiedStamp. Codex 대체 방법 안내를 둔다 (`troubleshooting.mdx` 의 Claude Code 전용 안내가 이 page 를 가리키게 된다)
  - `pnpm build` 를 통과시킨 뒤 다음 단계로 간다
- [ ] 흐름 page FlowStep
  - `flows/testing-verification.mdx`, `flows/release-repo-ops.mdx` 에 `<FlowStep skill="ywc-release-fuzz" tools={['claude-code']} …>` 를 1개씩 추가하고 Codex 대체 방법을 적는다
  - 추가 후 page 의 FlowStep 수·optional FlowStep 수를 다시 세어 `titleBlock.steps`·`required`·`optional` 을 맞춘다 (`required + optional = steps`). 필요하면 `titleBlock.outputs`, "언제 쓰나", 번호가 붙은 실행 예시, "건너뛸 수 있는 조건" 절에도 반영한다
- [ ] crosslink: `skills/ywc-verification-map.mdx` → `ywc-release-fuzz` (`next` 또는 "쓰지 말아야 할 때"). 새 page 쪽에서도 반대 방향 link
- [ ] `guides/cheat-sheet.mdx`, `guides/choosing-skills.mdx` 에 `ywc-release-fuzz` 가 들어갈 구분이 있으면 추가한다 (Claude Code 전용 표기를 함께)
- [ ] `docs/specification/02-features.md`
  - 흐름 표에 `release-fuzz`(testing-verification, release-repo-ops), `issue-intake`(release-repo-ops), `pr-review-post`(`flows/pr-review-merge.mdx` 본문 link 로 둔다는 설명, OQ-D) 반영
  - F-SKILL 분류 표(`:89-98`)의 구현·실행 행에 `issue-intake`, 리뷰·품질 행에 `pr-review-post`, 테스트·검증 행에 `release-fuzz` 를 넣고 각 행의 수와 `:87` 합계를 66 으로
- [ ] Failure Modes 점검 (새 page 작성)
  - CN001: page 문장을 snapshot 의 `SKILL.md` 와 나란히 놓고 그대로 옮긴 문장이 없는지 확인한다 (owner 리뷰 항목으로 `pr-notes.md` 에 적는다)
  - CN004: AC9 grep 과 함께 단계 절차·판정 규칙·내부 file 구조 서술이 없는지 읽어서 확인한다
  - crosslink: 없는 skill 을 가리키면 `pnpm build` 가 실패하는지로 확인한다

## Acceptance Coverage
Covers: AC2, AC7, AC9, AC10, AC18, AC14 (verification-map 부분), AC1 (skill page 없음 해소)

## Task Verify
- [ ] `pnpm build` → exit 0, `98 page(s) built`
- [ ] `pnpm guard` → exit 0, `guard: passed`
- [ ] `grep -c 'FlowStep skill="ywc-release-fuzz"' src/content/docs/flows/testing-verification.mdx src/content/docs/flows/release-repo-ops.mdx` → 두 file 모두 `:1`
- [ ] `grep -c 'FlowStep skill="ywc-issue-intake"' src/content/docs/flows/release-repo-ops.mdx` → `1`
- [ ] `grep -oE 'release-fuzz|issue-intake|pr-review-post' docs/specification/02-features.md | sort -u | wc -l` → `3`
- [ ] `grep -nE 'Phase|Step [0-9]|subagent' src/content/docs/skills/ywc-release-fuzz.mdx | wc -l` → `0`
- [ ] `sed -n '/^| 분류 | 수 |/,/^$/p' docs/specification/02-features.md | awk -F'|' 'NR>2{s+=$3; n+=gsub(/release-fuzz|issue-intake|pr-review-post/,"")} END{print s, n}'` → `66 3`
- [ ] `grep -L ywc-release-fuzz src/content/docs/skills/ywc-verification-map.mdx | wc -l` → `0`
- [ ] `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check ywc-release-fuzz 2>&1 | grep -E '^ywc-|^skill page 없음' | wc -l` → `0`

## Verification
- [ ] app builds without error (`pnpm build`)
- [ ] public guard passes (`pnpm guard`)
- [ ] (lint/typecheck/test script 는 이 project 에 없다 — build 가 schema·link 검증을 겸한다)

## Implementation Notes (optional)
