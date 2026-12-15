# yw-000001-050-ui-baseline-versions-counts — Implementation Checklist

## Prerequisites
- [ ] `yw-000001-040-ui-agent-roster-sync` 가 `content/sync-2026-12-15` 에 merge 되어 있다
- [ ] 저장소 밖 snapshot 이 있다 (없으면 010 의 FR-1 절차로 다시 만든다)

## Allowed Edit Scope
- [ ] `README.md` Ownership 안에서만 수정한다. 본문 내용은 바꾸지 않는다

## Stop Conditions
- [ ] 갱신 후 `fresh-check` 에 option·agent·page 차이가 남아 있으면(앞 task 누락) 멈추고 보고한다. 이 task 에서 option 을 고치지 않는다
- [ ] 사실 메모 확인에서 내용 차이가 발견된 page 가 있으면 그 page 의 `verifiedAt` 은 갱신하지 않고 보고한다

## Implementation Steps
- [ ] FR-7 version
  - `grep -rln '0.16.164-candidate.23' src/content/docs` 의 page 에서 `sourceVersion` 의 codex 값만 `0.16.217-candidate.217` 로 바꾼다 (codex key 가 없는 page 에 추가하지 않는다)
  - 남은 다른 옛 codex 값이 있으면 같은 방법으로 바꾼다
- [ ] FR-7 확인일
  - 각 page 를 사실 메모·`fresh-check` 결과와 대조해 차이 없음을 확인한 뒤 `verifiedAt: "2026-12-15"` 로 바꾼다 (따옴표 유지)
- [ ] FR-8 개수 표기
  - `README.md:10` 63개 → 66개, `AGENTS.md:11` "63 vs 49" → "66 vs 49", `docs/tech-stack.md:91,94` 63개 → 66개
  - `docs/specification/01-overview.md:16-18,28,30`, `02-features.md:12,30,75,87,111,128`, `03-data.md:11,157,173`, `06-requirements.md:163,165,166,168`, `07-glossary.md:7-8,16` 를 Claude Code 65 / Codex 62 / 합집합 66, agent 13 / 12 / 15 로
  - `docs/specification/README.md` 이력 표에 이번 갱신 행을 추가하고 `:2` 의 `Last updated` 를 2026-12-15 로
  - 과거 서술(README 이력 옛 행, `03-data.md:102`, `01-overview.md:61`, `06-requirements.md:29,205` 등)은 그대로 둔다
- [ ] 최종 gate 실행과 결과 기록 (Implementation Notes 에 출력 요약)

## Acceptance Coverage
Covers: AC1, AC2, AC3, AC6, AC11

## Task Verify
- [ ] `FRESH_CHECK_SOURCE=<snapshot src> pnpm fresh-check` → exit 0
- [ ] `pnpm build` → exit 0, `98 page(s) built`
- [ ] `pnpm guard` → exit 0, `guard: passed`
- [ ] `grep -rln '0.16.164-candidate.23' src/content/docs | wc -l` → `0`
- [ ] `grep -rlE 'verifiedAt: "2026-(10|11)-' src/content/docs | wc -l` → `0`
- [ ] `grep -rl 'codex: 0.16.217-candidate.217' src/content/docs | wc -l` → `92`
- [ ] `grep -rl 'verifiedAt: "2026-12-' src/content/docs | wc -l` → `96`
- [ ] `grep -nE '63개|skill 63|합집합 63|총 63|합계 63|\| 63 \||63 vs|16개 agent|합집합 16|agent 17|Codex 11개|62개 \| 59개|13개 \| 11개|\| 63 \(SC001\)|63 page|63행|합계 17행' README.md AGENTS.md docs/tech-stack.md docs/specification/01-overview.md docs/specification/02-features.md docs/specification/03-data.md docs/specification/06-requirements.md docs/specification/07-glossary.md | grep -v 'OQ-01' | grep -vE '06-requirements.md:(29|205):' | wc -l` → `0`

## Verification
- [ ] app builds without error (`pnpm build`)
- [ ] public guard passes (`pnpm guard`)

## Implementation Notes (optional)
