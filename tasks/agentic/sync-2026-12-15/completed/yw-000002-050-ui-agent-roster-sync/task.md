# yw-000002-050-ui-agent-roster-sync — Implementation Checklist

## Prerequisites
- [ ] `yw-000002-020-ui-issue-skills-codex-support` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [ ] 저장소 밖 snapshot 이 있다: `cat "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src/tools/codex-skill/VERSION"` = `0.16.217-candidate.217`

## Allowed Edit Scope
- [ ] `README.md` Ownership 안에서만 수정한다

## Stop Conditions
- [ ] snapshot 이 없거나 VERSION 이 다르면 멈추고 보고한다. 다시 만들지 않는다
- [ ] snapshot 의 `tools/claude-code/agents/`·`tools/codex-skill/agents/` 의 agent 구성이 Notes 의 구성(공통 10, Claude Code 전용 3, Codex 전용 2)과 다르면 멈추고 보고한다

## Implementation Steps
- [ ] 저장소 밖 메모 `memos/agents.md`: 두 도구의 agent 목록, infra 두 agent 를 어느 skill 이 쓰는지
- [ ] `agents/overview.mdx:28-29`: Claude Code 전용 행에서 `ywc-infra-engineer`·`ywc-infra-reviewer` 를 빼 공통 행으로 옮기고, Codex 전용 행에서 `ywc-cloud-engineer` 를 뺀다. 개수 표기는 넣지 않는다
- [ ] `agents/workers.mdx`: `ywc-infra-engineer` 행(`:24`)의 2열을 `Claude Code, Codex` 로, `:31` 의 Codex 에 없는 agent 목록에서 `ywc-infra-engineer` 를 뺀다
- [ ] `agents/advisors.mdx`: `ywc-infra-reviewer` 행의 2열을 `Claude Code, Codex` 로, `ywc-cloud-engineer` 행(`:29`)과 `:33-34` 문장 삭제. 남는 내용이 없으면 `## 도구에 없는 agent` 절(`:31`) 삭제 (이 절로 가는 anchor link 가 다른 page 에 있으면 함께 고친다 — links-validator)
- [ ] `docs/specification/02-features.md:133-135`: 공통 (8) → (10) 에 infra-engineer·infra-reviewer 추가, Claude Code 전용 backend-coder·frontend-coder·qa-engineer (3), Codex 전용 complexity-cleaner·test-hardener (2), cloud-engineer 삭제
- [ ] `pnpm build` 통과 확인

## Acceptance Coverage
Covers: AC5, AC13, AC16, AC1 (agent 차이 해소)

## Task Verify
- [ ] `pnpm build` → exit 0, `98 page(s) built`
- [ ] `pnpm guard` → exit 0
- [ ] `grep -rn 'cloud-engineer' src/content/docs docs/specification | wc -l` → `0`
- [ ] `` grep -nE '^\| `ywc-infra-(engineer|reviewer)` \| Claude Code, Codex' src/content/docs/agents/workers.mdx src/content/docs/agents/advisors.mdx | wc -l `` → `2`
- [ ] `{ grep -nE '^\| (Claude Code|Codex) 전용 \|.*ywc-(infra-engineer|infra-reviewer|cloud-engineer)' src/content/docs/agents/overview.mdx; grep -n 'Codex 에는.*infra-engineer' src/content/docs/agents/workers.mdx; } | wc -l` → `0`
- [ ] `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check 2>&1 | grep -c '^agents:'` → `0`

## Verification
- [ ] app builds without error (`pnpm build`)
- [ ] public guard passes (`pnpm guard`)

## Implementation Notes (optional)
