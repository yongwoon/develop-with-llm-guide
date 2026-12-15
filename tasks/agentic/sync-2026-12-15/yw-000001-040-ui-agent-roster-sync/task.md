# yw-000001-040-ui-agent-roster-sync — Implementation Checklist

## Prerequisites
- [ ] `yw-000001-030-ui-issue-triage-codex-support` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [ ] 저장소 밖 snapshot 이 있다 (없으면 010 의 FR-1 절차로 다시 만든다)

## Allowed Edit Scope
- [ ] `README.md` Ownership 안에서만 수정한다

## Stop Conditions
- [ ] snapshot 의 agent 구성이 spec(공통 10, Claude Code 전용 3, Codex 전용 2, 합계 15)과 다르면 멈추고 보고한다

## Implementation Steps
- [ ] snapshot 의 Claude Code·Codex agent 목록을 저장소 밖 메모로 정리하고 infra 두 agent 의 역할 설명 변경 여부를 확인한다
- [ ] `agents/overview.mdx:28-29`: Claude Code 전용에서 `ywc-infra-engineer`·`ywc-infra-reviewer` 를 빼 공통으로, Codex 전용에서 `ywc-cloud-engineer` 를 뺀다. 개수 표기는 넣지 않는다
- [ ] `agents/workers.mdx:24`: `ywc-infra-engineer` 행 2열을 `Claude Code, Codex` 로. `:31` 의 Codex 에 없는 agent 목록에서 뺀다
- [ ] `agents/advisors.mdx`: `ywc-infra-reviewer` 행 2열을 `Claude Code, Codex` 로, `ywc-cloud-engineer` 행(`:29`)과 `:33-34` 문장 삭제. 남는 내용이 없으면 `## 도구에 없는 agent` 절도 삭제
- [ ] `docs/specification/02-features.md:133-135`: 공통 (8)→(10), Claude Code 전용 backend-coder·frontend-coder·qa-engineer (3), Codex 전용 complexity-cleaner·test-hardener (2), cloud-engineer 삭제
- [ ] `pnpm build` 통과 확인

## Acceptance Coverage
Covers: AC5, AC13, AC1 (agent 차이 해소)

## Task Verify
- [ ] `pnpm build` → exit 0
- [ ] `pnpm guard` → exit 0
- [ ] `grep -rn 'cloud-engineer' src/content/docs docs/specification | wc -l` → `0`
- [ ] `` grep -nE '^\| `ywc-infra-(engineer|reviewer)` \| Claude Code, Codex' src/content/docs/agents/workers.mdx src/content/docs/agents/advisors.mdx | wc -l `` → `2`
- [ ] `FRESH_CHECK_SOURCE=<snapshot src> pnpm fresh-check` 출력에 agent 차이가 없다

## Verification
- [ ] app builds without error (`pnpm build`)
- [ ] public guard passes (`pnpm guard`)

## Implementation Notes (optional)
