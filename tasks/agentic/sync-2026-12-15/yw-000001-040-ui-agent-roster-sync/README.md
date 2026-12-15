# yw-000001-040-ui-agent-roster-sync

## Purpose
agent page 와 spec 의 agent 역할 표를 2026-12-15 시점 구성(`ywc-cloud-engineer` 삭제, `ywc-infra-engineer`·`ywc-infra-reviewer` 두 도구 공통)과 일치시킨다.

## Scope
- FR-6: `agents/overview.mdx:28-29`, `agents/workers.mdx:24,31`, `agents/advisors.mdx:28-34`, `docs/specification/02-features.md:133-135`

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-6-agent-page-ac1-ac5`
- `scripts/fresh-check.mjs:199-211` — agent 표 2열을 도구로 센다

### Summary
overview 의 전용 목록을 고치고, workers·advisors 표의 2열(도구)을 `Claude Code, Codex` 로 바꾼다. `ywc-cloud-engineer` 행과 관련 문장을 지우고, 남는 내용이 없으면 `## 도구에 없는 agent` 절도 지운다. spec 의 agent 역할 표를 공통 10 / Claude Code 전용 3 / Codex 전용 2 로 맞춘다. agent 개수 표기를 새로 넣지 않는다.

### Out of Scope (from spec)
- agent 의 내부 동작 서술 (어느 skill 이 쓰는지 관계만 쓴다, OQ-12)
- `docs/specification/` 의 skill·agent 개수 숫자 — 050

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000001-030-ui-issue-triage-codex-support` — `02-features.md` 를 순서대로 수정

### Depended By
- `yw-000001-050-ui-baseline-versions-counts` — agent page 의 `verifiedAt` 갱신과 AC1 최종 판정

## Key Files
- `src/content/docs/agents/overview.mdx`
- `src/content/docs/agents/workers.mdx`
- `src/content/docs/agents/advisors.mdx`
- `docs/specification/02-features.md` — `:133-135`

## Notes
- overview 만 고치면 AC1 이 통과하지 않는다. fresh-check 는 workers·advisors 표의 2열로 agent 를 센다.
- 역할 설명이 바뀌었는지 사실 메모로 확인한다.

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default

### Ownership
- `src/content/docs/agents/overview.mdx`, `agents/workers.mdx`, `agents/advisors.mdx`
- `docs/specification/02-features.md:133-135`

### Owned Interface
- (None)

### Shared Surfaces
- `docs/specification/02-features.md` — 010·030·050 도 다른 줄을 수정

### Conflicts With
- `yw-000001-050-ui-baseline-versions-counts` — `02-features.md`, agent page frontmatter

### Parallelizable After
- `yw-000001-030-ui-issue-triage-codex-support` merged

### Task Verify
- `pnpm build` (exit 0)
- AC5 grep → `0`
- AC13 grep → `2`

## Out of Scope
- 새 agent page 추가, agent 표 구조 변경
