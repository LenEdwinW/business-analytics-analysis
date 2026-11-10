# plan.md: Synthetic passengers vs. real passengers

> Status: **DRAFT v0.1** (2026-11-10). Nothing here is final until the user approves it.
> The items marked **[OPEN]** need a decision before the code that depends on them is written.
> Under AGENTS.md rule 4, any change to this file needs the user's approval first.

---

## 1. Value proposition

> We help **airlines and aviation product teams** decide **whether AI-generated "synthetic passengers" can be trusted to predict how real passengers will rate a new product (a new route, cabin, or airline) before any real passenger has flown it** by **testing synthetic passengers against tens of thousands of real Skytrax reviews, measuring exactly where they are accurate and where they mislead, and turning that error into a calibrated forecast tool.**

**Why it matters.** Passenger surveys and product tests are slow and expensive, and they are impossible before launch. Vendors now sell LLM "personas" as a cheap substitute. Before relying on them, a company needs to know three things: how biased they are, for which passenger segments, and for what kind of question (ranking options vs. predicting levels vs. predicting how much passengers disagree).

**Brief alignment.** This is idea 12 in the brief, "Synthetic customers": *"Personas matching your real respondents answer the same survey; you compare their answers with the real ones."* The relevant readings are set C (Argyle et al. 2023; Bisbee et al. 2024; Wang, Morgenstern & Dickerson 2025; Brand, Israeli & Ngwe).

---

## 2. Research question

**Main question.** How closely do LLM-generated synthetic passengers reproduce real passengers' ratings of airlines, in average level, spread, ranking of airlines, and differences between passenger segments?

**Sub-questions.**
1. Are synthetic ratings systematically higher or lower than real ones? (bias)
2. Do synthetic passengers disagree with each other as much as real ones do? (spread)
3. Do synthetic passengers rank airlines in the same order as real ones? (ranking)
4. Do they reproduce real differences between segments, e.g. business vs. economy class or low-cost vs. full-service? (segment gaps)
5. Does the model do better when it knows the airline's name? (memorisation vs. reasoning)
6. After a correction learned on some airlines, how accurate are forecasts for airlines the correction never saw? (usefulness for "new" products)

---

## 3. Theory and hypotheses

LLMs learn an "average" voice from text. When asked to role-play a person, they tend to be **agreeable and positive** and to give **typical, low-variance answers**. They reproduce **stereotypes of groups** better than the real variation within groups. They do carry **real knowledge about well-known brands**, but that knowledge may be memorised from reviews rather than reasoned out.

| # | Hypothesis | Grounded in |
|---|---|---|
| H1 | Synthetic overall ratings are **higher** than real ones (positivity bias). | General sycophancy and positivity finding; Brand et al. |
| H2 | Synthetic ratings have a **smaller spread** (SD ratio < 1). | Bisbee et al. (2024) |
| H3 | Real **segment gaps** (e.g. business vs. economy, full-service vs. low-cost) are **reproduced in direction but compressed in size**. | Wang et al. (2025); Argyle et al. (2023) |
| H4 | Synthetic passengers **rank airlines similarly** to real passengers (high rank correlation). | Argyle et al. (2023): aggregate patterns are reproduced |
| H5 | Accuracy is **higher when the airline is named** than when it is anonymised. | Memorisation of public reviews |

### What would prove us wrong (pre-specified)
Hypotheses are judged on 95% confidence intervals from a bootstrap clustered by airline (see §6).
- **H1 is rejected** if the CI of the mean paired difference (synthetic minus real) includes 0 or is negative.
- **H2 is rejected** if the CI of the SD ratio includes or exceeds 1.
- **H3 is rejected** if the synthetic segment gap is the same size as the real one (the CI of the ratio of gaps includes 1) or has the opposite sign.
- **H4 is rejected** if Spearman's ρ between real and synthetic airline means is below **0.5**.
- **H5 is rejected** if the error with names is not lower than without names (CI of the difference includes 0).

**Overall verdict rule, fixed in advance:**
- Synthetic passengers are **"usable for ranking"** if ρ ≥ 0.7 on the held-out airlines.
- They are **"usable for level forecasts"** only if, after calibration, the held-out MAE of airline mean scores is ≤ 0.5 points on the 1–10 scale.
- They are **"usable as a survey replacement"** only if, in addition, H2 and H3 are rejected (meaning spread and segment gaps are reproduced).

[OPEN] Confirm the thresholds 0.5 / 0.7 / 0.5 points.

---

## 4. Data

### 4.1 Main dataset: Skytrax airline reviews
- **Source.** Kaggle "Airline Reviews" (user *juhibhojani*), scraped from airlinequality.com. The description says it has ~23,171 rows and 20 columns.
- **Alternative.** Mendeley Data "Airline Travel Reviews Data (Skytrax)", 64k+ reviews, published 2026. It is newer, which matters for §6.6.
- **[OPEN]** Which file goes into `data/raw/`? The licence must be checked on the download page and written here.
- **Expected columns** (to be verified on download; nothing below has been confirmed yet):
  - airline name, review date, date flown, verified flag
  - type of traveller (solo leisure, couple leisure, family leisure, business)
  - seat type (economy, premium economy, business, first)
  - route (origin → destination), aircraft
  - overall rating (1–10)
  - sub-ratings (1–5): seat comfort, cabin staff service, food and beverages, inflight entertainment, ground service, wifi and connectivity, value for money
  - recommended (yes/no)
  - review title and review text
- **Privacy.** If a reviewer-name column exists, it is dropped in the first script. Review text is **never sent to a model**; it is used only for optional local comparisons.

### 4.2 Supplementary table: airline attributes (built by us)
`data/raw/airline_attributes.csv` holds one row per airline in the sample. It is compiled by the user, with a source for each value, and the agent does not edit it.

- `business_model`: full-service / low-cost / hybrid
- `alliance`: Star / oneworld / SkyTeam / none
- `home_region`
- `hub`
- `source_url`

The purpose is to describe an airline to the model **without its name** (the anonymised condition and the "new airline" use case).

### 4.3 Data documentation
`data/README.md` will list every column with its meaning, units, missing-value share and coding. It is a deliverable for the 9 Nov session and gets referenced from AGENTS.md.

---

## 5. Design

### 5.1 Unit of analysis and matched-pair design
Each sampled **real review = one real passenger**. For each one we create **one synthetic passenger with exactly the same observable attributes**:
- airline, or its anonymised profile
- route and haul (short or long)
- seat type
- traveller type
- month and year flown
- aircraft, if available

The synthetic passenger answers the **same questionnaire**: overall 1–10, the 7 sub-ratings 1–5, and recommended yes/no. This gives a **paired** comparison: same situation, real vs. synthetic answer.

### 5.2 Sample
- **Airlines.** The [OPEN] **30** airlines with the most reviews, chosen to include both full-service and low-cost carriers.
- **Reviews.** Stratified by airline × seat type × traveller type; target [OPEN] **~1,500** real reviews (≈ 50 per airline).
- **Pilot.** 50 reviews first, to check parsing, prompt behaviour and the real cost per call. The full run starts only after the user approves.
- **Seed.** `SEED = 20595` for all sampling and bootstrapping.
- **Row counts.** Every filter prints rows before and after, and the reason (AGENTS.md rule 2).

### 5.3 Conditions
| Condition | What the model sees about the airline | Purpose |
|---|---|---|
| **A: Named** | Airline name + persona + flight details | Best case; tests memorisation (H5) |
| **B: Anonymised** | Airline profile from §4.2 (business model, alliance, region) + persona + flight details, **no name** | Realistic "new airline / new product" case |

1,500 reviews × 2 conditions ≈ **3,000 model calls** for the primary model.

### 5.4 Model and prompt
- **Primary model:** [OPEN] e.g. `claude-haiku-5-5`, called through the Anthropic API.
- **Second model:** [OPEN] e.g. `claude-sonnet-5-5`, for the brief's "same question with another model" check.
- **The exact model IDs are written here BEFORE the first call** (brief requirement).
- **Sampling.** Default temperature, **not 0**. A temperature of 0 would remove all spread and make the H2 test unfair. The exact settings are recorded in every log entry.
- **Prompt.** A fixed template stored in `src/prompts/persona_v1.txt`. It contains only the persona and flight attributes and never any real rating or review text. The output is strict JSON: `{"overall": int, "seat_comfort": int, ..., "recommended": bool, "short_review": str}`.
- **Leak check.** A script asserts that no prompt contains any real rating value or review text.
- **Logging.** Every call is appended to `data/derived/model_calls.jsonl` with: timestamp, model ID, parameters, full prompt, raw response, parsed result and review ID. Calls are **cached**: a review/condition/model combination that already exists is never re-sent. This makes the analysis exactly reproducible from the log.
- **Key.** The API key lives only in `.env` (git-ignored).

### 5.5 Calibration (for the "new product" forecast)
- **Split by airline.** 15 calibration airlines and 15 held-out airlines (seeded). Splitting by airline mimics forecasting an airline the correction has never seen.
- **Correction.** A simple linear map, real = a + b × synthetic, fitted on the calibration airlines. This is a two-parameter correction, not a machine-learning model.
- **Evaluation.** Applied to the held-out airlines; report MAE, bias and ρ.
- [OPEN] Fit the correction overall or per seat type.

---

## 6. Analysis

| Step | Metric | Hypothesis |
|---|---|---|
| 6.1 Bias | Mean paired difference (synthetic − real) in overall rating; same for each sub-rating; recommended share | H1 |
| 6.2 Spread | SD ratio (synthetic SD / real SD), overall and within each airline × seat cell; plus the distribution plot | H2 |
| 6.3 Ranking | Spearman ρ between real and synthetic airline mean ratings | H4 |
| 6.4 Segment gaps | Real vs. synthetic gap for business vs. economy class, full-service vs. low-cost, business traveller vs. leisure; ratio of gaps | H3 |
| 6.5 Named vs. anonymised | Error metrics in condition A vs. B | H5 |
| 6.6 Memorisation check (optional) | Accuracy for flights before vs. after the model's training cutoff, if the data covers recent dates | H5 (extra) |
| 6.7 Calibration | Held-out MAE, bias and ρ after correction | Verdict rule |
| 6.8 Second model | Repeat 6.1–6.4 with the second model; explain any differences | Brief requirement |

- **Inference.** Confidence intervals come from a **cluster bootstrap by airline** (2,000 resamples, seed fixed), because reviews of the same airline are not independent.
- **No causal claims.** This is a measurement-validity study, so it compares answers; it does not estimate the effect of anything (AGENTS.md rule 6).

---

## 7. Verification plan (20% of the grade)

1. **Parsing check.** 30 random rows in `data/derived/reviews_clean.csv` are compared by hand with the raw file.
2. **Leak check.** An automated assertion confirms no real rating appears in any prompt, and 10 prompts are read by hand.
3. **Headline number recomputed without the agent.** The mean paired difference and ρ are recomputed in a spreadsheet from `results/pairs.csv`.
4. **Fresh-session re-run.** A new agent session runs the analysis from `plan.md` alone; the differences are documented.
5. **Second model.** As in §6.8.
6. **Critic pass.** A fresh session audits the scripts line by line; the user decides which criticisms hold.
7. **Every model answer is traceable** in `model_calls.jsonl`.

Everything found goes into `mistakes.md`: what happened, the cause, how it was caught, and the lesson.

---

## 8. Pipeline (scripts in `src/`, numbered in run order)

| Script | Does | Writes |
|---|---|---|
| `01_load_clean.py` | Load the raw CSV, standardise columns, parse route/haul/dates, drop the name column, print row counts | `data/derived/reviews_clean.csv` |
| `02_describe.py` | First data report: counts, missing values, distributions | `results/data_report.md`, figures |
| `03_sample.py` | Select airlines, stratified review sample, calibration/held-out split | `data/derived/sample.csv` |
| `04_build_prompts.py` | Persona + flight prompts for conditions A and B; leak check | `data/derived/prompts.jsonl` |
| `05_generate.py` | Cached, logged API calls | `data/derived/model_calls.jsonl`, `data/derived/synthetic.csv` |
| `06_compare.py` | Metrics 6.1–6.5 with bootstrap CIs | `results/metrics.csv`, `results/pairs.csv` |
| `07_calibrate.py` | Calibration and held-out evaluation | `results/calibration.csv` |
| `08_figures.py` | All figures for the write-up and the UI | `results/*.png` |
| `09_second_model.py` | Repeat with the second model | `results/metrics_model2.csv` |

Every number in the write-up names the file in `results/` and the script that produced it (AGENTS.md rule 3).

---

## 9. UI (bonus)

A **Streamlit** app (`src/app.py`). It reads only from `results/` and `data/derived/`, and never recomputes the graded numbers.

1. **Verdict.** Metric cards for bias, spread ratio, ρ and held-out MAE, plus a one-line verdict from the §3 rule.
2. **Validation explorer.** Pick an airline and see real vs. synthetic distributions per seat and traveller type, with paired example answers.
3. **New product simulator.**
   - **Inputs (only validated fields):** business model, alliance, region, route/haul, seat type, aircraft.
   - **Personas:** by default the real traveller-type mix for that kind of route from the data; a custom mode offers segment-share sliders; plus a number-of-personas slider.
   - **Output:** the raw synthetic score, the **calibrated** score with an uncertainty band from the held-out error, a warning on the underestimated spread, and example synthetic reviews labelled as synthetic.
   - Live calls are logged too, and they are marked "demo, not part of results".
4. **Method.** Model IDs, prompt, sample, limitations, and a summary of `mistakes.md`.

---

## 10. Analysis choices made so far (AGENTS.md rule 4)

1. Unit = individual review; matched-pair design.
2. Outcome = overall rating 1–10 (primary); sub-ratings and recommended are secondary.
3. Sample = top 30 airlines, ~1,500 stratified reviews. [OPEN]
4. Two information conditions: named vs. anonymised.
5. Temperature not 0, to allow natural spread.
6. Calibration = linear map, split by airline.
7. Inference = cluster bootstrap by airline, 2,000 resamples, seed 20595.
8. Review text is never sent to a model.
9. Verdict thresholds are fixed before seeing results. [OPEN]

## 11. Known limitations

- Skytrax reviewers self-select; people with strong experiences post more. "Real" here means real Skytrax reviewers, not all passengers.
- Reviews and model outputs use different "contexts": a real person rates after flying, while the model imagines the flight.
- The model may have read these exact reviews (addressed by H5 and 6.6, but not ruled out).
- The airline attribute table is hand-built and coarse.

## 12. Timeline (brief sessions)

| Session | Target |
|---|---|
| Thu 12 Nov | Data in `data/raw/`, `data/README.md`, pilot run, main analysis run twice (step by step, and agent alone), choices list |
| Mon 16 Nov | Headline recomputed without the agent, second-model and fresh-session re-runs, `mistakes.md` complete, first draft |
| After | UI, final write-up |

## 13. Open decisions for the user

1. Dataset file (Kaggle juhibhojani or Mendeley) and its licence.
2. Primary and second model IDs (written here before the first call).
3. Sample size (30 airlines / ~1,500 reviews) and the pilot budget.
4. Verdict thresholds (§3).
5. Calibration overall or per seat type.
6. Who compiles `airline_attributes.csv` (user, with sources).
