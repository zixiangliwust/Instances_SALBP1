# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.0] - 2027-01-01

### Added
- `Instances_Ergonomics/` — 7236 SALBP-1 instances with ergonomic risk data from Otto and Scholl (2011). The set covers 268 Scholl instances and 27 ergonomic replications each. Files use the unified tagged format and are named `P{tasks}_{cycle time}_{family}_{iteration}.txt`.

## [1.3.0] - 2026-12-28

### Added
- `Instances_Tuning_irace/` — 95 parameterized SALBP-1 instances for irace parameter tuning, covering 20/30/50/75/100 tasks, order strengths 0.2/0.5/0.8, and optional bimodal task times, chains and bottleneck tasks. `manifest_cpp.csv` records each file's generation parameters, seed, replicate and the `train` (56) / `test` (39) split.

## [1.2.1] - 2026-12-26

### Added
- Tracked `Descriptions of instance set.docx` as the source instance description and linked it from the README document index.

## [1.2.0] - 2026-12-26

### Added
- README documentation for U-shaped assembly line balancing to minimize the station number, including references [4]–[6] and the team GitHub repositories link.
- `Format_Standard/` tooling and audit artifacts for the instance-format unification:
  - `统一格式规范.md` — the agreed normalization spec (lowercased tags, `number of mated-stations` consolidation, single `<end>` terminator; precedence relations and task-time columns unchanged).
  - `normalize_instances.py` — the reusable normalizer (skips RALSP, writes to `normalized_output/`, never overwrites sources).
  - `update_project_docs.py` — bumps VERSION/CHANGELOG/README across the 12 ALBP repos.
  - `normalized_sample/` — 8 representative before/after examples for audit.

### Changed
- Reorganized the README into separate SALBP-1 and U-shaped ALBP sections and standardized citation formatting.

## [1.1.0] - 2026-10-21

### Changed
- Unified the instance file format across the entire dataset:
  - All `<tag>` header labels are now lowercased (e.g., `Precedence relations` -> `precedence relations`).
  - `number of mated-station` and `mated-station number` are consolidated to `number of mated-stations`; `number of stations` is left unchanged.
  - Every file now ends with exactly one `<end>` tag; trailing blank lines are removed while internal blank lines are preserved.
- Precedence relations (both the `i,j` and `i j 1` forms) and the task-time column layouts are intentionally left unchanged to keep downstream parsers compatible.


## [1.0.0] - 2026-10-12

### Added
- Unified project documentation: add CHANGELOG.md (this file) and a single-line VERSION, and append a documentation index to README.
