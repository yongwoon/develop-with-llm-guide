# yw-000002-010-ui-release-fuzz-page — Manual Test

## Scenario 1: 새 page 표시와 option 표 (AC2, AC9)
Steps:
1. `pnpm build && pnpm preview` 후 `/develop-with-llm-guide/skills/ywc-release-fuzz/` 를 연다
2. SkillCard 의 도구 표시, Options 표, Codex 대체 안내를 본다
Expected Result: page 가 열리고 도구 표시는 Claude Code 하나이며 Options 표가 있다. 본문에 단계 절차·판정 규칙·subagent 서술이 없고, Codex 에서의 대체 방법이 있다.

## Scenario 2: 검색 (AC10)
Steps:
1. preview 사이트의 검색창에 `ywc-release-fuzz` 를 입력한다
Expected Result: `ywc-release-fuzz` skill page 가 결과 상위 5개 안에 나온다.

## Scenario 3: 흐름에서 1 클릭 도달 (SC003, SC005)
Steps:
1. `/develop-with-llm-guide/flows/testing-verification/`, `/flows/release-repo-ops/` 에서 `ywc-release-fuzz` 단계를 클릭한다
Expected Result: `ywc-release-fuzz` page 의 `#options` 로 이동한다. 단계에 Claude Code 전용 표시와 Codex 대체 방법이 있다.
