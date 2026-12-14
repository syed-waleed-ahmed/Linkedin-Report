# CLAUDE.md

Guidance for AI coding agents working in this repository. The [README](README.md) describes the scores and outputs;
CI is in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## What this is

A small prototype that scores one LinkedIn post: it extracts text features, predicts a performance score with a
heuristic, scores the post's audience against an Ideal Customer Profile (ICP), and writes CSVs, charts and an HTML
report to `out/`. A Streamlit dashboard reads `out/`, and an optional script posts the top results to Slack. Python
(pandas, NumPy, Matplotlib, Streamlit, Requests), run from the repository root.

## Environment

```bash
uv venv --seed --python 3.11 .venv
uv pip install --python .venv/Scripts/python.exe -r requirements.txt
```

## Commands

```bash
.venv/Scripts/python Linkedin_Report.py        # writes everything to out/
.venv/Scripts/python -m streamlit run app.py   # dashboard over out/
.venv/Scripts/python -m py_compile Linkedin_Report.py app.py slack_alert.py
```

`slack_alert.py` posts to a real webhook and needs `SLACK_WEBHOOK_URL`; do not run it unless asked. CI (Ubuntu,
Python 3.11, `MPLBACKEND=Agg`) compiles the three scripts, deletes `out/`, reruns `Linkedin_Report.py`, and asserts
that the seven output files exist and are non-empty, that `summary_ranked.csv` has its five key columns, that the PNGs
are real, and that the HTML has its title. `app.py` and `slack_alert.py` are compiled, never run. There is no test
suite, linter or formatter.

## Architecture in brief

- `Linkedin_Report.py` is one top-level script with no `main()`: importing it runs everything. The post text, its
  metrics, the audience breakdown (`AUDIENCE`) and the ICP weights (`ICP`) are constants at the top of the file.
- `app.py` and `slack_alert.py` only read `out/` (`summary_ranked.csv` and the other CSVs) and use relative paths.
- `posts.csv`, `audience.csv` and `icp_config.json` hold the same sample as the constants, for reference. No script
  reads them, so editing them changes nothing.

## Gotchas

- `out/` is committed and `Linkedin_Report.py` overwrites it in place. The committed files come from a sample with
  zero impressions and clicks and an all-zero audience breakdown, so its engagement rate (impressions are clipped to
  1), CTR and ICP score are placeholders, as the README says. Do not quote them as results.
- The ICP score comes from an inline lambda that lists each ICP key by name. `compute_icp_score` (which normalises)
  is defined but never called, so adding a role, industry or size to `ICP` has no effect until the lambda names it.
  The score is deliberately not normalised to 0 to 1 (README, "ICP relevance").
- The script builds a one-row frame from the constants, so the learned hashtag and time lifts (which need 5 or more
  rows) never apply today, and with `CREATED_AT` empty the hour and weekday features are missing.
- Workflows pin every action to a full commit SHA with a `# vX.Y.Z` comment, which Dependabot updates, and check
  out with `persist-credentials: false`. Keep both when adding a step.

## Knowledge graph

`graphify-out/` holds a locally generated graphify knowledge graph of this repository; it is gitignored.

- For architecture questions, read `graphify-out/GRAPH_REPORT.md` (most connected nodes and communities) before
  opening many files. Leave the folder out of searches and edits.
- After changing code, refresh it with `graphify update .` (AST only, no LLM calls).
