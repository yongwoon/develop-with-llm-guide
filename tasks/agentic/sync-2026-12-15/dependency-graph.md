# Task Dependency Graph — sync-2026-12-15

- Source spec: `docs/ywc-plans/20261215-sync-2026-12-15.md`
- Language: ko / Granularity: llm / Generated: 2026-12-15
- Base branch: `content/sync-2026-12-15`

## Phase yw-000001 — develop-with-llm 2026-12-15 content sync
- `yw-000001-010-ui-new-skill-pages` → (root)
- `yw-000001-020-ui-sync-skill-options` → depends on `yw-000001-010`
- `yw-000001-030-ui-issue-triage-codex-support` → depends on `yw-000001-010`, `yw-000001-020`
- `yw-000001-040-ui-agent-roster-sync` → depends on `yw-000001-030`
- `yw-000001-050-ui-baseline-versions-counts` → depends on `yw-000001-040`

## Parallel Execution Notes
- Initial ready set: `yw-000001-010-ui-new-skill-pages`
- 모든 task 를 순서대로 실행한다. 여러 task 가 같은 file(skill page frontmatter, `guides/common-options.mdx`, `flows/release-repo-ops.mdx`, `docs/specification/02-features.md`)을 수정하므로 병렬 실행하지 않는다.
- `yw-000001-050` 은 모든 page 의 frontmatter 를 수정하고 최종 gate(AC1–AC3, AC6, AC11)를 판정하므로 반드시 마지막이다.

## Visual Dependency Graph (Optional)

```mermaid
graph LR
  subgraph Phase yw-000001
    A[010 new-skill-pages] --> B[020 sync-skill-options]
    B --> C[030 issue-triage-codex]
    A --> C
    C --> D[040 agent-roster]
    D --> E[050 versions-counts]
  end
```

## Open Questions
- (None — OQ-A 는 2026-12-15 owner 결정으로 해결. 모든 FR 에 AC 가 있다)
