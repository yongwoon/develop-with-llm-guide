# yw-000002-040-ui-sync-options-infra-tooling — Implementation Checklist

## Prerequisites
- [x] `yw-000002-030-ui-sync-options-workflow` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [x] 저장소 밖 snapshot 이 있다: `cat "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src/tools/codex-skill/VERSION"` = `0.16.217-candidate.217`
- [x] `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/ac20-before.txt` 가 있다

## Allowed Edit Scope
- [x] `README.md` Ownership 안에서만 수정한다. guide page 는 건드리지 않는다 (030 Ownership)

## Stop Conditions
- [x] snapshot 이 없거나 VERSION 이 다르면 멈추고 보고한다. 다시 만들지 않는다
- [x] 사실 메모와 spec FR-3 표가 다르면 메모를 따르고 Implementation Notes 에 적는다. schema 변경이 필요하면 멈추고 보고한다
- [x] option `name` 을 바꿔야 해서 `guides/common-options.mdx` 의 `OptionUsers` 수정이 필요하면 멈추고 보고한다

## Implementation Steps
- [x] 사실 메모 (저장소 밖 `memos/<skill>.md`): 14개 skill 의 도구별 option 이름·형식·기본값·필수 여부, 위치 인자, 별칭, 위임 전용 후보, `userInvoked`
- [x] option 표 (FR-3 표 순서)
  - `ywc-agent-legibility-audit`: Codex `--manifest`
  - `ywc-architecture-invariants`: Codex `--allow-verifier`, `--git-range`, `--scope` 추가 / `--changed-path`, `--root` 제거
  - `ywc-auth-implement`: Claude Code `<request>`, Codex `--lang`, `--target-dir`
  - `ywc-docker-compose`: Codex `--app-name`
  - `ywc-docker-isolate`: Claude Code `--check-images`, `--execution-root`, `--expect-keys`(OQ-A 판정), `--isolation-key`, `--keep-images`, `--mode`, Codex `--check-images`, `--keep-images`, `<mode>` 추가 / 두 도구 `--expect` 제거
  - `ywc-handoff`: Codex `<focus>`
  - `ywc-iac-author`: Claude Code `<request>`, Codex `--design-dir`, `--module`
  - `ywc-infra-design`: Claude Code `<requirements>`, Codex `--provider`, `--target-dir`
  - `ywc-infra-optimize`: Claude Code `<target>`, Codex `--plan-file`, `--usage-data`
  - `ywc-infra-review`: Codex `--plan-file`, `--scope` 추가 / `<review target>` 제거
  - `ywc-retro`: Codex `<session artifact>` → `<session>`
  - `ywc-skill-author`: Claude Code `--evidence`, `--mode`, `--skill`, `--skill-root`
  - `ywc-tdd-ritual`: Codex `<behavior>` 제거, `argsNote` 를 두 도구 공통으로
  - `ywc-team-assemble`: Claude Code `<task>`
  - 두 도구 항목이 이름·형식·기본값(별칭 포함)까지 같아지면 OQ-10 으로 합친다. `name` 문자열은 바꾸지 않는다
- [x] 없어진 option·위치 인자의 명령 예시: `skills/ywc-architecture-invariants.mdx:49,80,97,102`, `flows/onboarding-existing-repo.mdx:85`, `flows/code-structure.mdx:96`, `skills/ywc-docker-isolate.mdx:65,70,74,114`, `skills/ywc-infra-review.mdx:48,67`, `flows/infra-cloud.mdx:81`(`--plan-file`·`--scope`), `flows/infra-cloud.mdx:96`(Codex `ywc-infra-optimize` 를 `--plan-file`·`--usage-data` 로)
- [x] "option 이 없다" 서술 (AC17 중 이 task): `ywc-infra-review.mdx:12`, `ywc-infra-design.mdx:12`, `ywc-infra-optimize.mdx:11`, `ywc-iac-author.mdx:12,41`, `ywc-auth-implement.mdx:11`, `ywc-handoff.mdx:12`, `ywc-skill-author.mdx:11`. Tab 문장은 새 option 을 쓰는 예시로, `argsNote` 는 남는 자유 문장 인자만 설명
- [x] 도구 한정 서술: `ywc-infra-optimize.mdx:52,71`(Codex 도 SAFE 항목 적용과 plan 실행 fallback), `ywc-infra-design.mdx:41,75`, `ywc-iac-author.mdx:75`, `ywc-auth-implement.mdx:40,74`, `ywc-retro.mdx:64,71`, `ywc-skill-author.mdx:75`. 두 도구 Arguments 가 같아진 page(auth-implement, iac-author, infra-design, infra-optimize, retro, docker-isolate)는 도구 대비 문장을 다시 본다
- [x] AC20: 14개 page 의 작업 후 grep (010 task.md 의 loop 를 `agent-legibility-audit architecture-invariants auth-implement docker-compose docker-isolate handoff iac-author infra-design infra-optimize infra-review retro skill-author tdd-ritual team-assemble` 로 좁혀 실행)과 `ac20-before.txt` 의 같은 page 행을 메모와 대조해 "유지/수정" 판정 행을 `pr-notes.md` 의 AC20 점검 표에 추가한다
- [x] Failure Modes 점검 (option 동기화)
  - 위임 전용 option: `fresh-check` "참고" 출력의 `ywc-docker-isolate` `--expect-keys` 후보가 OQ-A 판정대로 처리됐는지 확인하고 판정을 `pr-notes.md` 에 적는다
  - format·default 오류: 바꾼 option 마다 메모와 frontmatter 를 다시 대조한다 (자동 검출 없음 → owner 리뷰 잔여 위험으로 `pr-notes.md` 에 기록)
- [x] `pnpm build` 통과 확인

## Acceptance Coverage
Covers: AC12, AC17, AC20 (14개 page 행), AC1 (14개 page 의 option 차이 해소)

## Task Verify
- [x] `pnpm build` → exit 0, `98 page(s) built`
- [x] `pnpm guard` → exit 0
- [x] `` { grep -rnE -- '--delivery|--execution([^-]|$)' src/content/docs | grep -v 'skills/ywc-agentic.mdx'; grep -rn -- '--root' src/content/docs | grep -v 'skills/ywc-worktrees.mdx'; grep -rnE -- '--changed-path|--git-range 가 없' src/content/docs; grep -n -- '--review-execution' src/content/docs/skills/ywc-spec-ready.mdx src/content/docs/skills/ywc-spec-validate.mdx; grep -n -- '--bot-review-timeout-seconds' src/content/docs/skills/ywc-create-pr.mdx; grep -nE -- '--expect([ `"]|$)' src/content/docs/skills/ywc-docker-isolate.mdx; grep -rn '\$ywc-infra-review' src/content/docs | grep -vE -- '--plan-file|--scope'; grep -n -- '--delivery' docs/specification/01-overview.md; grep -n '\$ywc-infra-optimize' src/content/docs/flows/infra-cloud.mdx | grep -vE -- '--plan-file|--usage-data'; } | wc -l `` → `0`
- [x] `` grep -nE '(Codex|Claude Code) 에(는|서는) (option 없이|option 이 없|이 option 이 없|미리 보기 option 이 없|설계 경로 option 이 없|질문을 끄는 option 이 없)|`--worktree` 를 받지 않' src/content/docs/skills/{ywc-infra-review,ywc-infra-design,ywc-infra-optimize,ywc-iac-author,ywc-auth-implement,ywc-handoff,ywc-project-docs,ywc-agentic,ywc-task-executor,ywc-verify-done,ywc-skill-author,ywc-release-pr-list}.mdx | wc -l `` → `0`
- [x] `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check ywc-agent-legibility-audit ywc-architecture-invariants ywc-auth-implement ywc-docker-compose ywc-docker-isolate ywc-handoff ywc-iac-author ywc-infra-design ywc-infra-optimize ywc-infra-review ywc-retro ywc-skill-author ywc-tdd-ritual ywc-team-assemble 2>&1 | grep -E '^ywc-' | wc -l` → `0`

## Verification
- [x] app builds without error (`pnpm build`)
- [x] public guard passes (`pnpm guard`)

## Implementation Notes (optional)
- `--expect-keys` 판정 (OQ-A): 사용자 입력 — 근거: 두 도구 Arguments 에 audit 용 사용자 값으로 있고 Caller-only 표기 없음. 두 도구 공통 option 으로 수록, `--expect` 별칭은 언급하지 않음
