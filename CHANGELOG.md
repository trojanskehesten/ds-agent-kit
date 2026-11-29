# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.8.1] - 2026-11-29

### Changed
- Added **False-Negative & Domain-Invariant Red-Teaming** to `.agent/plugins/ds-agents/agents/ds-critic.md` so `ds-critic` proactively checks cross-table/physical invariants (e.g., mutually exclusive events in the same window, timezone/DST boundaries), decomposes anomalies into distinct root-cause mechanisms, and logs key negative checks.

## [1.8.0] - 2026-11-29

### Added
- **Antigravity Subagents Plugin (`.agent/plugins/ds-agents/`)** with `plugin.json` and 5 specialized subagents (100% backward-compatible with `.agent/` and `install.ps1`):
  - `ds-critic` *(read-only)* — independent analytical and statistical audit of notebooks and conclusions.
  - `code-reviewer` *(read-only)* — senior engineering code review for Python, notebooks, and general codebases.
  - `data-recon` *(read-only)* — isolated data reconnaissance ("graphify for data") producing a compact Data Passport.
  - `report-synthesizer` *(write)* — runs `notebook-report-synthesis` in an isolated context to compile multi-notebook reports.
  - `test-writer` *(write)* — writes and executes unit, mock, and data-contract tests (plus minimal CI workflows when requested).
- **Join Validation & Data Attrition Funnel** guardrails in `.agent/skills/data-exploration-analysis/references/data-query-guide.md` (`pd.merge(..., validate=...)`, before/after join row counts, and explicit `rows_before -> rows_after` summaries).

### Fixed
- Resolved execution-order conflict across `Interview`, `Task`, and `Data source` sections in the Starter CRIT Prompt templates in `docs/crit-prompting-en.md` and `docs/crit-prompting-ru.md`.
- Fixed dark-mode readability of the collapsible `show_ai_summary` HTML helper in `.agent/skills/data-exploration-analysis/references/data-visualization-guide.md` using theme-adaptive colors.
- Aligned `graphify` file-count threshold wording between `.agent/rules/graphify-trigger.md` and `docs/crit-prompting-en.md` / `docs/crit-prompting-ru.md`.
- Clarified Windows/PowerShell exception in `.agent/rules/rtk-token-hygiene.md` (wrap supported CLI binaries, not PowerShell cmdlets or object pipelines).

### Changed
- Added optional, portable subagent delegation hooks (`data-recon` in Step 1; `ds-critic`, `code-reviewer`, and `report-synthesizer` in Step 6) to `.agent/skills/data-exploration-analysis/SKILL.md`.
- Updated `README.md` with the `.agent/plugins/ds-agents/` directory layout, Subagents table, and global PowerShell plugin symlink instructions.

## [1.7.0] - 2026-11-27

### Added
- **Cell Granularity & Notebook Top-Level Structure** rules in `.agent/rules/ds-standards.md`: one cell = one logical step (~10–25 lines, even in single-file notebooks), all `import`s (plus `%autoreload 2` for local modules) in Cell 1, centralized `UPPER_SNAKE_CASE` config/constants in Cell 2, and linear top-to-bottom state hygiene.
- **Strict Chapter / Step Approval Gate** in `.agent/skills/data-exploration-analysis/SKILL.md`: stopping after completing or revising a chapter and requiring explicit user confirmation before advancing (revisions to the current chapter do not count as approval to start the next one).
- Collapsible **dual-MIME `show_ai_summary` helper** pattern (`text/html` `<details>` + `text/plain`) in `.agent/skills/data-exploration-analysis/references/data-visualization-guide.md` so notebooks remain visually clean for humans while preserving plain-text `[AI_SUMMARY]` blocks for agents and offline extractors.

### Changed
- Updated `.agent/skills/data-exploration-analysis/SKILL.md`, `.agent/skills/notebook-report-synthesis/SKILL.md`, and `README.md` to reflect dual-MIME `[AI_SUMMARY]` outputs and the new notebook structure standards.

## [1.6.0] - 2026-11-27

### Added
- Optional chat/prompting skill `extras/skills/crit-prompt-refiner/SKILL.md` (translated to English and kept outside `.agent/` so `install.ps1` does not copy it into target projects), with explicit dialogue-language confirmation before finalizing refined CRIT prompts.
- Documented `extras/skills/` and optional global symlink instructions in `README.md`.

## [1.5.0] - 2026-11-26

### Added
- `Jupyter Notebook Tooling & Hygiene` section in `.agent/rules/ds-standards.md` defining a portable tool priority (native IDE notebook tools / Jupyter MCP over raw `.ipynb` JSON), read-only discipline for cell-less `execute_code`, token-safe offline `.ipynb` inspection, and `.gitignore` hygiene for `jupyter-collaboration` artifacts.
- Standalone `Live Notebook Execution` reminder in `.agent/skills/data-exploration-analysis/SKILL.md` and `Token-Safe .ipynb Reading` guidance in `.agent/skills/notebook-report-synthesis/SKILL.md` to prevent dumping `base64`/Plotly JSON blobs into context when reading notebooks offline.

### Changed
- Added `.jupyter/` and `.jupyter_ystore.db*` to `.gitignore` and updated `README.md` to reflect the new `ds-standards.md` notebook tooling rules.

## [1.4.4] - 2026-11-26

### Added
- Human-facing Jupyter MCP setup guides in `docs/jupyter-mcp-setup-en.md` and `docs/jupyter-mcp-setup-ru.md` covering live kernel integration for JupyterLab and VS Code via `jupyter-mcp-server` and `jupyter-collaboration` (plus `jupytext` trade-offs), linked from `README.md`.

## [1.4.3] - 2026-11-25

### Changed
- Replaced `docs/crit-prompting-en.md` and `docs/crit-prompting-ru.md` with the complete CRIT prompting & agentic Data Science reference guides.

## [1.4.2] - 2026-11-25

### Fixed
- Replaced hardcoded `.agent/skills/graphify/SKILL.md` path in `.agent/rules/graphify-trigger.md` with skill-name reference for global/multi-client portability.
- Instructed the `graphify` skill to add `graphify-out/` to the target repository's `.gitignore` if missing.
- Made the PowerShell global symlink snippet in `README.md` idempotent (`-Force`) and clarified that `rtk init -g` hooks are optional alongside `rtk-token-hygiene.md`.
- Prevented `install.ps1` from hanging on `Read-Host` in non-interactive sessions by failing cleanly with an instruction to pass `-Force`.

## [1.4.1] - 2026-11-25

### Changed
- Specified `pltstat >= 0.11` as the minimum version for Plotly backend support in `.agent/skills/data-exploration-analysis/SKILL.md` and `references/data-visualization-guide.md`, with fallback to plain Plotly (or matplotlib/seaborn) when an older version is installed.

## [1.4.0] - 2026-11-24

### Added
- Language-agnostic global rule `.agent/rules/general-standards.md` covering English artifacts, modular engineering habits, and compact diagnostic output across all project types.

### Changed
- Scoped `.agent/rules/ds-standards.md` strictly to Data Science, ML, Jupyter notebooks, and Python codebases/scripts so it does not interfere with non-Python/non-DS projects (e.g., Android).
- Updated `README.md` to reflect the split rules and clarify that this is an opinionated personal kit.

## [1.3.1] - 2026-11-24

### Fixed
- Corrected multiple-testing guidance in `.agent/skills/data-exploration-analysis/references/data-analysis-techniques.md`: reserve Bonferroni for cases where $m$ is fixed in advance and adjusted p-values are needed before remaining p-values are computed; use Holm (FWER) or Benjamini-Hochberg (FDR) once all p-values are available.
- Fixed `[AI_SUMMARY]` example in `.agent/skills/data-exploration-analysis/references/data-visualization-guide.md` to separate descriptive median difference from Mann-Whitney U (stochastic dominance + rank-biserial `r`).
- Clarified client-specific rule/skill paths and `.agent/` native compatibility in `README.md` (removed overstated "agent-agnostic" framing and noted macOS/Linux `cp -r` fallback alongside `install.ps1`).

## [1.3.0] - 2026-11-24

### Added
- Human-facing CRIT prompting cheat sheets in `docs/crit-prompting-en.md` and `docs/crit-prompting-ru.md` (kept outside `.agent/` and excluded from `install.ps1`), including source references.
- Multi-client global configuration path table and `Credits & References` section in `README.md`.

### Changed
- Made `README.md` agent-agnostic rather than tied to a single AI coding client.

## [1.2.1] - 2026-11-24

### Changed
- Refined `Graceful Fallback` in `.agent/rules/rtk-token-hygiene.md` so the agent explicitly notifies the user in chat when `rtk` is missing and asks once per session whether to install it.

## [1.2.0] - 2026-11-24

### Added
- Lightweight global trigger rule (`.agent/rules/graphify-trigger.md`) instructing the agent to activate the `graphify` skill when `graphify-out/` exists or when exploring larger repositories (>30 files or 3+ modules), and to verify graph artifacts before acting.

## [1.1.0] - 2026-11-24

### Added
- Global terminal token-hygiene rule (`.agent/rules/rtk-token-hygiene.md`) mandating `rtk` (Rust Token Killer) as a CLI proxy for supported commands with graceful fallback.
- Installation and verification instructions for `rtk` on Windows in `README.md`.
- MIT `LICENSE`.

### Changed
- Updated PowerShell global symlink instructions in `README.md` to link all `.agent/rules/*.md` files automatically.

## [1.0.0] - 2026-11-24

### Added
- Global Data Science and Python standards rule (`.agent/rules/ds-standards.md`).
- `data-exploration-analysis` skill with progressive reference guides (`data-query-guide.md`, `data-analysis-techniques.md`, `data-visualization-guide.md`).
- `notebook-report-synthesis` skill with a structured report template (`report-template.md`).
- Standalone `graphify` skill (`.agent/skills/graphify/SKILL.md`) with an example MCP server configuration (`mcp_config.example.json`).
- PowerShell installer (`install.ps1`) for copying `.agent/` into target projects with overwrite protection and version reporting.
- Repository documentation (`README.md`), semantic version file (`VERSION`), and `.gitignore`.
