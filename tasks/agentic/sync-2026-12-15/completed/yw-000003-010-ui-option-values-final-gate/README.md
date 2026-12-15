# yw-000003-010-ui-option-values-final-gate

## Purpose
option 이름은 맞지만 format·default·도구 범위가 12/15 원본과 다른 행과, 그 행에 기대는 서술을 고친다. `docs/specification/03-data.md:15` 의 page 합계를 89 로 맞추고, 전체 gate(AC1–AC21)를 다시 통과시킨 뒤 PR 설명 초안에 option 대조 표를 더한다.

## Scope
- FR-3 (Iteration 13 항목): ywc-agentic(`--delivery`, `--finish`, `--waive-evidence`, `--tasks-dir`, 진행 기록 경로), review-learnings `--source`, executor 두 page 의 Codex `--base-branch`·`--pr-lang` default, spec-ready `--max-iterations`·`--log`, worktrees `--mode`·`--existing-branch`, mine-review-history `--limit`, improve-architecture:69, setup:18,39, configuration.mdx:99,119, flows/autonomous-goal.mdx:12,53, guides/choosing-skills.mdx:60, guides/troubleshooting.mdx:22,87
- FR-8: `docs/specification/03-data.md:15` 합계 86 → 89
- 최종 gate: AC1–AC21 회귀 확인
- PR 설명 초안: verifiedAt 을 다시 찍은 page 의 option 별 format·default·tools 대조 표

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-3-기존-skill-page-의-option-동기화-ac1` — 마지막 bullet (Iteration 13)
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-8-개수-표기-ac11`
- `docs/ywc-plans/20261215-sync-2026-12-15.md#acceptance-criteria` — AC21 과 AC1–AC20

### Summary
구현 검토에서 option 이름 비교(AC1)로는 잡히지 않는 값 차이가 나왔다. 사실 메모와 저장소 밖 snapshot 의 Arguments 표로 행마다 format·default·tools 를 확인해 고친다. 두 도구의 값이 같아진 행은 OQ-10 에 따라 한 행으로 합치되 `name` 문자열은 바꾸지 않는다. 사용법만 쓰고 내부 절차는 쓰지 않는다(CN004).

### Out of Scope (from spec)
- schema·script 변경, mission 문서 수정
- 12/15 snapshot 이후의 upstream 변경
- `06-requirements.md:30,102,212` 등 과거 서술

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000002-060-ui-versions-counts-final-gate` — version·개수 갱신과 첫 gate 가 끝난 상태에서 시작한다

### Depended By
- (None — final task)

## Key Files
- `src/content/docs/skills/{ywc-agentic,ywc-review-learnings,ywc-sequential-executor,ywc-parallel-executor,ywc-spec-ready,ywc-worktrees,ywc-mine-review-history,ywc-improve-architecture,ywc-setup}.mdx`
- `src/content/docs/guides/{configuration,choosing-skills,troubleshooting}.mdx`, `src/content/docs/flows/autonomous-goal.mdx`
- `docs/specification/03-data.md`

## Notes
- PR 설명 초안은 저장소 밖 `pr-notes.md` 에 둔다. 공개 PR 에 들어가므로 local 경로, private 저장소 commit hash, `SKILL.md` 원문을 넣지 않는다.
- 원본 값이 사실 메모와 다르면 snapshot 의 Arguments 표가 기준이다.

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default

### Ownership
- Key Files 의 각 file 에서 FR-3 Iteration 13 bullet 이 이름 붙인 행과 줄만
- `docs/specification/03-data.md:15`

### Owned Interface
- (None)

### Shared Surfaces
- skill page frontmatter `options` (OptionTable·OptionUsers 가 `name` 으로 조회)

### Conflicts With
- (None identified)

### Parallelizable After
- `yw-000002-060-ui-versions-counts-final-gate` merged

### Task Verify
- AC21 명령 4개 → `0`, `2`, `1`, `1`
- `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check` → `fresh-check: 차이 없음`
- `pnpm build` → `98 page(s) built`, `pnpm guard` → `guard: passed`

## Out of Scope
- 위 목록 밖 page 의 내용 수정 (발견하면 PR 설명에 기록)
