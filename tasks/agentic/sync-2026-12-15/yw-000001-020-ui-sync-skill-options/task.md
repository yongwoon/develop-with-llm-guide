# yw-000001-020-ui-sync-skill-options — Implementation Checklist

## Prerequisites
- [ ] `yw-000001-010-ui-new-skill-pages` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [ ] 저장소 밖 snapshot(`${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src`)이 있고 `tools/codex-skill/VERSION` = `0.16.217-candidate.217` 이다. 없으면 010 의 FR-1 절차로 다시 만든다

## Allowed Edit Scope
- [ ] `README.md` Ownership 안에서만 수정한다. `ywc-issue-triage.mdx` 는 건드리지 않는다

## Stop Conditions
- [ ] 사실 메모와 spec FR-3 표가 다르면(예: Codex `ywc-agentic` 의 제거 option 이 실제로는 표기 변경) 메모를 따르고 Implementation Notes 에 적는다. schema 를 바꿔야 해결되는 차이면 멈추고 보고한다
- [ ] `<OptionUsers name>` 이 깨져 build 가 실패하고 이름 변경 없이는 고칠 수 없으면 멈추고 보고한다

## Implementation Steps
- [ ] `FRESH_CHECK_SOURCE=<snapshot src> pnpm fresh-check` 로 현재 option 차이 목록을 저장소 밖에 저장한다
- [ ] FR-3 표의 skill 마다 저장소 밖 사실 메모(option 이름·형식·기본값·도구, 위치 인자 표기)를 만들거나 보강한다
- [ ] skill page 별 frontmatter `options` 수정 (FR-3 표 순서대로, issue-triage 제외)
  - 추가 option 은 메모의 형식·기본값·도구로 쓴다. 두 도구 항목을 합칠 때 `name` 은 그대로
  - 위치 인자는 `positional:<…>` 비교에 맞게 원본 표기 그대로 (예: `<session>`, `<request>`, `<mode>`)
  - 제거 option 은 frontmatter 와 본문 명령 예시에서 함께 지운다 (`ywc-task-executor` 의 Codex `--delivery`/`--execution`, `ywc-spec-ready`·`ywc-spec-validate` 의 `--review-execution`, `ywc-create-pr` 의 `--bot-review-timeout-seconds`, `ywc-architecture-invariants` 의 `--changed-path`, `ywc-docker-isolate` 의 `--expect`)
- [ ] `excludedOptions` (OQ-A 결정)
  - `ywc-worktrees.mdx`: `claude-code` key 에 `--expected-operation`, `--repo-common-dir`, `--state-file`
  - `ywc-finish-branch.mdx`: 기존 `codex` 배열에 `--worktree-path` 추가
  - 두 page 모두 현재처럼 한 줄 inline map(`excludedOptions: { claude-code: [...], codex: [...] }`)을 유지한다. AC15 grep 이 한 줄 일치를 본다
  - `ywc-docker-isolate` 의 `--expect-keys`, `ywc-create-pr` 의 `--evidence-not-applicable`: 메모에서 사용자가 직접 넣는 option 이면 `options` 에, 위임 전용이면 `claude-code` key 의 `excludedOptions` 에 넣는다. 판정과 근거를 Implementation Notes 에 적는다
- [ ] FR-4 출력 언어 값
  - `grep -rln 'format: "ko|ja|en|zh|es"' src/content/docs` 의 9곳을 `ko|ja|en` 으로 (메모로 skill 별 값 확인)
  - `guides/configuration.mdx:32,42,49-50,52`, `guides/common-options.mdx:74`, `skills/ywc-project-docs.mdx:3` description 수정
- [ ] `guides/common-options.mdx` 의 `:24`, `:36-38`, `:48`, `:140-158` 문장을 새 option 상태에 맞춘다. `<OptionUsers>` 목록은 손대지 않는다
- [ ] `guides/cheat-sheet.mdx` 에 없어진 option 이름이 있으면 고친다
- [ ] `pnpm build` 통과 확인

## Acceptance Coverage
Covers: AC4, AC12, AC15, AC1 (issue-triage 를 뺀 option 차이 해소)

## Task Verify
- [ ] `pnpm build` → exit 0
- [ ] `pnpm guard` → exit 0
- [ ] `` grep -rnE 'ko\|ja\|en\|zh\|es|`(zh|es)`|zh-cn|중국어|스페인어|다섯 코드' src/content/docs | wc -l `` → `0`
- [ ] `{ grep -nE -- '--delivery|--execution([^-]|$)' src/content/docs/skills/ywc-task-executor.mdx src/content/docs/guides/common-options.mdx; grep -n -- '--review-execution' src/content/docs/skills/ywc-spec-ready.mdx src/content/docs/skills/ywc-spec-validate.mdx; grep -n -- '--bot-review-timeout-seconds' src/content/docs/skills/ywc-create-pr.mdx; grep -n -- '--changed-path' src/content/docs/skills/ywc-architecture-invariants.mdx; grep -nE -- '--expect[ `"]' src/content/docs/skills/ywc-docker-isolate.mdx; } | wc -l` → `0`
- [ ] `grep -E 'claude-code:.*--expected-operation|codex:.*--worktree-path' src/content/docs/skills/ywc-worktrees.mdx src/content/docs/skills/ywc-finish-branch.mdx | wc -l` → `2`
- [ ] `FRESH_CHECK_SOURCE=<snapshot src> pnpm fresh-check` 의 `options` 차이가 `ywc-issue-triage` 만 남는다

## Verification
- [ ] app builds without error (`pnpm build`)
- [ ] public guard passes (`pnpm guard`)

## Implementation Notes (optional)
