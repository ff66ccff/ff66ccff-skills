# Changelog

All notable changes to `ff66ccff-skills` are documented in this file. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [4.1.0] - 2026-11-30

### Changed
- Relicensed original repository content to [CC BY-NC 4.0](LICENSE) starting from this release (prior releases and upstream third-party notices remain under their original MIT terms) and aligned README and Claude Code plugin metadata.
- Replaced full-file HTML template editing in `ff-visualize` with cross-platform scripted JSON injection (using a system temp directory and `python`/`python3`/`py -3`/Node) and aligned `references/schema.md` with `map-template.html`'s strict allowlist, `meta.lang` default/enum, and `id` regex.
- Tightened skill `description` frontmatters with concise Chinese trigger cues and negative routing boundaries on overlapping skills without repeating internal steps.
- Added S/M/L task-sizing paths (with automatic escalation for high-risk changes) in `ff-develop` (referenced from `ff66ccff`), scoped the `Status: approved` gate to matching `spec.md` files, and refined worktree doc sync to distinguish untracked vs tracked modifications.
- Upgraded `ff-review/references/checklist.md` (7 sections across 2 perspectives, synced with `docs/install-guide.md` and `README.md`) to stack-aware activation with a Backend/CLI/Systems reliability section, updated `ff-update` to prefer local secret scanners with mandatory secret redaction and silent fallback matching, and added the `git bisect run` exit-code contract and `git stash pop` reminder to `ff-debug`.
- Hardened the changeset contract in `ff-review` and `ff-develop`: reviews and acceptance now include untracked files, and simplification-only reviews may use a user-specified file, function, or directory scope.
- Passed the four coding rules (or the `AGENTS.md` path) to implementation subagents; subagents are explicitly told not to commit or push.
- Made session-compaction guidance host-agnostic and replaced the fixed 150k-token trigger with a relative context-window threshold.
- Added a last-updated date and a "check current host documentation" requirement to the cross-harness skill-directory tables.
- Clarified the `ff-debug` bisect prerequisite and cleanup wording, added `--no-verify` / staged-diff / unchecked-task gates to `ff-update`, and fixed the `ff-visualize` template-replacement wording and template comment ambiguity.
- Corrected the 4.0.0 notes to match the actual 10-skill layout: 54–72 lines per skill, 5 on-demand references, and the self-contained `ff-visualize` template.

## [4.0.0] - 2026-11-29

### Changed (Lightweight Redesign)
- **Concise, readable skills (`skills/*`, 54–72 lines each)**: Rewrote all 10 skills (`ff66ccff`, `ff-initial`, `ff-design`, `ff-specwrite`, `ff-develop`, `ff-debug`, `ff-review`, `ff-update`, `ff-perf`, `ff-visualize`) into a "top-level overview + step checklist + clear red lines" structure, trusting model reasoning over bureaucratic boilerplate.
- **On-demand references**: Kept long templates, checklists, and tool tables in 5 `references/*.md` files (`agents-template.md`, `decoupling-guide.md`, `checklist.md`, `tools.md`, `schema.md`) loaded only when needed; `ff-visualize` also ships the self-contained `assets/map-template.html`.
- **DeepSeek Harness (`dsh`) first-class optimization & cross-harness portability**: Standardized pure `name` + `description` frontmatter (`^[a-z0-9]+(?:-[a-z0-9]+)*$`), separated stage-gated vs autonomously-invoked triggers via precondition phrasing (allowing `ff-perf` → `ff-specwrite` → `ff-develop` chaining without premature spec generation), kept user questions strictly in the root session, and adopted sparse context pointers for subagents.
- **Lightweight human-readable document gates**: Replaced 8-field YAML frontmatter state machines and SHA-256 `scope_hash` computation with a single top-line `Status: draft|approved (YYYY-MM-DD)` convention and `git diff docs/`.
- **Inline micro-contracts**: Achieved 100% self-containment by brevity—inlining Karpathy's 4 coding rules, `.worktrees/<feature>`, `FR × DP` lower-triangular decoupling table + 4 decoupling moves, Frontier question rounds, two-axis parallel review + behavior-preserving simplification, and untrusted external data boundaries directly where needed.

### Removed
- Removed `shared/` (7 files), `scripts/sync-skills.py`, `docs/skill-authoring-guide.md`, the legacy `skills/*/references/` layout (consolidated into 5 on-demand references), all `validate_ad_matrix.py` / `validate_map.py` scripts, and `map.schema.json`.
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
