# yw-000001-050-ui-baseline-versions-counts

## Purpose
모든 page 의 `sourceVersion`(codex)과 `verifiedAt` 을 2026-12-15 확인 결과로 갱신하고, 저장소 문서의 skill·agent 개수 표기를 66 / 15 로 맞춘 뒤, 전체 최종 gate(AC1–AC3, AC6, AC11)를 통과시킨다.

## Scope
- FR-7: `sourceVersion` 이 있는 page 의 codex 값 → `0.16.217-candidate.217`, `verifiedAt` → 실제 확인일
- FR-8: `README.md:10`, `AGENTS.md:11`, `docs/tech-stack.md:91,94`, `docs/specification/` 의 기준값과 `README.md` 이력 행
- 최종 gate: `FRESH_CHECK_SOURCE=<snapshot src> pnpm fresh-check` exit 0

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-7-확인일version-갱신-ac6`
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-8-개수-표기-ac11` — 갱신 위치 목록과 그대로 둘 과거 서술 목록
- `docs/measurements/first-release.md` — gate 기록 선례

### Summary
codex `sourceVersion` 을 일괄 갱신하되 codex key 가 없는 Claude Code 전용 page(`ywc-adr`, `ywc-manual-wizard`, `ywc-resolve-conflict`, `ywc-release-fuzz`)에는 추가하지 않는다. `verifiedAt` 은 사실 메모로 차이 없음을 확인한 page 만 갱신한다. 개수 표기는 FR-8 목록대로 바꾸고, 과거 서술·결정 기록·이력 행의 옛 값은 그대로 둔다.

### Out of Scope (from spec)
- `docs/specification/README.md` 이력 행의 옛 version 값, `03-data.md:102`, `docs/design/drafts/index.html`, `01-overview.md:61`, `06-requirements.md:29,205`, `guides/case-this-site.mdx:102`
- `docs/mission.md` SC001 의 "63개" — spec 범위 밖 (owner 판단)

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000001-040-ui-agent-roster-sync` — 모든 content 수정이 끝나야 최종 gate 를 판정할 수 있다

### Depended By
- (None — final task)

## Key Files
- `src/content/docs/**/*.mdx` — `sourceVersion`·`verifiedAt` (93 + 새 page 3)
- `README.md`, `AGENTS.md`, `docs/tech-stack.md`
- `docs/specification/{README,01-overview,02-features,03-data,06-requirements,07-glossary}.md`

## Notes
- `AGENTS.md` 는 agent 지시 file(instruction file)이다. 이 변경은 PR 설명과 Completion Report 에 instruction file 변경으로 명시한다.
- `AGENTS.md:11` 은 "63 vs 49" → "66 vs 49" (49 는 LP 쪽 값이라 그대로).
- 일괄 치환은 `sourceVersion` 의 codex 값 줄만 대상으로 한다. 본문의 다른 version 문자열은 건드리지 않는다.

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
- `docs/specification/02-features.md`

### Conflicts With
- `yw-000001-010` ~ `yw-000001-040` 전체 (frontmatter 공유) — 마지막에 순차 실행

### Parallelizable After
- `yw-000001-040-ui-agent-roster-sync` merged

### Task Verify
- `FRESH_CHECK_SOURCE=<snapshot src> pnpm fresh-check` (exit 0)
- `pnpm build` (exit 0, `98 page(s) built`)
- `pnpm guard` (exit 0, `guard: passed`)
- AC6 grep 4종 → `0` / `0` / `92` / `96`
- AC11 grep → `0`

## Out of Scope
- schema·script 변경, mission 문서 수정
