# yw-000001-030-ui-issue-triage-codex-support — Manual Test

## Scenario 1: SkillCard 도구 표시 (AC8)
Steps:
1. `pnpm build && pnpm preview` 후 `/develop-with-llm-guide/skills/ywc-issue-triage/` 를 연다
Expected Result: SkillCard 에 Claude Code 와 Codex 두 도구가 표시되고, 사용 case 에 Codex Tab 이 있다.

## Scenario 2: Claude Code 전용 목록 (AC8, AC14)
Steps:
1. `/develop-with-llm-guide/getting-started/tool-differences/` 와 `/guides/troubleshooting/` 를 연다
Expected Result: Claude Code 전용 목록에 `ywc-issue-triage` 가 없고 `ywc-release-fuzz` 가 있으며, 그 link 가 `ywc-release-fuzz` page 로 이동한다.

## Scenario 3: release-repo-ops 흐름
Steps:
1. `/develop-with-llm-guide/flows/release-repo-ops/` 를 연다
Expected Result: issue-triage 단계에 Claude Code 전용 표시가 없고, Codex 예시가 직접 사용 예시로 바뀌어 있다.
