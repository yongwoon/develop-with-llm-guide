# Task Dependency Graph — sync-2026-12-15

- Source spec: `docs/ywc-plans/20261215-sync-2026-12-15.md` (Iteration 13 반영)
- Language: ko / Granularity: llm / Generated: 2026-12-15
- Base branch: `content/sync-2026-12-15`

## Phase yw-000002 — done
- Completed: `yw-000002-010-ui-release-fuzz-page`, `yw-000002-020-ui-issue-skills-codex-support`, `yw-000002-030-ui-sync-options-workflow`, `yw-000002-040-ui-sync-options-infra-tooling`, `yw-000002-050-ui-agent-roster-sync`, `yw-000002-060-ui-versions-counts-final-gate`

## Phase yw-000003
- `yw-000003-010-ui-option-values-final-gate` ← `yw-000002-060-ui-versions-counts-final-gate` (option 값 차이 수정, 03-data 합계, AC1–AC21 gate)

## Visual Dependency Graph (Optional)

```mermaid
graph LR
  subgraph Phase yw-000002
    A[010 release-fuzz-page] --> B[020 issue-skills-codex]
    B --> C[030 options-workflow]
    C --> D[040 options-infra-tooling]
    B --> E[050 agent-roster]
    D --> F[060 versions-counts-final-gate]
    E --> F
  end
```

## Open Questions
- OQ-B (owner, `ywc-mission`): `docs/mission.md` SC001 의 "63개" 갱신 여부. 이 task set 은 mission 을 수정하지 않는다.
- OQ-C: PR 단위. 기본은 PR 1개(branch `content/sync-2026-12-15`). 리뷰가 어려우면 010·020 과 나머지로 나눌 수 있다.
- OQ-D (결정 유지): `ywc-pr-review-post` 는 FlowStep 없이 `flows/pr-review-merge.mdx` 본문 link 로 둔다.
- OQ-A 의 남은 두 판정(`ywc-create-pr` `--evidence-not-applicable` → 030, `ywc-docker-isolate` `--expect-keys` → 040)은 사실 메모로 정하고 PR 설명에 적어 owner 가 리뷰에서 확인한다.
