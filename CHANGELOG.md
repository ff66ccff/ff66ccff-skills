# Changelog

All notable changes to `ff66ccff-skills` are documented in this file. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [4.0.0] - 2026-11-29

### Changed (Breaking — Lightweight Redesign)
- **Matt-Pocock-style lightweight skills (`skills/*`, ~28–62 lines each)**: Rewrote all 10 skills (`ff66ccff`, `ff-initial`, `ff-design`, `ff-specwrite`, `ff-develop`, `ff-debug`, `ff-review`, `ff-update`, `ff-perf`, `ff-visualize`) into concise single-file `SKILL.md` instructions (430 lines total across all 10 skills, plus on-demand `skills/ff-visualize/assets/map-template.html`), trusting model reasoning over bureaucratic boilerplate.
- **DeepSeek Harness (`dsh`) first-class optimization & cross-harness portability**: Standardized pure `name` + `description` frontmatter (`^[a-z0-9]+(?:-[a-z0-9]+)*$`), separated stage-gated vs autonomously-invoked triggers via SDO precondition phrasing (allowing `ff-perf` → `ff-specwrite` → `ff-develop` chaining without premature spec generation), kept user questions strictly in the root session, and adopted sparse context pointers for subagents.
- **Lightweight human-readable document gates**: Replaced 8-field YAML frontmatter state machines and SHA-256 `scope_hash` computation with a single top-line `Status: draft|approved (YYYY-MM-DD)` convention and `git diff docs/`.
- **Inline micro-contracts**: Achieved 100% self-containment by brevity—inlining Karpathy's 4 coding rules, `.worktrees/<feature>`, `FR × DP` lower-triangular decoupling table + 4 decoupling moves, Frontier question rounds, two-axis parallel review + behavior-preserving simplification, and untrusted external data boundaries directly where needed.
- **Single lightweight CI gate (`scripts/check-skills.py`)**: Collapsed 4 CI jobs into one ~107-line zero-dependency check verifying directory purity, YAML frontmatter, 100-line skill budget, zero `../` traversal, zero `::` pseudo-syntax, and zero absolute path leaks.

### Removed
- Removed `shared/` (7 files), `scripts/sync-skills.py`, `docs/skill-authoring-guide.md`, all 24 `skills/*/references/*.md` files, all `validate_ad_matrix.py` / `validate_map.py` scripts, and `map.schema.json`.
- Removed the four upstream reference trees (`addyosmani-agent-skills/`, `andrej-karpathy-skills/`, `mattpocock-skills/`, `superpowers/`), the local pruning archive `archive/pruned-skills/`, and the pruning-history docs `SKILL-MAP.md` / `PRUNED-MANIFEST.md`; attribution now lives only in `THIRD-PARTY-NOTICES.md` and `LICENSES/`.

## [3.0.0] - 2026-11-29

### Removed (Breaking)
- **Removed legacy CLI installer scripts (`scripts/install.py`, `scripts/install.ps1`, `scripts/install.sh`)**: Standardized installation strictly on the harness-agnostic agent self-install guide ([docs/install-guide.md](docs/install-guide.md)).

### Added
- Enhanced interactive map template (`map-template.html`) with built-in runtime validation, i18n (`en` / `zh-CN`), WCAG 2.1 AA contrast, keyboard navigation, and dense-graph label collision avoidance.

## [2.0.0] - 2026-11-29

### Added
- Dedicated router & session resilience skill (`skills/ff66ccff/`) and collision-proof `ff-*` skill namespace across 10 self-contained skills.

## [1.0.0] - 2026-11-28

### Added
- Initial distillation of 4 upstream Vibe Coding skill packs into workflow skills.
