# Changelog — foremode

Dates from git history (author dates). Newest first.

## 2026-09-13
- Added: Claude API backend for `llm.py` (`--endpoint https://api.anthropic.com`, `ANTHROPIC_API_KEY`, stdlib `urllib`); tests for the branch, endpoint path handling and missing-key error.
- Added: `gauge_ref` Detection cross-check bridge to `grr-analysis-tool` (`suggest_detection`, `check` warnings, extra Sheet 5 column, `docs/detection-bridge.md`, tests).

## 2026-09-06
- Added: MIT license.

## 2026-06-22
- Changed: refactored to a data-driven engine; per-scenario scripts replaced by `foremode.py` plus `scenarios/*.yaml`.
- Added: Word/PDF export (`export.py`), ISO 14971 bridge sheet, sterile packaging scenario, optional offline LLM drafting (`llm.py`), `pyproject.toml`, docs and landing page.
- Changed: project renamed to Foremode.

## 2026-05-17
- Added: initial AIAG-VDA 2019 pFMEA generator suite with three medical-device scenarios and Excel outputs.
