# yw-000001-030-ui-issue-triage-codex-support

## Purpose
`ywc-issue-triage` 가 Codex 에서도 쓰이게 된 사실을 반영하고, Claude Code 전용 목록을 최신 상태(`ywc-release-fuzz` 추가)로 맞춘다 (SC002).

## Scope
- FR-5: `skills/ywc-issue-triage.mdx` 의 tools·sourceVersion·Codex option·Codex 예시, `getting-started/tool-differences.mdx:28`·`guides/troubleshooting.mdx:45` 의 Claude Code 전용 목록, `flows/release-repo-ops.mdx:36,86-,102`, `docs/specification/02-features.md:102`

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-5-ywc-issue-triage-의-codex-지원-ac8`
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-3-기존-skill-page-의-option-동기화-ac1` — issue-triage 의 Codex option 행
- `src/content.config.ts:71-77` — sourceVersion key 와 tools 일치 규칙

### Summary
issue-triage page 에 codex 를 추가하고(`sourceVersion` codex key 포함), Codex option(`--dry-run`, `--limit`, 위치 인자 `<issue-or-pr-number>`)과 Codex Tab 예시를 넣는다. 두 guide 의 Claude Code 전용 목록에서 issue-triage 를 빼고 release-fuzz 를 넣는다. release-repo-ops 흐름의 Claude Code 전용 표기와 Codex 대체 예시를 고친다.

### Out of Scope (from spec)
- 다른 skill 의 option 동기화 — 020
- 전체 page 의 `sourceVersion`·`verifiedAt` 갱신 — 050

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000001-010-ui-new-skill-pages` — `ywc-release-fuzz` page 가 있어야 Claude Code 전용 목록에서 link 할 수 있다
- `yw-000001-020-ui-sync-skill-options` — `guides/common-options.mdx` 등 같은 file 을 먼저 정리

### Depended By
- `yw-000001-050-ui-baseline-versions-counts` — issue-triage 의 codex key 가 있어야 AC6 의 `92` 가 맞는다

## Key Files
- `src/content/docs/skills/ywc-issue-triage.mdx`
- `src/content/docs/getting-started/tool-differences.mdx`
- `src/content/docs/guides/troubleshooting.mdx`
- `src/content/docs/flows/release-repo-ops.mdx`
- `docs/specification/02-features.md` — `:102` 한 줄

## Notes
- `sourceVersion` 에 넣는 codex 값은 `0.16.217-candidate.217`.
- `troubleshooting.mdx:45` 는 해당 page 에 Codex 대체 방법이 있다고 안내한다. `ywc-release-fuzz` page 에 Codex 대체 안내가 있는지 확인한다 (010 에서 작성).

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default

### Ownership
- `src/content/docs/skills/ywc-issue-triage.mdx` (frontmatter·Codex Tab)
- `src/content/docs/getting-started/tool-differences.mdx` — Claude Code 전용 목록 줄
- `src/content/docs/guides/troubleshooting.mdx` — Claude Code 전용 목록 줄
- `src/content/docs/flows/release-repo-ops.mdx` — issue-triage FlowStep 의 tools, Codex 대체 예시, `:102` 서술
- `docs/specification/02-features.md:102`

### Owned Interface
- (None — 기존 page 수정만)

### Shared Surfaces
- `flows/release-repo-ops.mdx` — 010 이 FlowStep 을 추가한 file
- `docs/specification/02-features.md` — 010·040·050 도 다른 줄을 수정

### Conflicts With
- `yw-000001-010-ui-new-skill-pages` — `release-repo-ops.mdx`, `ywc-issue-triage.mdx`, `02-features.md`
- `yw-000001-050-ui-baseline-versions-counts` — `ywc-issue-triage.mdx` frontmatter

### Parallelizable After
- `yw-000001-020-ui-sync-skill-options` merged

### Task Verify
- `pnpm build` (exit 0)
- AC8 grep 3종 → 각 `0`
- AC14 grep → `0`

## Out of Scope
- issue-triage 의 사용 case 재작성 (Codex 예시 추가만)
