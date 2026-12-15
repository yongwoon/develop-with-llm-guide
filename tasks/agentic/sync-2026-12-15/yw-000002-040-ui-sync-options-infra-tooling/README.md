# yw-000002-040-ui-sync-options-infra-tooling

## Purpose
infra·tooling 계열 skill page 의 option 표와 명령 예시·도구 한정 서술을 12/15 시점 `SKILL.md` Arguments 와 일치시키고, 030 과 합쳐 AC12·AC17 전체를 닫는다 (SC002, SC005).

## Scope
- FR-3 (infra·tooling 계열, skill page 14개): `ywc-agent-legibility-audit`, `ywc-architecture-invariants`, `ywc-auth-implement`, `ywc-docker-compose`, `ywc-docker-isolate`, `ywc-handoff`, `ywc-iac-author`, `ywc-infra-design`, `ywc-infra-optimize`, `ywc-infra-review`, `ywc-retro`, `ywc-skill-author`, `ywc-tdd-ritual`, `ywc-team-assemble`
- 같은 option 을 쓰는 흐름 page: `flows/onboarding-existing-repo.mdx:85`, `flows/code-structure.mdx:96`, `flows/infra-cloud.mdx:81,96`
- AC20 점검 표 중 위 14개 page 의 행

## Spec Reference

### Primary Sources
- `docs/ywc-plans/20261215-sync-2026-12-15.md#fr-3-기존-skill-page-의-option-동기화-ac1` — option 표, 없어진 위치 인자 예시 판정, "option 이 없다"·도구 한정 서술 위치, OQ-A, 별칭 합치기 규칙
- `docs/ywc-plans/20261215-sync-2026-12-15.md#acceptance-criteria` — AC12, AC17, AC20
- `docs/specification/03-data.md:80-104` — OQ-10, `excludedOptions`

### Summary
option 차이를 page 별로 고치고 형식·기본값·필수 여부는 사실 메모로 확인한다. Codex `ywc-architecture-invariants` 의 `--root`·`--changed-path` 를 `--scope`·`--git-range` 등으로, Codex `ywc-infra-review` 의 자유 문장 예시를 `--plan-file`·`--scope` 로, Codex `ywc-infra-optimize` 흐름 예시를 `--plan-file`·`--usage-data` 로 바꾼다. `ywc-docker-isolate` 의 `--expect` 는 `--expect-keys` 로 이름이 바뀐 것으로 다룬다. Codex 에 option 이 생긴 page 의 "option 이 없다" 서술(AC17)과, 두 도구의 Arguments 가 같아진 page 의 도구 대비 문장을 고친다.

### Out of Scope (from spec)
- workflow·실행기 계열 page, guide 문장 — `yw-000002-030`
- `sourceVersion`·`verifiedAt` 갱신 — `yw-000002-060`
- `ywc-confidence-gate`·`ywc-impl-review` 의 "option 이 없다" 문장 (option 이 그대로라 AC17 대상 아님)

## Criticality
`normal` — 정적 문서 content.

## Dependencies

### Depends On
- `yw-000002-030-ui-sync-options-workflow` — AC12·AC17 전체 판정에 030 의 수정이 필요하다. 사실 메모·`pr-notes.md` 를 이어 쓴다

### Depended By
- `yw-000002-060-ui-versions-counts-final-gate`

## Key Files
- `src/content/docs/skills/ywc-{agent-legibility-audit,architecture-invariants,auth-implement,docker-compose,docker-isolate,handoff,iac-author,infra-design,infra-optimize,infra-review,retro,skill-author,tdd-ritual,team-assemble}.mdx`
- `src/content/docs/flows/{onboarding-existing-repo,code-structure,infra-cloud}.mdx`

## Notes
- OQ-A (owner 결정 2026-12-15): Claude Code `ywc-docker-isolate` 의 `--expect-keys` 는 사실 메모에서 사용자가 직접 입력하는 option 이면 `options` 에 싣고, 위임 전용이면 `claude-code` key 의 `excludedOptions` 에만 넣는다. 어느 쪽이든 Claude Code 의 옛 `--expect` 행은 지운다. 판정과 근거를 Implementation Notes 와 `pr-notes.md` 에 적고 owner 가 PR 리뷰에서 확인한다.
- `ywc-docker-isolate.mdx:70` 의 `--expect-keys / --expect` 는 `--expect` 를 빼는 이름 변경이다. `--isolation-key / --task-name` 같은 별칭 항목을 OQ-10 으로 합칠 때는 두 도구가 별칭까지 같이 받는지 메모로 확인하고, 다르면 나눈 채로 둔다 (`fresh-check` 는 ` / ` 로 나눈 각 이름을 key 로 센다). 이름이 바뀌면 `guides/common-options.mdx` 의 `OptionUsers` 도 고쳐야 하므로, 그 경우 030 의 Ownership 이므로 멈추고 보고한다.
- `ywc-tdd-ritual`: Codex `<behavior>` 행이 없어지므로 `argsNote` 를 "두 도구 모두 option 이 없다" 로. 예시의 문장은 요청 문장으로 둔다.
- `ywc-retro`: `<session artifact>` → `<session>` 이름 변경. 두 도구의 `<session>` 을 OQ-10 으로 합칠 수 있는지 메모로 확인한다.
- `ywc-team-assemble`: 새 위치 인자 `<task>` 가 기존 자유 문장 인자이므로 `argsNote` 문장을 맞춘다 (AC17 대상 아님).
- `--root`·`--expect` 는 `ywc-worktrees` 에서 유효하므로 그 page 는 건드리지 않는다.
- 범위 밖 (owner 결정): 12/15 기준 merge 뒤의 Codex 218 등 이후 변경은 반영하지 않는다.

## Parallel Execution Metadata

- Model Hint: sonnet — M3 default

### Ownership
- Key Files 의 skill page 14개 전체(frontmatter·본문)
- `flows/onboarding-existing-repo.mdx`, `flows/code-structure.mdx`, `flows/infra-cloud.mdx` — 해당 명령 예시 줄만

### Owned Interface
- 각 skill page 의 `options[].name` 문자열

### Shared Surfaces
- Content collection schema (`src/content.config.ts`) — read only
- `pr-notes.md`, 사실 메모 (저장소 밖) — 030 에 이어 쓴다

### Conflicts With
- `yw-000002-060-ui-versions-counts-final-gate` — 같은 page 의 frontmatter

### Parallelizable After
- `yw-000002-030-ui-sync-options-workflow` merged

### Task Verify
- `pnpm build` (exit 0, `98 page(s) built`), `pnpm guard` (exit 0)
- AC12 전체 → `0`, AC17 전체 → `0` (task.md 참조)

## Out of Scope
- schema·component·script 변경
- option 설명 문장의 재작성
- skill 내부 동작 서술 (CN004)
