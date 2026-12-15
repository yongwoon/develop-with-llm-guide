# yw-000001-020-ui-sync-skill-options

## Purpose
기존 skill page 의 option 표를 2026-12-15 시점 `SKILL.md` Arguments 와 일치시키고, 출력 언어 값(`--lang`)을 `ko|ja|en` 으로 줄인다 (SC002, SC005).

## Scope
- FR-3: option 동기화 표의 skill page (ywc-issue-triage 제외 — 030 담당), 위임 전용 option 의 `excludedOptions` 판정(OQ-A 결정), 없어진 option 의 본문 예시 정리, `guides/common-options.mdx`·`guides/cheat-sheet.mdx` 의 관련 문장
- FR-4: `--lang`/`--language` format 9곳, `guides/configuration.mdx`·`guides/common-options.mdx:74`, `skills/ywc-project-docs.mdx` description

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-3-기존-skill-page-의-option-동기화-ac1` — page 별 추가·제거 option 표, OQ-A 결정, common-options 수정 위치
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-4-출력-언어-값-축소-ac4` — 언어 값 축소 위치
- `docs/specification/03-data.md` — option 필드, `excludedOptions`, OQ-10(도구별 합치기)

### Summary
`fresh-check` 가 보고한 option 차이를 page 별로 고친다. 형식·기본값은 `fresh-check` 가 보지 않으므로 저장소 밖 사실 메모로 확인한다. 위임 전용 option 은 선례 4개를 `excludedOptions` 에 넣고, `--expect-keys`·`--evidence-not-applicable` 은 사실 메모로 판정해 결과를 Implementation Notes 에 남긴다(PR 설명에 옮긴다). 위치 인자 이름은 원본 표기 그대로 쓴다.

### Out of Scope (from spec)
- `ywc-issue-triage` 의 Codex 추가 — `yw-000001-030-ui-issue-triage-codex-support`
- `sourceVersion`·`verifiedAt` 갱신 — `yw-000001-050-ui-baseline-versions-counts`
- Arguments 설명 문장만 바뀐 경우의 문장 반영

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000001-010-ui-new-skill-pages` — 저장소 밖 snapshot·사실 메모 위치, 같은 skill page 의 crosslink 수정 완료

### Depended By
- `yw-000001-030-ui-issue-triage-codex-support` — `guides/common-options.mdx` 등 같은 file 을 이어서 수정
- `yw-000001-050-ui-baseline-versions-counts` — AC1 최종 판정은 option 동기화가 끝나야 가능

## Key Files
- `src/content/docs/skills/ywc-*.mdx` — FR-3 표의 32개 skill page (issue-triage 제외)
- `src/content/docs/skills/ywc-setup.mdx`, `ywc-project-docs.mdx`, `ywc-create-pr.mdx`, `ywc-gen-testcase.mdx`, `ywc-spec-writer.mdx`, `ywc-task-generator.mdx` — `--lang` format
- `src/content/docs/guides/common-options.mdx`, `guides/cheat-sheet.mdx`, `guides/configuration.mdx`

## Notes
- `excludedOptions` 는 기존 key 의 배열에 이어 붙인다: `ywc-finish-branch.mdx` 는 `codex` 배열에 `--worktree-path` 추가, `ywc-worktrees.mdx` 는 `claude-code` key 추가. `--expect-keys` 를 제외하면 `claude-code` key 에만 넣고 옛 `--expect` 행은 지운다.
- 두 도구 항목을 합칠 때 option `name` 문자열을 바꾸지 않는다 (`<OptionUsers name>` 이 정확 일치로 찾는다).
- `--delivery`·`--review-execution`·`--expect` 는 다른 skill 에서 유효하므로 해당 page 에서만 지운다.

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default

### Ownership
- FR-3 표의 skill page frontmatter `options`·`excludedOptions`·`argsNote` 와 그 page 의 명령 예시 (issue-triage 제외)
- FR-4 의 `--lang` format 9곳, `skills/ywc-project-docs.mdx` description
- `src/content/docs/guides/common-options.mdx`, `guides/cheat-sheet.mdx`, `guides/configuration.mdx`

### Owned Interface
- 각 skill page 의 `options[].name` 문자열 (`<OptionUsers name>` 이 참조)

### Shared Surfaces
- Content collection schema (`src/content.config.ts`) — read only
- `guides/common-options.mdx` — 030 이 issue-triage 관련 문장을 이어서 수정할 수 있다

### Conflicts With
- `yw-000001-010-ui-new-skill-pages` — 같은 skill page·cheat-sheet
- `yw-000001-030-ui-issue-triage-codex-support` — `guides/common-options.mdx`
- `yw-000001-050-ui-baseline-versions-counts` — 같은 page 의 frontmatter

### Parallelizable After
- `yw-000001-010-ui-new-skill-pages` merged

### Task Verify
- `pnpm build` (exit 0)
- `pnpm guard` (exit 0)
- AC4 grep → `0`
- AC12 grep → `0`
- AC15 grep → `2`
- `FRESH_CHECK_SOURCE=<snapshot src> pnpm fresh-check` 출력에 `issue-triage` 외 option 차이가 없다

## Out of Scope
- schema·component·script 변경
- option 설명 문장의 재작성 (형식·기본값·도구만 맞춘다)
