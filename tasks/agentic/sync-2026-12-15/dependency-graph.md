# Task Dependency Graph — sync-2026-12-15

- Source spec: `docs/ywc-plans/20261215-sync-2026-12-15.md` (Iteration 12 반영)
- Language: ko / Granularity: llm / Generated: 2026-12-15
- Base branch: `content/sync-2026-12-15`

## Phase yw-000002 — develop-with-llm 2026-12-15 content sync
- `yw-000002-010-ui-release-fuzz-page` → (root)
- `yw-000002-020-ui-issue-skills-codex-support` → depends on `yw-000002-010`
- `yw-000002-030-ui-sync-options-workflow` → depends on `yw-000002-020`
- `yw-000002-040-ui-sync-options-infra-tooling` → depends on `yw-000002-030`
- `yw-000002-050-ui-agent-roster-sync` → depends on `yw-000002-020`
- `yw-000002-060-ui-versions-counts-final-gate` → depends on `yw-000002-040`, `yw-000002-050`

> Phase `yw-000001` 은 낡은 baseline 으로 만든 이전 task set 이며 삭제했다 (`agentic-log.md` Iteration 1). 이 set 은 spec 을 guide `origin/main` 기준으로 다시 잰 뒤 새로 만든 것이다.

## Parallel Execution Notes
- Initial ready set: `yw-000002-010-ui-release-fuzz-page`
- 기본은 010 → 020 → 030 → 040 → 050 → 060 순차 실행이다. 010·020·030 은 `flows/release-repo-ops.mdx`, `guides/{troubleshooting,cheat-sheet,choosing-skills}.mdx`, `docs/specification/{01-overview,02-features}.md` 를 이어서 수정한다.
- `yw-000002-050` 은 agent page 와 `02-features.md:133-135` 만 수정하므로 020 merge 뒤 030·040 과 병렬로 돌릴 수 있다 (file 이 겹치지 않음).
- 030 과 040 은 AC12·AC17 을 나눠 맡는다. 040 이 두 AC 의 전체 명령을 판정하므로 040 은 030 뒤에 실행한다.
- 모든 task 는 저장소 밖 `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/` 의 snapshot(`src/`, Codex VERSION `0.16.217-candidate.217`)을 재사용하고, 사실 메모(`memos/`)·작업 전 기록(`ac20-before.txt`, 010 이 생성)·PR 설명 초안(`pr-notes.md`)을 이어 쓴다. snapshot 이 없거나 VERSION 이 다르면 멈춘다.
- `yw-000002-060` 은 모든 page frontmatter 를 수정하고 최종 gate(AC1–AC3, AC6, AC11 과 전체 회귀)를 판정하므로 반드시 마지막에 단독 실행한다.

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
