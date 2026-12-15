# yw-000002-020-ui-issue-skills-codex-support — Implementation Checklist

## Prerequisites
- [ ] `yw-000002-010-ui-release-fuzz-page` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [ ] 저장소 밖 snapshot 이 있다: `cat "${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src/tools/codex-skill/VERSION"` = `0.16.217-candidate.217`
- [ ] `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/ac20-before.txt` 가 있다 (010 이 만든 작업 전 기록)

## Allowed Edit Scope
- [ ] `README.md` Ownership 안에서만 수정한다

## Stop Conditions
- [ ] snapshot 이 없거나 VERSION 이 다르면 멈추고 보고한다. 다시 만들지 않는다
- [ ] snapshot 의 `tools/codex-skill/` 에 `ywc-issue-triage` 나 `ywc-issue-intake` 가 없으면 멈추고 보고한다
- [ ] 사실 메모의 option 이 FR-3 표와 다르면 메모를 따르고 Implementation Notes 에 적는다. schema 변경이 필요하면 멈추고 보고한다

## Implementation Steps
- [ ] 사실 메모 (저장소 밖) `memos/ywc-issue-triage.md`, `memos/ywc-issue-intake.md`: 도구별 option 이름·형식·기본값·필수 여부, 위치 인자, Codex `userInvoked`(`agents/openai.yaml`), 사용 case
- [ ] `skills/ywc-issue-triage.mdx`
  - `tools: [claude-code, codex]`, `sourceVersion` 에 `codex: 0.16.217-candidate.217` 추가
  - Codex option `--dry-run`, `--limit`, `<issue-or-pr-number>` 추가 (OQ-10 으로 합칠 수 있으면 기존 항목의 `tools` 에 codex 추가). Codex `userInvoked` 반영
  - Codex Tab 의 "Codex 에는 이 skill 이 없습니다" 문장(`:46`, `:63`)을 Codex 사용 예시로 교체
- [ ] `skills/ywc-issue-intake.mdx`
  - `tools: [claude-code, codex]`, `sourceVersion` 에 codex key 추가
  - option: Claude Code `--stop-after`, Codex `--dry-run`, `--issue`, `--non-interactive`, `--stop-after`. Codex `userInvoked` 반영
  - `:45`, `:60` 의 "Codex 에는 이 skill 이 없습니다" 를 Codex 사용 예시로 교체
  - `ywc-issue-triage` ↔ `ywc-issue-intake` crosslink 가 남아 있는지 확인
- [ ] Claude Code 전용 목록: `getting-started/tool-differences.mdx:28`, `guides/troubleshooting.mdx:50` 에서 `ywc-issue-triage`·`ywc-issue-intake` 를 빼고 `ywc-release-fuzz` 를 넣는다
- [ ] `guides/choosing-skills.mdx:61,163,164`, `guides/cheat-sheet.mdx:37`(Codex 열) 의 Claude Code 전용 표기를 지운다
- [ ] `flows/release-repo-ops.mdx`: issue-triage·issue-intake FlowStep 의 `tools={['claude-code']}` 제거, `:95-96`·`:108-109` 의 대체 예시를 Codex 직접 사용 예시로, `:116-117` 의 Claude Code 전용 서술 수정. `flows/autonomous-goal.mdx:59` 의 "(Claude Code 전용)" 제거
- [ ] `docs/specification/02-features.md:102` "Claude Code 전용: …" 에서 issue-triage 를 빼고 release-fuzz 를 넣는다. `docs/specification/01-overview.md:17` "한쪽에만 있는 skill" 행을 메모 기준으로(Claude Code 쪽에서 `ywc-issue-triage` 빼고 `ywc-release-fuzz` 넣기)
- [ ] AC20: `ac20-before.txt` 의 `ywc-issue-triage.mdx`·`ywc-issue-intake.mdx` 행과, 작업 후 같은 grep 에 새로 나온 줄을 메모와 대조해 "유지/수정" 판정 행을 `${TMPDIR:-/tmp}/dwl-guide-sync-20261215/pr-notes.md` 의 AC20 점검 표에 추가한다 (작업 후 grep: 010 task.md 의 loop 를 `issue-intake issue-triage` 로 좁혀 실행)
- [ ] `pnpm build` 통과 확인

## Acceptance Coverage
Covers: AC8, AC14, AC20 (issue-intake·issue-triage 행), AC1 (두 skill 의 tools·option 차이 해소)

## Task Verify
- [ ] `pnpm build` → exit 0, `98 page(s) built`
- [ ] `pnpm guard` → exit 0
- [ ] `grep -nE 'ywc-issue-(triage|intake)' src/content/docs/getting-started/tool-differences.mdx src/content/docs/guides/troubleshooting.mdx | wc -l` → `0`
- [ ] `grep -nE 'issue-(triage|intake).*(Claude Code 전용|tools=\{\[.claude-code.\]\})' src/content/docs/flows/release-repo-ops.mdx | wc -l` → `0`
- [ ] `grep -n 'issue-intake.*Claude Code 전용' src/content/docs/flows/autonomous-goal.mdx | wc -l` → `0`
- [ ] `grep -n 'Claude Code 전용: .*issue-triage' docs/specification/02-features.md | wc -l` → `0`
- [ ] `grep -n 'Codex 에는 이 skill' src/content/docs/skills/ywc-issue-triage.mdx src/content/docs/skills/ywc-issue-intake.mdx src/content/docs/flows/release-repo-ops.mdx | wc -l` → `0`
- [ ] `grep -nE 'issue-(triage|intake)" />.*Claude Code 전용' src/content/docs/guides/choosing-skills.mdx src/content/docs/guides/cheat-sheet.mdx | wc -l` → `0`
- [ ] `{ grep -L ywc-issue-intake src/content/docs/skills/ywc-issue-triage.mdx; grep -L ywc-pr-review-post src/content/docs/skills/{ywc-impl-review,ywc-handle-pr-reviews,ywc-receive-review}.mdx; grep -L ywc-release-fuzz src/content/docs/skills/ywc-verification-map.mdx src/content/docs/getting-started/tool-differences.mdx src/content/docs/guides/troubleshooting.mdx; } | wc -l` → `0`
- [ ] `grep -c 'FlowStep skill="ywc-issue-intake"' src/content/docs/flows/release-repo-ops.mdx` → `1`
- [ ] `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check ywc-issue-triage ywc-issue-intake 2>&1 | grep -E '^ywc-' | wc -l` → `0`

## Verification
- [ ] app builds without error (`pnpm build`)
- [ ] public guard passes (`pnpm guard`)

## Implementation Notes (optional)
