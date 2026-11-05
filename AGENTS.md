# AGENTS.md — Instructions for the AI Agent

This file defines the working rules for this project. Follow them at all times.

## Project structure

```
my-analysis/
├── AGENTS.md        # This file: instructions for the AI agent
├── plan.md          # Research question, theory, and analysis plan
├── mistakes.md      # Log of errors and lessons learned
├── data/
│   ├── raw/         # Original datasets — NEVER modify these files
│   └── derived/     # Cleaned and transformed datasets (generated)
├── src/             # Python analysis scripts
└── results/         # Generated tables and figures
```

## Rules

### 1. Preserve raw data
- Never modify, overwrite, rename, or delete anything in `data/raw/`.
- Raw data files are the single source of truth. Treat them as read-only.
- Any cleaning, filtering, recoding, or transformation must be done in code and written to `data/derived/`.
- If an original file needs replacement, the user adds the new file to `data/raw/`; the agent does not edit existing raw files.

### 2. Keep code reproducible
- All analysis steps must live in scripts under `src/` — no manual, out-of-script edits to data.
- Scripts should run top-to-bottom without errors and regenerate all derived data and outputs from `data/raw/`.
- Use relative paths (relative to the project root), not absolute paths.
- Set random seeds for any stochastic step (sampling, bootstrap, model initialization).
- Record package versions/dependencies so results can be recreated later.
- Do not hardcode numbers copied from output into later scripts; compute them programmatically.

### 3. Save outputs in the correct folders
- Cleaned/transformed datasets → `data/derived/`
- Python scripts → `src/`
- Tables (CSV, LaTeX, etc.) → `results/`
- Figures (PNG, PDF, etc.) → `results/`
- Never write generated outputs to `data/raw/` or the project root.

### 4. Documentation and logging
- Keep `plan.md` updated with the research question, theoretical background, and the analysis plan before writing analysis code.
- When an error occurs or a wrong approach is taken, log it in `mistakes.md` with: what happened, the cause, and the lesson learned.
