# yw-000002-030-ui-sync-options-workflow — Implementation Checklist

## Prerequisites
- [ ] `yw-000002-020-ui-issue-skills-codex-support` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [ ] 저장소 밖 snapshot 이 있다: `cat "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src/tools/codex-skill/VERSION"` = `0.16.217-candidate.217`
- [ ] `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/ac20-before.txt` 가 있다

## Allowed Edit Scope
- [ ] `README.md` Ownership 안에서만 수정한다. infra·tooling 계열 page(040)와 `ywc-issue-*` page 는 건드리지 않는다

## Stop Conditions
- [ ] snapshot 이 없거나 VERSION 이 다르면 멈추고 보고한다. 다시 만들지 않는다
- [ ] 사실 메모와 spec FR-3 표가 다르면 메모를 따르고 Implementation Notes 에 적는다. schema 를 바꿔야 해결되는 차이면 멈추고 보고한다
- [ ] `<OptionUsers name>` 이 깨져 build 가 실패하고 이름 변경 없이 고칠 수 없으면 멈추고 보고한다

## Implementation Steps
- [ ] 사실 메모 (저장소 밖 `memos/<skill>.md`): 15개 page + `ywc-impl-review` + FR-4 의 `ywc-setup`·`ywc-spec-writer`·`ywc-task-generator` 에 대해 도구별 option 이름·형식·기본값·필수 여부, 위치 인자, 위임 전용 후보, `userInvoked`. Codex 가 공통 원본으로 바뀐 skill 은 `userInvoked` 도 메모 값으로 맞춘다
- [ ] option 표 (FR-3 표 순서, frontmatter `options`·`excludedOptions`·`argsNote`)
  - `ywc-agentic`: 두 도구 `--stop-after`, Codex `--waive-evidence` 추가 / Codex `--lang`, `--non-interactive`, `--pr-list-summary`, `--resume-disposition`, `--suggestions` 제거
  - `ywc-code-gen`: Codex `--manifest` 제거
  - `ywc-create-pr`: Claude Code `--evidence-not-applicable` (OQ-A 판정, Notes 참조) / Codex `--bot-review-timeout-seconds` 제거
  - `ywc-finish-branch`: Codex `--worktree-path` 를 기존 `codex` 배열의 `excludedOptions` 에 추가
  - `ywc-gen-testcase`: Claude Code `--low-quality-policy`, `--non-interactive`, `--range-pr-policy`
  - `ywc-parallel-executor`: Claude Code `--dry-run`, `--non-interactive`, `--resume-disposition`, Codex `--merge`
  - `ywc-project-docs`: Claude Code `<request>`, Codex `--dry-run`
  - `ywc-release-pr-list`: Claude Code `--non-interactive`, `--summary`
  - `ywc-sequential-executor`: Claude Code `--resume-disposition`, Codex `--merge`, `--skip-baseline`
  - `ywc-spec-ready`: Codex `--review-execution` 제거 / `ywc-spec-validate`: 두 도구 `--scope-sections` 추가, Codex `--review-execution` 제거
  - `ywc-task-executor`: Claude Code `--resume-disposition`, Codex `--aggregate-pr`, `--all`, `--draft`, `--executor`, `--local-merge`, `--merge`, `--no-final-review`, `--no-review`, `--per-task-pr`, `--run-tests-locally`, `--skip-baseline`, `--skip-ci-wait`, `--worktree` 추가 / Codex `--delivery`, `--execution`, `<end>`, `<start>`, `<task-name>` 제거. `argsNote` 를 두 도구 공통으로
  - `ywc-tech-research`: Claude Code `--overwrite` / `ywc-verify-done`: Claude Code `--trace`
  - `ywc-worktrees`: Claude Code `--expected-operation`, `--repo-common-dir`, `--state-file` 를 새 `claude-code` key 의 `excludedOptions` 에
  - `ywc-impl-review`: 도구별 `--spec` 두 행을 한 행(`tools: [claude-code, codex]`)으로 합친다 (두 도구 모두 Optional)
  - 두 도구 항목이 이름·형식·기본값까지 같아지면 OQ-10 으로 합친다. `name` 문자열은 바꾸지 않는다
- [ ] 없어진 option 의 명령 예시: `skills/ywc-task-executor.mdx:168,204,209,213,223,261`, `flows/large-feature.mdx:120`, `flows/new-project.mdx:197`, `guides/natural-language.mdx:63`, `guides/cheat-sheet.mdx:33`, `guides/common-options.mdx:158` 의 Codex `--delivery` 등을 새 option 으로
- [ ] "option 이 없다" 서술 (AC17 중 이 task): `ywc-project-docs.mdx:66`, `ywc-agentic.mdx:171`, `ywc-task-executor.mdx:232`, `ywc-verify-done.mdx:11,54`, `ywc-release-pr-list.mdx:62` 를 새 option 을 쓰는 예시로. `argsNote` 는 남는 자유 문장 인자만 설명
- [ ] "한 도구에서만" 서술 (AC19): `ywc-parallel-executor.mdx:154,192`, `ywc-sequential-executor.mdx:203,222`, `ywc-task-executor.mdx:209,213`, `common-options.mdx:143` 의 Codex `--aggregate-pr` 병합 서술, `ywc-parallel-executor.mdx:187`·`ywc-sequential-executor.mdx:217` Codex Tab 예시에 `--merge` 추가, `troubleshooting.mdx:116-117` 의 `(Claude Code)`, `:74` 의 Codex 한정 `--resume-disposition`, `:93`·`ywc-agentic.mdx:162` 의 Claude Code 한정 검증 기록, `ywc-sequential-executor.mdx:241` 의 baseline, `ywc-tech-research.mdx:38,91` 의 `--overwrite`
- [ ] 같은 종류의 다른 위치: `ywc-create-pr.mdx:41,121`, `ywc-finish-branch.mdx:45`, `ywc-parallel-executor.mdx:96`·`ywc-sequential-executor.mdx:90`(`--no-final-review` 뒤 최종 리뷰는 두 도구 공통), `ywc-code-gen.mdx:38`, `ywc-agentic.mdx:16`(Codex 도 `--spec` 이면 `<goal>` 생략), `docs/specification/01-overview.md:21`(없어진 `--delivery` 대신 다른 도구별 인자 차이 예)
- [ ] guide 문장: `common-options.mdx:24`(`--dry-run`), `:36-38`(`--non-interactive` skill 목록), `:48`(`--resume-disposition`), `:75`(Codex `ywc-agentic` `--lang` 문장 삭제), `:112`(`--spec` 두 도구 공통), `:144`(`--merge` 두 도구), `configuration.mdx:38`(`baseBranch` 는 두 도구 executor 모두 읽지 않음 → `--base-branch` 와 각 skill page 기본값)
- [ ] FR-4: `grep -rln 'format: "ko|ja|en|zh|es"' src/content/docs` 9곳을 메모 확인 후 `ko|ja|en` 으로, `configuration.mdx:32,42,49-50,52`, `common-options.mdx:74`, `ywc-project-docs.mdx:3` description, 중국어·스페인어 지원 문장
- [ ] AC20: 15개 page 의 작업 후 grep (010 task.md 의 loop 를 `agentic code-gen create-pr finish-branch gen-testcase parallel-executor project-docs release-pr-list sequential-executor spec-ready spec-validate task-executor tech-research verify-done worktrees` 로 좁혀 실행)과 `ac20-before.txt` 의 같은 page 행을 메모와 대조해 "유지/수정" 판정 행을 `pr-notes.md` 의 AC20 점검 표에 추가한다 (작업 전 줄마다 1행 + 작업 후에만 나온 줄마다 1행)
- [ ] Failure Modes 점검 (option 동기화)
  - 위임 전용 option: `FRESH_CHECK_SOURCE=… pnpm fresh-check` 의 "참고" 출력의 위임 문구 후보(`--evidence-not-applicable`, `--worktree-path`, `ywc-worktrees` 3개)가 OQ-A 결정대로 처리됐는지 확인한다
  - format·default 오류: 바꾼 option 마다 메모의 format·default·필수 여부와 frontmatter 를 한 번 더 대조한다 (자동 검출 없음)
  - guide 문장 잔존: `pr-notes.md` 의 owner 리뷰 checklist 에 `common-options.mdx:24`, `:36-38`, `:48`, `:75`, `:143`, `:144`, `:112`, `configuration.mdx:38` 을 항목으로 넣는다
- [ ] `pnpm build` 통과 확인

## Acceptance Coverage
Covers: AC4, AC15, AC19, AC12 (task-executor·spec-ready·spec-validate·create-pr·flows·guides·01-overview 부분), AC17 (project-docs·agentic·task-executor·verify-done·release-pr-list 부분), AC20 (15개 page 행), AC1 (15개 page 의 option 차이 해소)

## Task Verify
- [ ] `pnpm build` → exit 0, `98 page(s) built`
- [ ] `pnpm guard` → exit 0
- [ ] `` grep -rnE 'ko\|ja\|en\|zh\|es|`(zh|es)`|zh-cn|중국어|스페인어|다섯 코드' src/content/docs | wc -l `` → `0`
- [ ] `{ for o in expected-operation repo-common-dir state-file; do grep -E "claude-code: \[[^]]*--$o" src/content/docs/skills/ywc-worktrees.mdx; done; grep -E 'codex: \[[^]]*--worktree-path' src/content/docs/skills/ywc-finish-branch.mdx; } | wc -l` → `4`
- [ ] `` { grep -nE 'Codex (는|의 `--(delivery )?aggregate-pr` 는|는 `--delivery aggregate-pr` 가) (원래 )?병합까지' src/content/docs/skills/ywc-{parallel,sequential,task}-executor.mdx src/content/docs/guides/common-options.mdx; grep -nE '^\$ywc-parallel-executor --all --aggregate-pr$|^\$ywc-sequential-executor 000003-010\.\.000003-050 --aggregate-pr$' src/content/docs/skills/ywc-parallel-executor.mdx src/content/docs/skills/ywc-sequential-executor.mdx; grep -nE '`--(merge|skip-baseline)` \(Claude Code\)|^Codex 에서 `--non-interactive` 로 실행할 때|^Claude Code 에서는 PR 이나 병합 전에|Claude Code 는 시작 전에 test|Codex 에서 (이미 있는 file|같은 `--output`)' src/content/docs/guides/troubleshooting.mdx src/content/docs/skills/{ywc-agentic,ywc-sequential-executor,ywc-tech-research}.mdx; } | wc -l `` → `0`
- [ ] `grep -c 'name: --spec' src/content/docs/skills/ywc-impl-review.mdx` → `1`
- [ ] AC12 중 이 task 부분: `{ grep -rnE -- '--delivery|--execution([^-]|$)' src/content/docs | grep -v 'skills/ywc-agentic.mdx'; grep -n -- '--review-execution' src/content/docs/skills/ywc-spec-ready.mdx src/content/docs/skills/ywc-spec-validate.mdx; grep -n -- '--bot-review-timeout-seconds' src/content/docs/skills/ywc-create-pr.mdx; grep -n -- '--delivery' docs/specification/01-overview.md; } | wc -l` → `0`
- [ ] AC17 중 이 task 부분: `` grep -nE '(Codex|Claude Code) 에(는|서는) (option 없이|option 이 없|이 option 이 없|미리 보기 option 이 없|설계 경로 option 이 없|질문을 끄는 option 이 없)|`--worktree` 를 받지 않' src/content/docs/skills/{ywc-project-docs,ywc-agentic,ywc-task-executor,ywc-verify-done,ywc-release-pr-list}.mdx | wc -l `` → `0`
- [ ] `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check ywc-agentic ywc-code-gen ywc-create-pr ywc-finish-branch ywc-gen-testcase ywc-parallel-executor ywc-project-docs ywc-release-pr-list ywc-sequential-executor ywc-spec-ready ywc-spec-validate ywc-task-executor ywc-tech-research ywc-verify-done ywc-worktrees 2>&1 | grep -E '^ywc-' | wc -l` → `0`

## Verification
- [ ] app builds without error (`pnpm build`)
- [ ] public guard passes (`pnpm guard`)

## Implementation Notes (optional)
- `--evidence-not-applicable` 판정 (OQ-A): (사용자 입력 / 위임 전용) — 근거:
