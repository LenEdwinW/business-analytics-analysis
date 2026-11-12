# hand_checks.md: what the user checks by hand, and what they found

This is the evidence for the verification part of the grade (20%): *what you checked, how, and against what*. Fill in the "Result" lines as you go. If something is wrong, write it down here **and** tell the agent, so it goes into `mistakes.md`.

Open the CSV and xlsx files in Excel. The data files are in `data/derived/` and `data/raw/` (not in git).

---

## Task 1: Label the 200 reviews (the big one, ~2–3 h)

**File:** `data/derived/handlabel_200.xlsx`
**Rules:** `docs/codebook.md`. Read sections 1 and 2 once before you start, and keep them open.

1. **Don't open** `data/derived/handlabel_200_key.csv` (it says which reviews were picked by trigger words), and don't look at any model output until all 200 are done.
2. For each row, read `review_header` and `review_text`, then pick a code in each of the three dropdown columns (E, F, G). Every cell gets a code; use `not_mentioned` when the review doesn't say.
3. Hard case? Write a few words in `note` (column H).
4. Note your start and end time.
5. When all 200 are done, **save a copy as `data/raw/handlabels_200.xlsx`**. Your labels are original data, so they go into `raw/`, where no script can change them.

- Start / end time: …
- Result: …

## Task 2: Check the airline business-model table (~15 min)

**File:** `data/derived/airline_business_model_draft.csv` (30 airlines, drafted by the agent)

1. For each row, open `source_url` and check `business_model` (`full_service` / `low_cost` / `hybrid`). Look closely at the 4 rows with `agent_confidence` = medium (Aer Lingus, Alaska, JetBlue, Virgin Australia).
2. Change a value if you disagree, and write `yes` in `user_checked` for every row.
3. **Save it as `data/raw/airline_business_model.csv`.**

- Result (2026-11-12): **done.** All 30 rows checked against the sources; **0 values changed**. The user agreed with every categorisation and found the agent's classification conservative. Saved as `data/raw/airline_business_model.csv`.
- Side finding (agent): Excel saved the file with `;` as the separator. Two agent notes contained a `;`, so they were cut off (Aer Lingus, JetBlue), and the Aer Lingus row has no `yes` in `user_checked`. The business-model values are unaffected. The user's statement "agreed completely" covers Aer Lingus. Logged as mistakes.md M6.

## Task 3: Three claims from the data report (~10 min)

**Claims:** section 7 of `results/03_describe/data_report.md`
**File to check them in:** `data/derived/reviews_clean.csv`

Filter: `seat_type` and `type_of_traveller` not empty, `has_text` = TRUE. Then:
1. The share with `overall_rating` = 1 (expected 38.0%).
2. The mean `overall_rating` where `seat_type` = business_class (expected 5.96).
3. The airline with the most rows (expected american-airlines, 5,747).

- Result: …

## Task 4: Cleaning check, 10 of 30 rows (~10 min)

**File:** `results/01_clean_reviews/cleaning_check_sample.csv`

For 10 rows, open the raw file `data/raw/Skytrax Airline Review Data.xlsx` at the row in `excel_row`. Check that the airline, date, rating, seat type, traveller type and route match.

- Result: …

## Task 5: Haul check, 10 of 30 routes (~10 min)

**File:** `results/02_add_haul/haul_check_sample.csv`

For 10 routes, look up the distance between the two airports on a distance calculator (e.g. search "<code> to <code> distance"). Check that it's within ~5% of `distance_km`, and that `haul` is right (short < 1,500 km, medium 1,500–4,000 km, long > 4,000 km).

- Result: …
