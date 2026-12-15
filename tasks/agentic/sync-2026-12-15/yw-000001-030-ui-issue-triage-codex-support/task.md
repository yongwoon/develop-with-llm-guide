# yw-000001-030-ui-issue-triage-codex-support — Implementation Checklist

## Prerequisites
- [ ] `yw-000001-020-ui-sync-skill-options` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [ ] 저장소 밖 snapshot 이 있다 (없으면 010 의 FR-1 절차로 다시 만든다)

## Allowed Edit Scope
- [ ] `README.md` Ownership 안에서만 수정한다

## Stop Conditions
- [ ] snapshot 의 Codex 쪽에 `ywc-issue-triage` 가 없으면 멈추고 보고한다
- [ ] 사실 메모의 Codex option 이 FR-3 표(`--dry-run`, `--limit`, `<issue-or-pr-number>`)와 다르면 메모를 따르고 Implementation Notes 에 적는다

## Implementation Steps
- [ ] 저장소 밖 사실 메모 `memos/ywc-issue-triage.md` 에 Codex 쪽 option·`userInvoked`(Codex `agents/openai.yaml`)를 추가한다
- [ ] `skills/ywc-issue-triage.mdx`
  - `tools: [claude-code, codex]`, `sourceVersion` 에 `codex: 0.16.217-candidate.217`
  - Codex option 추가. Claude Code 와 같은 이름·형식이면 기존 항목의 `tools` 에 codex 를 더하고, 아니면 별도 항목
  - 메모의 Codex `userInvoked` 값을 반영 (false 면 codex key 생략)
  - 사용 case 의 Tabs 에 Codex TabItem 예시 추가
- [ ] `getting-started/tool-differences.mdx:28`, `guides/troubleshooting.mdx:45`: Claude Code 전용 목록에서 `ywc-issue-triage` 를 빼고 `ywc-release-fuzz` 를 넣는다
- [ ] `flows/release-repo-ops.mdx`: issue-triage FlowStep 의 `tools={['claude-code']}` 제거, `:86-` Codex 대체 예시를 Codex 에서 직접 쓰는 예시로, `:102` 의 Claude Code 전용 서술 수정
- [ ] `docs/specification/02-features.md:102`: "Claude Code 전용" 목록에서 issue-triage 를 빼고 release-fuzz 를 넣는다
- [ ] `pnpm build` 통과 확인

## Acceptance Coverage
Covers: AC8, AC14 (tool-differences·troubleshooting 의 release-fuzz), AC1 (issue-triage 차이 해소)

## Task Verify
- [ ] `pnpm build` → exit 0
- [ ] `pnpm guard` → exit 0
- [ ] `grep -n 'ywc-issue-triage' src/content/docs/getting-started/tool-differences.mdx src/content/docs/guides/troubleshooting.mdx | wc -l` → `0`
- [ ] `grep -nE 'issue-triage.*(Claude Code 전용|tools=\{\[.claude-code.\]\})' src/content/docs/flows/release-repo-ops.mdx | wc -l` → `0`
- [ ] `grep -n 'Claude Code 전용: .*issue-triage' docs/specification/02-features.md | wc -l` → `0`
- [ ] `{ grep -L ywc-issue-intake src/content/docs/skills/ywc-issue-triage.mdx; grep -L ywc-pr-review-post src/content/docs/skills/ywc-impl-review.mdx src/content/docs/skills/ywc-handle-pr-reviews.mdx src/content/docs/skills/ywc-receive-review.mdx; grep -L ywc-release-fuzz src/content/docs/skills/ywc-verification-map.mdx src/content/docs/getting-started/tool-differences.mdx src/content/docs/guides/troubleshooting.mdx; } | wc -l` → `0`

## Verification
- [ ] app builds without error (`pnpm build`)
- [ ] public guard passes (`pnpm guard`)

## Implementation Notes (optional)
