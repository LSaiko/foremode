# CLAUDE.md — foremode

Data-driven AIAG-VDA 2019 pFMEA generator: a plain-YAML process description in, a 7-step Excel workbook (optionally Word/PDF and an ISO 14971 bridge sheet) out. One engine (`foremode.py`), many scenarios (`scenarios/*.yaml`). See `README.md`, `overview_architecture.md`, `Changelog.md`.

## Claude role
**Maintainer / drafting assistant.** The only runtime Claude call is the optional `draft` command (`llm.py`), which asks a model (local Ollama, an OpenAI-compatible server, or the Claude API) to draft a scenario YAML.
- NEVER let a model write Action Priority. AP is always computed by `get_action_priority(s, o, d)`.
- NEVER present drafted S/O/D values as final. `llm.py` stamps `_llm_draft: true` and a DRAFT banner in `risk_note`; keep that.
- NEVER claim this is a full AIAG-VDA handbook lookup. `get_action_priority` is a documented simplification (`docs/ap-logic.md`).
- NEVER commit API keys. The Claude backend reads `ANTHROPIC_API_KEY` from the environment.

## Non-negotiable constraints
- `pathlib.Path` for paths (no `os.path` anywhere in the code today); read files with `encoding="utf-8"`.
- Secrets from the environment only (`llm.py` uses `os.environ.get("ANTHROPIC_API_KEY")`).
- Computed, never hand-entered: Sheet 7 metrics and every AP derive from `ratings` and `actions` via `compute_metrics` / `get_action_priority`.
- A missing or malformed `gauge_ref` is a warning, never a crash (`_load_gauge`).
- The manual D rating always wins over the gauge-suggested D; the bridge only warns when they differ by more than 2.
- No new required dependencies: required are `openpyxl`, `PyYAML`; Word/PDF (`python-docx`, `reportlab`) and `jsonschema` are extras. LLM HTTP uses stdlib `urllib`.
- Pydantic is not used in this repo (scenarios are plain dicts validated by `validate_scenario`); do not introduce it without a decision.
- No `num_workers` / multiprocessing exists; none is needed.
- Regulatory language (21 CFR 820, ISO 13485, ISO 11607, ISO 14971) is context in README and scenarios. Output is a starting point that a qualified quality engineer must review; it is not a compliance claim.

## Layout
- `foremode.py` engine + CLI (`list`, `new`, `check`, `draft`, `generate`, `changelog`)
- `export.py` Word/PDF renderer (reads a generated `.xlsx`; also standalone; `--selfcheck`)
- `llm.py` optional drafting module (Ollama / OpenAI-compatible / Claude API)
- `scenarios/*.yaml` three bundled scenarios; `docs/` AP logic, detection bridge, LLM design note, Pages `index.html`
- `test_foremode.py`, `test_llm.py` self-checks; `pfmea_*.{xlsx,docx,pdf}` committed sample outputs

## Commands
```
pip install -r requirements.txt          # or: pip install ".[all]"
python test_foremode.py                  # self-runner (also pytest-compatible)
python test_llm.py
python export.py --selfcheck             # needs python-docx + reportlab
python foremode.py check <scenario>
python foremode.py generate <scenario> --format all --iso14971
```
No CI workflow, linter config or coverage gate exists in the repo (none verified). The `docs/` folder is the GitHub Pages source per the README link.

## Conventions
- Scenario schema = `REQUIRED_KEYS` in `foremode.py`; `failures[i]` and `ratings[i]` are kept in lockstep by position.
- Severity/Occurrence/Detection are ints 1-10; `llm.py` clamps out-of-range LLM values and logs each clamp.
- `draft` writes a sidecar `<yaml>.audit.log` (prompts, raw response, warnings); it is gitignored.
- Workbook palette: navy `1F3864`; AP fills red/amber/green (`C00000` / `FFC000` / `92D050`).
