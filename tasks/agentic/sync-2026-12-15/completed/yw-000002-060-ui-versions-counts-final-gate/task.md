# yw-000002-060-ui-versions-counts-final-gate — Implementation Checklist

## Prerequisites
- [x] `yw-000002-040-ui-sync-options-infra-tooling` 와 `yw-000002-050-ui-agent-roster-sync` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [x] 저장소 밖 snapshot 이 있다: `cat "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src/tools/codex-skill/VERSION"` = `0.16.217-candidate.217`, `.../tools/claude-code/VERSION` = `1.0.1`
- [x] `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/ac20-before.txt`(59줄)과 `pr-notes.md` 가 있다

## Allowed Edit Scope
- [x] `README.md` Ownership 안에서만 수정한다. 본문 content 는 바꾸지 않는다

## Stop Conditions
- [x] snapshot 이 없거나 VERSION 이 다르면 멈추고 보고한다. 다시 만들지 않는다
- [x] version 갱신 전 `fresh-check` 에 `stale:` 외의 차이(option·tools·agent·page)가 남아 있으면 앞 task 의 누락이므로 멈추고 보고한다. 이 task 에서 option 을 고치지 않는다
- [x] 사실 메모 확인에서 내용 차이가 발견된 page 가 있으면 그 page 의 `verifiedAt` 은 갱신하지 않고 보고한다
- [x] AC4–AC19 회귀 grep 이 기대값과 다르면 해당 task 의 누락으로 보고한다

## Implementation Steps
- [x] 사전 확인: `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check 2>&1 | grep -E '^ywc-|^agents:|^skill page 없음' | wc -l` → `0` (남은 것은 `stale:` 행뿐)
- [x] FR-7 version: `grep -rln '0.16.164-candidate.90' src/content/docs` 의 page(90개)에서 `sourceVersion` 의 codex 값만 `0.16.217-candidate.217` 로 바꾼다. codex key 가 없는 page 에 추가하지 않는다. 본문의 다른 version 문자열은 건드리지 않는다
- [x] FR-7 확인일: 각 page 를 사실 메모·`fresh-check` 결과와 대조해 차이 없음을 확인한 뒤 `verifiedAt: "2026-12-15"`(실제 확인일, 따옴표 유지)로 바꾼다. 날짜만 바꾸지 않는다 (Failure Modes: version 갱신)
- [x] FR-8 개수 표기
  - `README.md:10` 63개 → 66개, `AGENTS.md:11` "63 vs 49" → "66 vs 49", `docs/tech-stack.md:91,94` 63개 → 66개
  - `docs/specification/01-overview.md:16-18,28,30`, `02-features.md:12,30,75,87,111,128`, `03-data.md:11,157,173`, `06-requirements.md:163,165,166,168`, `07-glossary.md:7-8,16` 를 Claude Code 65 / Codex 62 / 합집합 66, agent 13 / 12 / 15 (`06-requirements.md:168` 은 합계 15행) 로
  - `docs/specification/README.md` 이력 표에 이번 갱신 행 추가, `:2` Last updated 갱신
  - 과거 서술(Out of Scope 목록)은 그대로 둔다
- [x] AC20 점검 표 완성
  - 작업 후 줄: 010 task.md 의 31개 page loop 를 다시 실행해 `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/ac20-after.txt` 에 저장
  - 작업 후에만 나온 줄 수: `D="${TMPDIR:-/tmp}/dwl-guide-sync-20261215"; comm -13 <(sed -E 's/^([^:]+):[0-9]+:/\1:/' "$D/ac20-before.txt" | sort -u) <(sed -E 's/^([^:]+):[0-9]+:/\1:/' "$D/ac20-after.txt" | sort -u) | wc -l`
  - `pr-notes.md` 의 점검 표 행 수 = 59 + 위 값 인지 확인하고, 빠진 행이 있으면 해당 page 를 판정해 채운다 ("수정" 행은 12/15 두 도구 Arguments 와 맞는지 owner 확인 항목)
- [x] PR 설명 초안 정리 (`pr-notes.md`): README Notes 의 항목이 모두 있는지 확인. 최종 gate 출력 요약(fresh-check, build page 수, guard)을 붙인다
- [x] 공개 위생: `grep -rnE '/U[s]ers/|/v[a]r/folders|/p[r]ivate/tmp' docs/ywc-plans tasks/agentic/sync-2026-12-15 "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/pr-notes.md" | wc -l` → `0`. private 저장소 commit hash·내부 dot file 이름이 규칙 설명 외에 없는지 같은 범위를 읽어 확인한다
- [x] 최종 gate 실행 (Task Verify 전체)과 결과를 Implementation Notes 에 기록

## Acceptance Coverage
Covers: AC1, AC2, AC3, AC6, AC11, AC10, AC20 (점검 표 행 수 확인), 회귀 확인 AC4, AC5, AC7, AC8, AC9, AC12, AC13, AC14, AC15, AC16, AC17, AC18, AC19

## Task Verify
- [x] `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check` → exit 0, `fresh-check: 차이 없음` (참고 출력은 허용)
- [x] `pnpm build` → exit 0, `98 page(s) built`
- [x] `pnpm guard` → exit 0, `guard: passed`
- [x] `` grep -rnE 'ko\|ja\|en\|zh\|es|`(zh|es)`|zh-cn|중국어|스페인어|다섯 코드' src/content/docs | wc -l `` → `0`
- [x] `grep -rn 'cloud-engineer' src/content/docs docs/specification | wc -l` → `0`
- [x] `grep -rln '0.16.164-candidate.90' src/content/docs | wc -l` → `0`
- [x] `grep -rlE 'verifiedAt: "2026-(10|11)-|verifiedAt: "2026-12-0' src/content/docs | wc -l` → `0`
- [x] `grep -rl 'codex: 0.16.217-candidate.217' src/content/docs | wc -l` → `92`
- [x] `grep -rl 'verifiedAt: "2026-12-1' src/content/docs | wc -l` → `96`
- [x] `grep -c 'FlowStep skill="ywc-release-fuzz"' src/content/docs/flows/testing-verification.mdx src/content/docs/flows/release-repo-ops.mdx` → 두 file 모두 `:1`; `grep -c 'FlowStep skill="ywc-issue-intake"' src/content/docs/flows/release-repo-ops.mdx` → `1`; `grep -oE 'release-fuzz|issue-intake|pr-review-post' docs/specification/02-features.md | sort -u | wc -l` → `3`
- [x] AC8 grep 7종 (020 task.md 의 Task Verify 와 같은 명령) → 모두 `0`
- [x] `grep -nE 'Phase|Step [0-9]|subagent' src/content/docs/skills/ywc-release-fuzz.mdx | wc -l` → `0`
- [x] `grep -nE '63개|skill 63|합집합 63|총 63|합계 63|\| 63 \||63 vs|16개 agent|합집합 16|agent 17|Codex 11개|62개 \| 59개|13개 \| 11개|\| 63 \(SC001\)|63 page|63행|합계 17행' README.md AGENTS.md docs/tech-stack.md docs/specification/{01-overview,02-features,03-data,06-requirements,07-glossary}.md | grep -v 'OQ-01' | grep -vE '06-requirements.md:(29|205):' | wc -l` → `0`
- [x] AC12 grep (040 task.md 의 Task Verify 와 같은 명령) → `0`
- [x] `` grep -nE '^\| `ywc-infra-(engineer|reviewer)` \| Claude Code, Codex' src/content/docs/agents/workers.mdx src/content/docs/agents/advisors.mdx | wc -l `` → `2`
- [x] `{ grep -L ywc-issue-intake src/content/docs/skills/ywc-issue-triage.mdx; grep -L ywc-pr-review-post src/content/docs/skills/{ywc-impl-review,ywc-handle-pr-reviews,ywc-receive-review}.mdx; grep -L ywc-release-fuzz src/content/docs/skills/ywc-verification-map.mdx src/content/docs/getting-started/tool-differences.mdx src/content/docs/guides/troubleshooting.mdx; } | wc -l` → `0`
- [x] `{ for o in expected-operation repo-common-dir state-file; do grep -E "claude-code: \[[^]]*--$o" src/content/docs/skills/ywc-worktrees.mdx; done; grep -E 'codex: \[[^]]*--worktree-path' src/content/docs/skills/ywc-finish-branch.mdx; } | wc -l` → `4`
- [x] `{ grep -nE '^\| (Claude Code|Codex) 전용 \|.*ywc-(infra-engineer|infra-reviewer|cloud-engineer)' src/content/docs/agents/overview.mdx; grep -n 'Codex 에는.*infra-engineer' src/content/docs/agents/workers.mdx; } | wc -l` → `0`
- [x] AC17 grep (040 task.md 의 Task Verify 와 같은 명령) → `0`
- [x] `sed -n '/^| 분류 | 수 |/,/^$/p' docs/specification/02-features.md | awk -F'|' 'NR>2{s+=$3; n+=gsub(/release-fuzz|issue-intake|pr-review-post/,"")} END{print s, n}'` → `66 3`
- [x] AC19 grep (030 task.md 의 Task Verify 와 같은 명령) → `0`
- [x] `grep -c 'name: --spec' src/content/docs/skills/ywc-impl-review.mdx` → `1`
- [x] AC20: `pr-notes.md` 점검 표 행 수 = 59 + 작업 후에만 나온 줄 수
- [x] AC10: test.md Scenario 1

## Verification
- [x] app builds without error (`pnpm build`)
- [x] public guard passes (`pnpm guard`)

## Implementation Notes (optional)
- 최종 gate (2026-12-15): fresh-check 차이 없음, build 98 page, guard passed, AC4–AC19 회귀 grep 모두 기대값, AC10 검색 1위, AC20 점검 표 61행 (59 + 2)
