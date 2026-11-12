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
├── docs/            # Hand-written definitions: taxonomy.json, codebook.md
├── src/             # Python analysis scripts, numbered in run order
└── results/         # Generated tables and figures, one subfolder per script
```

## Data documentation

Read `data/README.md` before working with the data. It lists every column with its meaning, units, coding and missing share, plus the cleaning choices made in `src/01_clean_reviews.py`. Update it whenever a column or cleaning rule changes.

## Core rules (starter set)

These rules always apply. **A new rule is added here every time the agent makes a mistake that must not be repeated.**

1. Never modify anything in `data/raw/`.
2. After every filter, merge or drop, print the number of rows and the reason.
3. Every number in a write-up comes from a file in `results/`; name the script that made it.
4. Follow `plan.md`. Ask before changing anything in it, and list every analysis choice you make.
5. Fix random seeds, and log the prompt, output and model name of every model call.
6. No causal claims unless the design supports them. Say "I am not sure" when you are not.

## Rules — details

### 1. Preserve raw data
- Never modify, overwrite, rename, or delete anything in `data/raw/`. (Core rule 1)
- Raw data files are the single source of truth. Treat them as read-only.
- Any cleaning, filtering, recoding, or transformation must be done in code and written to `data/derived/`.
- If an original file needs replacement, the user adds the new file to `data/raw/`; the agent does not edit existing raw files.

### 2. Keep code reproducible
- All analysis steps must live in scripts under `src/` — no manual, out-of-script edits to data.
- Scripts should run top-to-bottom without errors and regenerate all derived data and outputs from `data/raw/`.
- Use relative paths (relative to the project root), not absolute paths.
- Set random seeds for any stochastic step (sampling, bootstrap, model initialization), so results are exactly reproducible. (Core rule 5)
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
- `plan.md` governs the analysis. Do not change it without asking the user first, and list every analysis choice you make (variable selection, transformations, model specification, sample restrictions, etc.). (Core rule 4)
- When an error occurs or a wrong approach is taken, log it in `mistakes.md` with: what happened, the cause, and the lesson learned — and add a rule to the Core rules above if the mistake could recur.

### 5. Data handling transparency
- After every filter, merge, or drop of rows, print the number of rows before and after, and state the reason. (Core rule 2)

### 6. Reporting and honesty
- Every number quoted in a write-up must come from a file in `results/`, and the write-up must name the script that produced it. (Core rule 3)
- Log the prompt, output, and model name of every model call (e.g., an LLM/API call used anywhere in the project). (Core rule 5)
- No causal claims unless the research design supports them. If uncertain, say "I am not sure". (Core rule 6)
