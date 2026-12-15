# yw-000002-030-ui-sync-options-workflow

## Purpose
workflow·실행기 계열 skill page 의 option 표와 명령 예시·도구 한정 서술을 12/15 시점 `SKILL.md` Arguments 와 일치시키고, 출력 언어 값을 `ko|ja|en` 으로 줄인다 (SC002, SC005).

## Scope
- FR-3 (workflow 계열, skill page 15개): `ywc-agentic`, `ywc-code-gen`, `ywc-create-pr`, `ywc-finish-branch`, `ywc-gen-testcase`, `ywc-parallel-executor`, `ywc-project-docs`, `ywc-release-pr-list`, `ywc-sequential-executor`, `ywc-spec-ready`, `ywc-spec-validate`, `ywc-task-executor`, `ywc-tech-research`, `ywc-verify-done`, `ywc-worktrees`
- FR-3 의 page 밖 수정: `ywc-impl-review` `--spec` 두 행 합치기, `guides/common-options.mdx`(`:24`, `:36-38`, `:48`, `:75`, `:112`, `:143`, `:144`, `:158`), `guides/configuration.mdx:38`(`baseBranch`), `guides/troubleshooting.mdx:74,93,116-117`, `guides/natural-language.mdx:63`, `guides/cheat-sheet.mdx:33`, `flows/large-feature.mdx:120`, `flows/new-project.mdx:197`, `docs/specification/01-overview.md:21`
- FR-4: `format: "ko|ja|en|zh|es"` 9곳(`ywc-setup` 4, `ywc-project-docs`, `ywc-create-pr`, `ywc-gen-testcase`, `ywc-spec-writer`, `ywc-task-generator` 각 1), `guides/configuration.mdx:32,42,49-50,52`, `guides/common-options.mdx:74`, `skills/ywc-project-docs.mdx:3`
- AC20 점검 표 중 위 15개 page 의 행

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-3-기존-skill-page-의-option-동기화-ac1` — option 표, 명령 예시 위치, "option 이 없다"·"한 도구에서만" 서술 위치, OQ-A 결정, common-options checklist
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-4-출력-언어-값-축소-ac4`
- `docs/ywc-plans/20261215-sync-2026-12-15.md#acceptance-criteria` — AC4, AC12, AC15, AC17, AC19, AC20
- `docs/specification/03-data.md:80-104` — OQ-10(합치기), "모든 option"·`excludedOptions`

### Summary
`fresh-check` 가 보고한 option 차이를 page 별로 고치고, format·default·필수 여부는 저장소 밖 사실 메모로 확인한다. 없어진 option(Codex `--delivery`·`--execution`, `--review-execution`, `--bot-review-timeout-seconds`, Codex `ywc-agentic` 의 `--lang` 등)은 frontmatter 와 skill page·흐름 page·guide 의 명령 예시에서 함께 지운다. option 이 생겨 틀려진 "option 이 없다" 서술(AC17)과 두 도구에 같이 생겨 틀려진 "한 도구에서만" 서술(AC19: Codex `--aggregate-pr` 는 12/15 시점에 draft PR 에서 멈추고 `--merge` 로 병합)을 고친다. 15개 page 의 도구 한정 문장을 AC20 grep 으로 전수 점검해 판정 표 행을 남긴다.

### Out of Scope (from spec)
- infra·tooling 계열 skill page — `yw-000002-040-ui-sync-options-infra-tooling`
- `ywc-issue-triage`·`ywc-issue-intake` — `yw-000002-020`
- `sourceVersion`·`verifiedAt` 갱신 — `yw-000002-060`
- Arguments 설명 문장만 바뀐 경우의 문장 반영 (format·default·필수 여부만 반영)
- `<OptionUsers>` 목록 (frontmatter 에서 자동 계산)

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000002-020-ui-issue-skills-codex-support` — `guides/troubleshooting.mdx`·`cheat-sheet.mdx`·`01-overview.md` 를 이어서 수정

### Depended By
- `yw-000002-040-ui-sync-options-infra-tooling` — AC12·AC17 의 전체 판정은 두 task 가 끝나야 가능
- `yw-000002-060-ui-versions-counts-final-gate`

## Key Files
- `src/content/docs/skills/ywc-{agentic,code-gen,create-pr,finish-branch,gen-testcase,parallel-executor,project-docs,release-pr-list,sequential-executor,spec-ready,spec-validate,task-executor,tech-research,verify-done,worktrees}.mdx`
- `src/content/docs/skills/ywc-impl-review.mdx`, `ywc-setup.mdx`, `ywc-spec-writer.mdx`, `ywc-task-generator.mdx`
- `src/content/docs/guides/{common-options,configuration,troubleshooting,natural-language,cheat-sheet}.mdx`
- `src/content/docs/flows/{large-feature,new-project}.mdx`
- `docs/specification/01-overview.md:21`

## Notes
- OQ-A (owner 결정 2026-12-15, 선례를 따름): Claude Code `ywc-worktrees` 의 `--expected-operation`·`--repo-common-dir`·`--state-file` 은 `excludedOptions` 의 `claude-code` key(새로 추가)에, Codex `ywc-finish-branch` 의 `--worktree-path` 는 기존 `codex` 배열에 이어 붙인다. 같은 key 를 두 번 쓰지 않는다.
- OQ-A 의 남은 판정: Claude Code `ywc-create-pr` 의 `--evidence-not-applicable` 은 사실 메모에서 사용자가 직접 입력하는 option 이면 `options` 에, 위임 전용이면 `claude-code` key 의 `excludedOptions` 에 넣는다. 판정과 근거를 Implementation Notes 와 `pr-notes.md` 에 적고 owner 가 PR 리뷰에서 확인한다. (`ywc-docker-isolate` 의 `--expect-keys` 는 040.)
- 범위 밖 (owner 결정): 12/15 기준 merge 뒤의 Codex `0.16.218-candidate.218` 등 이후 변경은 반영하지 않는다. 사실 메모는 snapshot 만 본다.
- OQ-10 으로 합칠 때 option `name` 문자열을 바꾸지 않는다 (`<OptionUsers name>` 은 정확 일치). 이름이 바뀌면 `common-options.mdx` 의 해당 `OptionUsers` 도 고친다.
- `--delivery`(ywc-agentic), `--review-execution`(Codex ywc-agentic·ywc-impl-review) 은 다른 skill 에서 유효하므로 해당 page 에서만 지운다.
- `ywc-task-executor`: Arguments 표에 위치 인자 행은 없지만 범위·task 이름 지정을 받으므로 범위 예시는 그대로 두고 `argsNote` 를 두 도구 공통 설명으로 고친다.
- 위치 인자 이름은 원본 표기 그대로 (예: `<request>`).

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default (page 수가 많으므로 context 가 부족하면 opus)

### Ownership
- Key Files 의 skill page 19개 전체(frontmatter·본문)
- `guides/common-options.mdx`, `guides/configuration.mdx`, `guides/natural-language.mdx`
- `guides/troubleshooting.mdx` — `:74`, `:93`, `:116-117` 만
- `guides/cheat-sheet.mdx` — `:33` 만
- `flows/large-feature.mdx:120`, `flows/new-project.mdx:197`
- `docs/specification/01-overview.md:21`

### Owned Interface
- 각 skill page 의 `options[].name` 문자열 (`<OptionUsers name>` 이 참조)

### Shared Surfaces
- Content collection schema (`src/content.config.ts`) — read only
- `docs/specification/01-overview.md` — 020(`:17`), 060(개수) 이 다른 줄을 수정

### Conflicts With
- `yw-000002-020-ui-issue-skills-codex-support` — `troubleshooting.mdx`, `cheat-sheet.mdx`, `01-overview.md`
- `yw-000002-060-ui-versions-counts-final-gate` — 같은 page 의 frontmatter

### Parallelizable After
- `yw-000002-020-ui-issue-skills-codex-support` merged

### Task Verify
- `pnpm build` (exit 0, `98 page(s) built`), `pnpm guard` (exit 0)
- AC4 → `0`, AC15 → `4`, AC19 → `0`, `--spec` 행 → `1`, AC12·AC17 의 이 task 부분 → `0` (task.md 참조)

## Out of Scope
- schema·component·script 변경
- option 설명 문장의 재작성 (형식·기본값·필수 여부·도구만 맞춘다)
- skill 내부 동작 서술 (CN004)
