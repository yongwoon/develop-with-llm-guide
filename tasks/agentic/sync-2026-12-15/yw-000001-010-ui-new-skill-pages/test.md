# yw-000001-010-ui-new-skill-pages — Manual Test

## Scenario 1: 새 page 표시와 option 표 (AC2, AC9)
Steps:
1. `pnpm build && pnpm preview` 후 `/develop-with-llm-guide/skills/ywc-release-fuzz/`, `/ywc-issue-intake/`, `/ywc-pr-review-post/` 를 연다
2. 각 page 의 SkillCard 도구 표시와 Options 표를 본다
Expected Result: 세 page 가 열리고, 도구 표시가 FR-2 표와 같으며, Options 표가 있다. 본문에 단계 절차·판정 규칙·subagent 서술이 없다.

## Scenario 2: 검색 (AC10)
Steps:
1. preview 사이트의 검색창에 `ywc-release-fuzz`, `ywc-issue-intake`, `ywc-pr-review-post` 를 차례로 입력한다
Expected Result: 각 skill page 가 결과 상위 5개 안에 나온다.

## Scenario 3: 흐름에서 1 클릭 도달 (SC003, SC005)
Steps:
1. `flows/release-repo-ops/`, `flows/pr-review-merge/`, `flows/testing-verification/`, `flows/autonomous-goal/` 에서 새 skill 단계를 클릭한다
Expected Result: 해당 skill page 의 `#options` 로 이동한다.
