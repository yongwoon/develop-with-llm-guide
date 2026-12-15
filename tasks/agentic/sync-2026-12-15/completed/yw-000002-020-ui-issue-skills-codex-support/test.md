# yw-000002-020-ui-issue-skills-codex-support — Manual Test

## Scenario 1: SkillCard 도구 표시 (AC8)
Steps:
1. `pnpm build && pnpm preview` 후 `/develop-with-llm-guide/skills/ywc-issue-triage/` 와 `/develop-with-llm-guide/skills/ywc-issue-intake/` 를 연다
Expected Result: 두 page 모두 SkillCard 에 Claude Code 와 Codex 두 도구가 표시되고, 사용 case 의 Codex Tab 에 "Codex 에는 이 skill 이 없습니다" 대신 Codex 사용 예시가 있다.

## Scenario 2: Claude Code 전용 목록 (AC8, AC14)
Steps:
1. `/develop-with-llm-guide/getting-started/tool-differences/` 와 `/develop-with-llm-guide/guides/troubleshooting/` 를 연다
Expected Result: Claude Code 전용 목록에 `ywc-issue-triage`·`ywc-issue-intake` 가 없고 `ywc-release-fuzz` 가 있으며, 그 link 가 `ywc-release-fuzz` page 의 option 표로 이동한다.

## Scenario 3: 흐름 page
Steps:
1. `/develop-with-llm-guide/flows/release-repo-ops/` 와 `/develop-with-llm-guide/flows/autonomous-goal/` 를 연다
Expected Result: issue-triage·issue-intake 단계에 Claude Code 전용 표시가 없고, Codex Tab 은 Codex 에서 직접 쓰는 예시다.
