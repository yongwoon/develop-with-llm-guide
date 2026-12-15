# yw-000002-060-ui-versions-counts-final-gate

## Purpose
`sourceVersion` 이 있는 모든 page 의 codex 값과 `verifiedAt` 을 12/15 확인 결과로 갱신하고, 저장소 문서의 skill·agent 개수 표기를 66 / 15 로 맞춘 뒤, 전체 gate(AC1–AC20)를 한 번에 통과시키고 PR 설명 초안(AC20 점검 표, OQ-A 판정, owner 리뷰 checklist)을 완성한다.

## Scope
- FR-7: `sourceVersion` 이 있는 95개 page 의 codex 값 `0.16.164-candidate.90` → `0.16.217-candidate.217`, 95 + 새 page 1개의 `verifiedAt` 을 실제 확인일로
- FR-8: `README.md:10`, `AGENTS.md:11`, `docs/tech-stack.md:91,94`, `docs/specification/` 의 기준값, `docs/specification/README.md` 이력 행·`:2` Last updated
- 최종 gate: AC1(fresh-check exit 0), AC2, AC3, AC6, AC11 과 AC4·AC5·AC7·AC8·AC12–AC19 회귀 확인, AC20 점검 표 행 수 확인, AC10 검색 확인
- 공개 저장소 위생: 이번 run 에서 commit 될 `docs/ywc-plans/`·`tasks/agentic/sync-2026-12-15/` 에 local 절대 경로·private 저장소 commit hash 가 없는지 확인 (Edge Cases, guard 범위 밖)

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-7-확인일version-갱신-ac6`
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-8-개수-표기-ac11` — 갱신 위치 목록과 그대로 둘 과거 서술 목록
- `docs/ywc-plans/20261215-sync-2026-12-15.md#acceptance-criteria` — AC1–AC20 의 명령과 기대값
- `docs/ywc-plans/20261215-sync-2026-12-15.md#failure-modes`
- `docs/measurements/first-release.md` — gate 기록 선례

### Summary
codex `sourceVersion` 을 `sourceVersion` 줄에서만 바꾸고, codex key 가 없는 Claude Code 전용 page(`ywc-adr`, `ywc-manual-wizard`, `ywc-resolve-conflict`, `ywc-release-fuzz`)에는 추가하지 않는다. `verifiedAt` 은 내용 변경이 없는 page 도 사실 메모·`fresh-check` 로 차이 없음을 확인한 뒤에만 갱신한다. 개수 표기는 FR-8 목록이 기준이며 AC11 은 옛 값 잔존의 회귀 검사다. 앞 task 들이 남긴 `pr-notes.md` 를 PR 설명 초안으로 정리한다.

### Out of Scope (from spec)
- `docs/mission.md` SC001 의 "63개" (OQ-B, owner 가 `ywc-mission` 으로)
- `guides/case-this-site.mdx:102` 의 "63개" (과거 서술)
- 과거 서술·결정 기록: `03-data.md:102`, `docs/design/drafts/index.html`, `docs/specification/README.md:18` 이력 행과 이력 행의 옛 version, `01-overview.md:61` OQ-01, `06-requirements.md:29,205`

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000002-040-ui-sync-options-infra-tooling` — option 동기화가 끝나야 AC1·AC6 을 판정할 수 있다
- `yw-000002-050-ui-agent-roster-sync` — agent 차이가 끝나야 AC1 을 판정할 수 있다

### Depended By
- (None — final task)

## Key Files
- `src/content/docs/**/*.mdx` — frontmatter `sourceVersion`·`verifiedAt` (95 + 새 page 1)
- `README.md`, `AGENTS.md`, `docs/tech-stack.md`
- `docs/specification/{README,01-overview,02-features,03-data,06-requirements,07-glossary}.md`

## Notes
- `AGENTS.md` 는 agent 지시 file(instruction file)이다. `:11` 의 "63 vs 49" → "66 vs 49" (49 는 LP 쪽 값이라 그대로). PR 설명에 instruction file 변경으로 명시한다.
- 새 기준값: Claude Code 65 / Codex 62 / 합집합 66, agent Claude Code 13 / Codex 12 / 합집합 15.
- PR 설명 초안(`${TMPDIR:-/tmp}/dwl-guide-sync-20261215/pr-notes.md`)에 들어가야 할 것: AC20 점검 표, OQ-A 남은 두 option(`--expect-keys`, `--evidence-not-applicable`)의 판정과 근거, owner 리뷰 checklist(`common-options.mdx:24,36-38,48,75,112,143,144`, `configuration.mdx:38`, format·default 잔여 위험, 새 page 의 CN001·CN004 확인), spec-ready 의 남은 Suggestion 기록, 범위 밖 기록(12/15 기준 merge 뒤의 Codex 218 등 이후 변경은 다음 sync 로), OQ-B(mission 63개)·OQ-D(pr-review-post 흐름 예외) 유지.
- 초안은 공개 PR 에 들어가므로 local 경로, private 저장소 commit hash, 내부 file 이름, `SKILL.md` 원문을 넣지 않는다.

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default

### Ownership
- `src/content/docs/**/*.mdx` frontmatter 의 `sourceVersion.codex`, `verifiedAt` 만
- `README.md:10`, `AGENTS.md:11`, `docs/tech-stack.md:91,94`
- `docs/specification/` 의 FR-8 목록 위치, `docs/specification/README.md` 이력 표·`:2`

### Owned Interface
- (None)

### Shared Surfaces
- 모든 content page frontmatter — 앞 task 들이 수정한 page 포함
- `docs/specification/02-features.md`, `01-overview.md`

### Conflicts With
- `yw-000002-010` ~ `yw-000002-050` 전체 (frontmatter·spec 문서 공유) — 마지막에 단독 실행

### Parallelizable After
- `yw-000002-040-ui-sync-options-infra-tooling`, `yw-000002-050-ui-agent-roster-sync` merged

### Task Verify
- `FRESH_CHECK_SOURCE="${TMPDIR:-/tmp}/dwl-guide-sync-20261215/src" pnpm fresh-check` (exit 0, `fresh-check: 차이 없음`)
- `pnpm build` (exit 0, `98 page(s) built`), `pnpm guard` (exit 0, `guard: passed`)
- AC4–AC19 grep 전체 (task.md 참조)

## Out of Scope
- schema·script 변경, mission 문서 수정
- 본문 content 수정 (gate 실패가 앞 task 의 누락이면 멈추고 보고)
