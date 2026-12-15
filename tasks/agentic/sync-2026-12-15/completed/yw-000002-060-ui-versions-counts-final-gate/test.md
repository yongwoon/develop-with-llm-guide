# yw-000002-060-ui-versions-counts-final-gate — Manual Test

## Scenario 1: 검색 (AC10)
Steps:
1. `pnpm build && pnpm preview` 후 preview 사이트의 검색창에 `ywc-release-fuzz` 를 입력한다
Expected Result: `ywc-release-fuzz` skill page 가 결과 상위 5개 안에 나온다 (crosslink 가 있는 다른 page 가 위에 올 수 있다).

## Scenario 2: 확인일·version 표시 (AC6)
Steps:
1. `/develop-with-llm-guide/skills/ywc-agentic/`, `/develop-with-llm-guide/skills/ywc-issue-triage/`, `/develop-with-llm-guide/skills/ywc-release-fuzz/` 의 page 하단 VerifiedStamp 를 본다
Expected Result: 앞의 두 page 는 Claude Code `1.0.1` 과 Codex `0.16.217-candidate.217`, `ywc-release-fuzz` 는 Claude Code `1.0.1` 만 표시하고, 확인일은 2026-12-1x 이다.

## Scenario 3: 도구 표시 최종 확인 (AC8)
Steps:
1. `/develop-with-llm-guide/skills/ywc-issue-triage/`, `/develop-with-llm-guide/skills/ywc-issue-intake/`, `/develop-with-llm-guide/getting-started/tool-differences/` 를 연다
Expected Result: 두 skill 의 SkillCard 에 도구 2개가 표시되고, tool-differences 의 Claude Code 전용 목록에 두 skill 이 없다.
