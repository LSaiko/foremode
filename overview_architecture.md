# Architecture overview — foremode

## Purpose
Turn a YAML process description into a formatted AIAG-VDA 2019 pFMEA (7 steps, one sheet per step) so that Action Priority (AP) and summary metrics are computed from one source of truth rather than hand-entered. Output formats: Excel (default), Word, PDF; optional ISO 14971 bridge sheet. Preliminary engineering tool, not a validated system.

## Module map
| Path | Role |
|---|---|
| `foremode.py` | Engine and CLI. `get_action_priority`, `compute_metrics`, `validate_scenario`, sheet builders (`_kv_sheet`, `_table_sheet`, `build_risk_sheet`, `build_optimization_sheet`, `build_results_sheet`, `build_iso14971_sheet`), `build_workbook`, subcommands |
| `export.py` | `read_sheets` parses a finished `.xlsx` into heading/table blocks; `to_docx`, `to_pdf` render them. Also a standalone CLI |
| `llm.py` | `draft_scenario`: prompt (few-shot or top-2 token-overlap "RAG" from `scenarios/`), call runtime, parse JSON, clamp S/O/D, validate, stamp DRAFT, write YAML + audit log |
| `scenarios/` | `cnc_femoral_stem`, `spinal_peek_cage`, `sterile_packaging` |
| `docs/` | `ap-logic.md`, `detection-bridge.md`, `llm-coldstart.md`, `index.html` (landing page) |

## Data flow
```
scenarios/<name>.yaml --load_scenario--> dict (scope "auto" date -> today)
  -> validate_scenario (check) : required keys, S/O/D int 1-10, gauge_ref warnings
  -> build_workbook: sheets 1-4 from data, 5 from get_action_priority(S,O,D),
                     6 from actions (revised S/O/D -> revised AP),
                     7 from compute_metrics, 8 (optional) ISO 14971 mapping
  -> .xlsx --export.read_sheets--> to_docx / to_pdf   (when --format docx|pdf|all)

draft: free text -> llm._call_runtime -> JSON -> clamp + validate -> scenarios/<name>.yaml (+ .audit.log)
       -> engineer review -> check -> generate
```
`generate` imports `export` lazily, so Word/PDF dependencies are only needed for those formats. `draft` imports `llm` lazily.

## Key decisions (reasoning from code and history)
- **Data-driven engine (commit e93ff89, 2026-06-22).** Replaced three per-scenario generator scripts with one engine plus YAML. `docs/ap-logic.md` records why: hand-stored Sheet 7 counts in the old scripts were already inconsistent with Sheet 5, so metrics are now derived.
- **Simplified AP.** `get_action_priority` is a readable rule function, documented as not the full handbook table. Chosen for auditability.
- **Gauge bridge as cross-check (2026-09-13).** `suggest_detection` maps a `grr-analysis-tool --json` summary (`metrics.status`, `metrics.ndc`) to a suggested D (2, 4, 6, 8). It warns on disagreement greater than 2 and never overwrites the engineer's D. Correlation is by list index.
- **LLM drafting is advisory.** The model never writes AP; drafts are watermarked, S/O/D clamped, and prompts plus raw output are logged to a sidecar file for traceability.
- **Claude API backend added (2026-09-13)** as a third `_call_runtime` branch via stdlib `urllib` (no SDK dependency); requires `ANTHROPIC_API_KEY`. Offline Ollama remains the default.
- **Flat single-module packaging** (`pyproject.toml`, hatchling) bundling the scenarios so `pip install .` yields a `foremode` command.

## Constraints
Python 3.9+. Required: `openpyxl`, `PyYAML`. Extras: `docs` (python-docx, reportlab), `llm` (jsonschema), `all`. `llm._call_runtime` only accepts `http(s)` endpoints. stdout is reconfigured to UTF-8 for Windows consoles.

## Known limitations
- AP is a simplification; ratings in the bundled scenarios are illustrative samples.
- `gauge_ref` pairing is positional (`failures[i]` with `ratings[i]`), so reordering one list silently breaks it.
- `docs/llm-coldstart.md` still describes the feature as "design / pre-implementation" with a `--llm-generate` flag and non-goal of "no cloud calls"; the shipped command is `draft` and the Claude backend does call a cloud API. The README's "no cloud, no account" line applies to the default Ollama path only.
- `llm.py` module docstring still carries an "INTEGRATION" block describing flags that were wired differently.
- Tests are plain-assert self-checks (8 in `test_foremode.py`, 12 in `test_llm.py`, counted statically); the LLM tests stub the network. No CI, coverage gate, or linter is configured.
- Committed sample outputs are generated artifacts and can go stale if the engine changes.

## Regulatory framing (as used in the repo)
README cites 21 CFR 820, ISO 13485, ISO 11607-1, ISO 14971 (bridge sheet) and AIAG-VDA 2019 as context for the sample scenarios. No compliance or validation claim is made; the README states generated pFMEAs require qualified engineer review.
