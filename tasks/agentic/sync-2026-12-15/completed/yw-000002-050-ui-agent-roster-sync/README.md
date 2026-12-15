# yw-000002-050-ui-agent-roster-sync

## Purpose
12/15 시점 Codex agent 구성 변경(`ywc-cloud-engineer` 삭제, `ywc-infra-engineer`·`ywc-infra-reviewer` 추가)을 agent page 와 spec 의 agent 역할 표에 반영한다.

## Scope
- FR-6: `agents/overview.mdx:28-29` 분류 표, `agents/workers.mdx:24,31`, `agents/advisors.mdx:28-34`, `docs/specification/02-features.md:133-135` agent 역할 표

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-6-agent-page-ac1-ac5` — 수정 위치와 빈 절 삭제 규칙
- `docs/ywc-plans/20261215-sync-2026-12-15.md#existing-constraints-touched` — `fresh-check.mjs:199-211` 의 agent 판독(표 2열)
- `docs/specification/02-features.md` — agent 역할 표

### Summary
`fresh-check` 는 `kind: agent` page 표의 1열(agent 이름)·2열(도구)로 agent 를 세므로, `workers.mdx`·`advisors.mdx` 표의 2열을 `Claude Code, Codex` 로 고쳐야 AC1 이 통과한다. `overview.mdx` 의 분류 표는 `fresh-check` 가 세지 않으므로 AC16 으로 따로 확인한다. agent 개수 표기는 overview 에 새로 넣지 않는다. agent 역할 설명은 어느 skill 이 쓰는지 관계만 쓴다 (OQ-12).

### Out of Scope (from spec)
- spec 의 agent 개수 표기(`01-overview.md:28,30`, `03-data.md:173`, `06-requirements.md:168` 등) — `yw-000002-060` (FR-8)

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000002-020-ui-issue-skills-codex-support` — `docs/specification/02-features.md` 를 이어서 수정 (file 은 030·040 과 겹치지 않는다)

### Depended By
- `yw-000002-060-ui-versions-counts-final-gate`

## Key Files
- `src/content/docs/agents/overview.mdx`
- `src/content/docs/agents/workers.mdx`
- `src/content/docs/agents/advisors.mdx`
- `docs/specification/02-features.md:133-135`

## Notes
- 새 구성: 두 도구 공통 10, Claude Code 전용 3(backend-coder, frontend-coder, qa-engineer), Codex 전용 2(complexity-cleaner, test-hardener), 합집합 15.
- `advisors.mdx`: `ywc-cloud-engineer` 행(`:29`)과 `:33-34` 두 문장을 지우고, `## 도구에 없는 agent` 절(`:31`)에 남는 내용이 없으면 절도 지운다.
- 범위 밖 (owner 결정): 12/15 기준 merge 뒤의 agent 변경은 반영하지 않는다.

## Parallel Execution Metadata

- Model Hint: haiku — 표 몇 행의 기계적 수정

### Ownership
- `src/content/docs/agents/overview.mdx`, `workers.mdx`, `advisors.mdx` — 본문 (frontmatter `verifiedAt`·`sourceVersion` 은 060)
- `docs/specification/02-features.md:133-135`

### Owned Interface
- (None)

### Shared Surfaces
- `docs/specification/02-features.md` — 010, 020, 060 이 다른 줄을 수정

### Conflicts With
- `yw-000002-060-ui-versions-counts-final-gate` — agent page frontmatter, `02-features.md`

### Parallelizable After
- `yw-000002-020-ui-issue-skills-codex-support` merged (030·040 과 file 이 겹치지 않아 병렬 가능)

### Task Verify
- `pnpm build` (exit 0), `pnpm guard` (exit 0)
- AC5 → `0`, AC13 → `2`, AC16 → `0`, `fresh-check` 의 `agents:` 행 → `0`

## Out of Scope
- agent 정의의 내부 동작 서술 (CN004)
- schema·script 변경
