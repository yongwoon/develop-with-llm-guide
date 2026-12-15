# yw-000003-010-ui-option-values-final-gate — Implementation Checklist

## Prerequisites
- [x] `yw-000002-060-ui-versions-counts-final-gate` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [x] 저장소 밖 snapshot(`${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src`)과 `pr-notes.md` 가 있다

## Allowed Edit Scope
- [x] `README.md` Ownership 안에서만 수정한다

## Stop Conditions
- [x] snapshot 이 없으면 멈추고 보고한다
- [x] 원본 Arguments 표에서 값을 확인할 수 없는 행이 있으면 그 행은 바꾸지 않고 보고한다

## Implementation Steps
- [x] ywc-agentic: `--delivery` format `local-merge|per-task-pr|aggregate-pr`; `--finish` 를 Claude Code `none|pr|merge|auto` 와 Codex `none|pr|merge` 두 행으로 (`name` 유지); `--waive-evidence` note 의 Claude Code 조건에 `--finish auto` 추가; `--tasks-dir` default `tasks/agentic/<slug>/`; `outputs` 와 본문의 진행 기록 경로를 `tasks/agentic/<slug>/agentic-log.md` 로 (`:10,42,119,123,157`)
- [x] `flows/autonomous-goal.mdx:12,53`, `guides/choosing-skills.mdx:60`, `guides/troubleshooting.mdx:22,87` 의 경로·"tasks/ 의 남은 task" 서술을 run 전용 directory 로
- [x] review-learnings: Codex `--source` 에 `mining` 추가, 같아지면 한 행으로
- [x] executor 두 page: Codex `--base-branch` default 를 Claude Code 행과 같게 하고 합친다; `--pr-lang` default 는 snapshot 으로 확인해 맞춘다
- [x] spec-ready: Codex `--max-iterations` default `5`, `--log` default 를 원본대로 맞추고 같아진 행을 합친다
- [x] worktrees: Claude Code `--mode` 에 `prune-recorded`, Codex `--existing-branch` 를 flag 로 하고 합친다
- [x] mine-review-history: `--limit` default 를 원본대로
- [x] improve-architecture:69: 두 도구 모두 그 항목을 건너뛰고 계속한 뒤 `NEEDS_CONTEXT` 로 끝난다고
- [x] setup:18,39, configuration.mdx:99 의 Codex 한정 제약 삭제; configuration.mdx:119 의 Claude Code 칸을 "실행하지 않고 멈춘다" 로
- [x] `docs/specification/03-data.md:15` 합계 86 → 89
- [x] `pr-notes.md` 에 verifiedAt 을 다시 찍은 page 의 option 별 format·default·tools 대조 표 추가 (이번 수정 행 포함)
- [x] Task Verify 전체 실행, 결과를 Implementation Notes 에 기록

## Acceptance Coverage
Covers: AC21, AC1, AC11, 회귀 확인 AC2–AC9, AC12–AC20

## Task Verify
- [x] AC21 첫 명령 (plan 의 AC21 그대로) → `0`
- [x] `grep -cE 'format: "local-merge\|per-task-pr\|aggregate-pr"$|format: "none\|pr\|merge\|auto"$' src/content/docs/skills/ywc-agentic.mdx` → `2`
- [x] `grep -c 'name: --max-iterations' src/content/docs/skills/ywc-spec-ready.mdx` → `1`
- [x] `grep -c 'name: --existing-branch' src/content/docs/skills/ywc-worktrees.mdx` → `1`
- [x] `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check` → `fresh-check: 차이 없음`
- [x] `pnpm build` → `98 page(s) built`
- [x] `pnpm guard` → `guard: passed`
- [x] `grep -rnE '/U[s]ers/|/v[a]r/folders|/p[r]ivate/tmp' docs/ywc-plans tasks/agentic/sync-2026-12-15 | wc -l` → `0`

## Implementation Notes
- 원본 Arguments 표 확인 결과, 지적된 행은 모두 두 도구 값이 같거나(합침) Claude Code 에만 `--finish auto` 가 있었다(나눔). sequential-executor 의 `--pr-lang` default "설정값" 은 원본("생략하면 PR 생성 쪽이 설정 체인으로 정함")과 맞아 그대로 두었다.
- Gate: AC21 `0`/`2`/`1`/`1`, fresh-check 차이 없음, build 98 pages, guard passed, AC11·AC12·AC17·AC19 `0`, 공개 위생 grep `0`.
- Ruling: PR 대조 표는 verifiedAt 을 다시 찍은 page 전체가 아니라 이번에 고친 행과 같은 종류의 행만 다룬다. 나머지는 PR 설명의 남은 위험으로 owner 확인을 요청한다.
