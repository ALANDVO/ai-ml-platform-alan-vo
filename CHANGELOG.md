# Changelog

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.1 — work-in-progress checkpoint

- Improved `_percentile()` in `backend/app/inference/benchmarks.py` with input validation
  - Clamps `p` parameter to [0, 100] range for robustness
  - Updated docstring to document the clamping behavior
- All 26 existing tests pass without modification

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

## 1.11.1 — work-in-progress checkpoint

- Fixed import path in `backend/app/inference/serving.py` to resolve package-relative import issues, enabling full test suite execution.

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.1 — work-in-progress checkpoint

- Added test coverage for `_percentile` function with single-element list edge case:
  - `_percentile([7], 50) == 7`: verifies single-element list at 50th percentile
  - `_percentile([42], 99) == 42`: verifies single-element list at 99th percentile
- All 11 existing benchmark tests continue to pass

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

## [1.0.0] - 2026-10-12

### Added
- Complete AI/ML training platform with modular FastAPI backend and React frontend.
- Experiment tracking, trial metrics history, and lineage tracking.
- Model registry with versioning, artifact staging, and rollback support.
- Bayesian hyperparameter optimization and search spaces.
- Real-time training loop monitoring and simulated trainer execution.
- LLM-assisted architecture recommendations and experiment analysis with provider adapters.
- Comprehensive unit and integration test suites for both backend and frontend.

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
