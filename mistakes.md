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

## M3 (2026-11-12) Haul matching: four wrong-airport rules, caught by checking the output

- **What happened.** I (Claude Code) wrote four rules in the first versions of `01a_add_haul.py` that picked the wrong airport:
  1. *Averaging airports with the same name.* "Portland" (Oregon and Maine, 4,070 km apart) and "florida" became the midpoint of their airports, a point with no airport near it.
  2. *A loose word match.* "las_palmas" matched Palmas in Brazil (not Gran Canaria), and "labuan_bajo" (Indonesia) matched Labuan in Malaysia.
  3. *Exact city before airport size.* "athens" matched the small airport of Athens, Georgia (USA), because Athens, Greece is filed under the municipality "Spata". So Athens to Boston came out as 1,424 km, short haul, when the true distance is ~7,600 km, long haul.
  4. *A trailing 3-letter word read as an airport code.* "la_paz" became PAZ, Mexico, instead of La Paz, Bolivia.
- **Cause.** I optimised for coverage (match rate) and treated a match as correct. Each rule was plausible on its own, but I hadn't checked what it actually matched.
- **How it was caught.**
  - Rules 1, 2 and 4: by listing the most frequent matches for each rule and reading them.
  - Rule 3: by checking the 30-route sample against known distances.
  - The Portland error was only exposed after a later rule change (the 150 km check). Before that it was silently inside the "matched" share.
- **Fix.**
  - Airports more than 150 km apart, or in different countries, are `ambiguous`, never averaged.
  - The word match is accepted only if the leftover words point to the same country.
  - A large airport found by a wider name match beats a medium one with the exact city name, unless the exact match already has a large airport. That keeps "london" from pulling in East London, South Africa.
  - A trailing code is accepted only if the rest names a city in the same country.
  - Coverage went from 94% (with wrong matches) to 92% (checked).
- **Lesson.** A higher match rate isn't better if the extra matches are wrong. For every matching or recoding rule, look at what it matched, not only how much.
- **New rule:** *"For every rule that maps text to categories or entities, print the most frequent matches per rule and check a random sample against an outside truth before using the result. Report the coverage only together with that check."*
- **Adopted 2026-11-12** as Claude-specific rule 1 in `CLAUDE.md`, not `AGENTS.md` (the user's choice).
