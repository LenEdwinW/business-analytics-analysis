# mistakes.md: where the agent went wrong

Each entry: what happened, the cause, how it was caught, the lesson, and whether a new AGENTS.md rule is needed.

---

## M1 (2026-11-12) `01_load_clean.py` crashed twice on missing values

- **What happened.** The first version of the route parser used `origin or pd.NA` and crashed with "boolean value of NA is ambiguous". After I replaced it, the line marking connecting flights crashed with "Invalid value 'nan' for dtype 'bool'", because I tried to put a missing value into a plain True/False column.
- **Cause.** I (Claude Code) wrote the code assuming that missing values behave like `None`. In pandas 3, `pd.NA` can't be used in an `if` or `or`, and a plain `bool` column can't hold a missing value.
- **How it was caught.** Running the script. It stopped before writing any output, so no wrong data was produced.
- **Fix.** I parse routes with a vectorised regex (`str.extract`) and store `is_connecting` as a nullable `boolean`. After the fix I checked that origin/destination/via are filled in, and that the 2,681 rows without a route have `is_connecting` missing rather than False.
- **Lesson.** A crash is the harmless case. The dangerous version is a missing route silently turning into `False` ("direct flight"). That would bias any later comparison of connecting and direct flights. Missing values must stay missing.
- **New rule?** Not yet. If the same kind of error comes back, I'll propose: "Never turn a missing value into False/0; use nullable dtypes and check the missing count after each recode."

## M2 (2026-11-12) Setup: OneDrive broke the uv environment (not an agent error, logged for the record)

- **What happened.** `uv add openpyxl` failed with "Failed to read metadata from … my_analysis-0.1.0 2.dist-info".
- **Cause.** The project folder is synced by OneDrive. uv rebuilt the placeholder package on every `uv run`, and OneDrive created a conflict copy of its metadata folder.
- **How it was caught.** The error message. `find .venv -name "* 2*"` showed the copy.
- **Fix.** I deleted the copy and set `[tool.uv] package = false` in `pyproject.toml`. The scripts are run as files, so nothing needs to be installed as a package. Two `uv run` calls in a row then worked with no rebuild.
- **Lesson.** Check the environment works before blaming the code. A synced folder can change files behind the tools' backs.
