# plan.md: Synthetic passengers vs. real passengers

> Status: **DRAFT v0.2** (2026-11-12). It includes the professor's feedback of 2026-11-11 (§0) and the user's decisions so far (§14).
> Items marked **[OPEN]** need a decision before the code that depends on them is written.
> Under AGENTS.md rule 4, any change to this file needs the user's approval first.

---

## 0. Professor feedback (2026-11-11) and how this plan responds

| Feedback | Response in this plan |
|---|---|
| "Sounds like a plan." | The core design is kept. |
| Use an open-source model (Mistral, Qwen, Llama) if possible; otherwise Claude Haiku is fine. | The primary model is a local open-source model run through Ollama; Claude Haiku 5.5 is the second model (§5.5). |
| "Be explicit on the technique." Q1: will you draw demographic variables from a joint distribution? | Yes: personas come from the **empirical joint distribution**, by sampling whole real reviewer profiles, never independent variables (§5.2). |
| Q2: how will you derive behavioural variables for the personas? | Pre-flight behaviours are extracted from the review text with a codebook and 200 hand labels (§5.3). Persona richness becomes an experiment (§5.4, H6). |

---

## 1. Value proposition

> We help **airlines and aviation product teams** decide **whether AI-generated "synthetic passengers" can be trusted to predict how real passengers will rate a new product (a new route, cabin, or airline) before any real passenger has flown it** by **testing synthetic passengers against thousands of real Skytrax reviews, measuring exactly where they are accurate and where they mislead, and turning that error into a calibrated forecast tool.**

**Why it matters.** Passenger surveys are slow and expensive, and they are impossible before launch. Vendors now sell LLM "personas" as a cheap substitute. Before relying on them, a company needs to know three things: how biased they are, for which segments, and for what kind of question (ranking options vs. predicting levels vs. predicting how much passengers disagree).

**Brief alignment.** This is idea 12, "Synthetic customers": *"Personas matching your real respondents answer the same survey; you compare their answers with the real ones."* The relevant readings are set C (Argyle et al. 2023; Bisbee et al. 2024; Wang, Morgenstern & Dickerson 2025; Brand, Israeli & Ngwe).

---

## 2. Research question

**Main question.** How closely do LLM-generated synthetic passengers reproduce real passengers' ratings of airlines, in average level, spread, ranking of airlines, and differences between passenger segments? And does giving personas more behavioural detail make them more accurate?

**Sub-questions.**
1. Are synthetic ratings systematically higher or lower than real ones? (bias)
2. Do synthetic passengers disagree with each other as much as real ones do? (spread)
3. Do synthetic passengers rank airlines in the same order as real ones? (ranking)
4. Do they reproduce real segment differences, e.g. business vs. economy class or low-cost vs. full-service? (segment gaps)
5. Does the model do better when it knows the airline's name? (memorisation vs. reasoning)
6. Do richer personas (more context, then pre-flight behaviours) reduce the error? (persona richness)
7. After a correction learned on some airlines, how accurate are forecasts for airlines the correction never saw? (usefulness for "new" products)

---

## 3. Theory and hypotheses

LLMs learn an "average" voice from text. When asked to role-play a person, they tend to be **agreeable and positive** and to give **typical, low-variance answers**. They reproduce **stereotypes of groups** better than the real variation within groups. They do carry **real knowledge about well-known brands**, but that knowledge may be memorised rather than reasoned out. Conditioning on richer individual backstories can improve how well they match real people (Argyle et al. 2023).

| # | Hypothesis | Grounded in |
|---|---|---|
| H1 | Synthetic overall ratings are **higher** than real ones (positivity bias). | General sycophancy and positivity finding; Brand et al. |
| H2 | Synthetic ratings have a **smaller spread** (SD ratio < 1). | Bisbee et al. (2024) |
| H3 | Real **segment gaps** are **reproduced in direction but compressed in size**. | Wang et al. (2025); Argyle et al. (2023) |
| H4 | Synthetic passengers **rank airlines similarly** to real ones. | Argyle et al. (2023) |
| H5 | Accuracy is **higher when the airline is named** than when it is anonymised. | Memorisation of public reviews |
| H6 | **Richer personas are more accurate:** error(L3) < error(L2) < error(L1). | Argyle et al. (2023), backstory conditioning |

### What would prove us wrong (pre-specified)
All tests use 95% confidence intervals from a cluster bootstrap by airline (§6).
- **H1 is rejected** if the CI of the mean paired difference (synthetic minus real) includes 0 or is negative.
- **H2 is rejected** if the CI of the SD ratio includes or exceeds 1.
- **H3 is rejected** if the synthetic gap is the same size as the real one (the CI of the ratio of gaps includes 1) or has the opposite sign.
- **H4 is rejected** if Spearman's ρ between real and synthetic airline means is below **0.5**.
- **H5 is rejected** if the error with names is not lower than without names (CI of the difference includes 0).
- **H6 is rejected** if the CI of the MAE difference L2 − L3 **on the trait subset (§5.4)** includes 0 or is negative; the same test applies separately to L1 − L2 (all 1,000 reviews).

**Overall verdict rule, fixed in advance:**
- Synthetic passengers are **"usable for ranking"** if ρ ≥ 0.7 on the held-out airlines.
- They are **"usable for level forecasts"** only if, after calibration, the held-out MAE of airline mean scores is ≤ 0.5 points on the 1–10 scale.
- They are **"usable as a survey replacement"** only if, in addition, H2 and H3 are rejected (meaning spread and segment gaps are reproduced).

[OPEN] Confirm the thresholds ρ 0.5 / 0.7 and MAE 0.5.

---

## 4. Data

### 4.1 Main dataset: Skytrax airline reviews (Mendeley) — decided
- **Source.** Mendeley Data, "Airline Travel Reviews Data (Skytrax)", ~64k reviews, published 2026 (https://data.mendeley.com/datasets/vgjk58vf8h). It was chosen over the Kaggle version because it is larger and newer, which allows the memorisation check in §6.
- **Verified 2026-11-12:** licence CC BY 4.0; 64,740 rows × 19 columns; reviews 2015-01-05 to 2025-08-07; 109 airlines. Columns and missing shares are in `data/README.md`.
- **Expected columns** (from Skytrax-derived datasets generally; not yet confirmed for this file):
  - airline, review date, date flown, verified flag
  - type of traveller (solo leisure, couple leisure, family leisure, business)
  - seat type, route, aircraft, possibly reviewer country
  - overall rating (1–10), sub-ratings (1–5), recommended (yes/no)
  - review title and text
- **If key columns are missing** (traveller type, seat type, overall rating), we fall back to the Kaggle juhibhojani dataset. That fallback needs the user's approval.
- **Privacy.** Reviewer names are dropped in the first script.

### 4.2 Supplementary table: airline attributes
One row per sampled airline: `business_model` (full-service / low-cost / hybrid), `alliance`, `home_region`, `hub`, `source_url`.
- **Workflow (decided).** The agent drafts it to `data/derived/airline_attributes_draft.csv` with a source URL for each row. The user checks every row and copies the final file into `data/raw/airline_attributes.csv` (the agent never writes to `data/raw/`).

### 4.2b Supplementary table: airport coordinates (for haul) — decided 2026-11-12
- **Why.** The plan uses haul (short / medium / long) for personas, segment comparisons and the conditional bootstrap, but the reviews contain no distances.
- **Source.** OurAirports `airports.csv` (https://ourairports.com/data/, public domain). The **user** downloads it into `data/raw/airports.csv`; the agent never writes to `data/raw/`. The download date goes in `data/README.md`.
- **Rule (`01a_add_haul.py`).** Each route end (`origin`, `destination`) is matched to an airport: first as a 3-letter IATA code (`lhr`), otherwise as a city name against `municipality` (lower case, spaces as underscores). If a city has several airports, the largest one (`large_airport` before `medium_airport`) is used; the error this causes is far below the class cut-offs. Distance = great-circle (haversine) km from origin to final destination, ignoring the stopover. Classes are defined in `taxonomy.json`: short < 1,500 km, medium 1,500–4,000 km, long > 4,000 km.
- **Unmatched routes** get haul `unknown` (never guessed). The match rate is printed and saved; 30 matched routes are checked by hand (§7).

### 4.3 Data documentation
`data/README.md` lists every column with its meaning, units, missing-value share and coding, and is referenced from AGENTS.md. `codebook.md` defines the behavioural categories (§5.3).

---

## 5. Design

### 5.1 Unit of analysis
Each sampled **real review = one real passenger**. Each one gets a **synthetic twin** that answers the same questionnaire: overall 1–10, 7 sub-ratings 1–5, and recommended yes/no. The comparison is **paired**: the same situation, a real answer and a synthetic answer.

### 5.2 Persona construction, part 1: observed attributes from the joint distribution (prof Q1)
- **Technique: empirical joint distribution, not independent draws.** Drawing each trait separately would create impossible people, such as a "family traveller in first class on a 1-hour domestic flight". So persona traits are always taken **together from one real reviewer**. This keeps all the real correlations between traveller type, seat class, route and haul (the data has no reviewer country, §11).
- **Validation (graded analysis).** Every persona is a **digital twin** of one sampled reviewer. Its traits are exactly that reviewer's observed attributes.
- **New-product simulator.** Personas are drawn by **conditional bootstrap**: real reviewer profiles are resampled with replacement (seeded) from reviews of *comparable* products, meaning the same haul, seat type and airline business model. This is a draw from the empirical joint distribution, conditioned on the product type.
- **Demographics not in the data** (age, gender, income) are **not invented**, because they could not be validated. This is a stated limitation (§11). Importing them from an outside joint distribution, such as passenger surveys, is possible future work, but it is not known yet whether good public tables exist.

### 5.3 Persona construction, part 2: behavioural variables from text (prof Q2)
- **Technique.** A model reads each review in the behaviour subsample (§5.6) and extracts **only stable traits that held *before* the flight**. The categories come from `taxonomy.json` (§5.8); "not mentioned" is a valid value. Draft categories:

| Variable | Values |
|---|---|
| `flying_frequency` | first-time flyer / occasional / frequent / not mentioned |
| `loyalty_status` | member with status / member / none mentioned |
| `airline_familiarity` | first time on this airline / repeat customer / not mentioned |
| `itinerary` | direct / connecting / not mentioned. **Check only, not a persona trait** (see below) |
| `travel_party` | with children / with elderly or reduced-mobility person / adults only / not mentioned |
| `fare_or_price_focus` | budget-focused / premium / award ticket / not mentioned |

- **`itinerary` is an accuracy check, not a persona trait (decided 2026-11-12).** The route already says whether a trip is connecting (`is_connecting`). So the extracted `itinerary` is compared with `is_connecting` on all extracted reviews where both are known. This gives a free accuracy measure of the extractor on ~1,000 reviews, on top of the 200 hand labels. Personas get `is_connecting` from the data, never the extracted value.
- **Never extracted:** anything about the flight experience itself (delays, food, staff, comfort, lost bags). That is the outcome, and giving it to the persona would leak the answer.
- **Verification.** The user hand-labels **200 reviews** with the codebook **before seeing any model labels**.
  - **Why stratified (decided 2026-11-12).** A keyword scan of the cleaned data found that the behaviours are rare: ~6% of reviews mention children, ~2% a status tier, ~1% a first trip on the airline; ~13% contain any trigger word at all. A purely random 200 would contain only a handful of real cases per variable, and κ would be unstable.
  - **Design.** **100 random** reviews from the behaviour subsample, plus **100 enriched** reviews drawn (seeded) from subsample reviews that contain at least one trigger word. The trigger words are fixed per variable in `taxonomy.json` before sampling. If fewer than 100 subsample reviews match, the rest come from matching reviews in the other main-sample reviews, which are then also extracted. Each review's half (`random` / `enriched`) is stored, but hidden from the labeller.
  - **Reporting.** Accuracy and Cohen's κ per variable, **separately for each half**: the random half shows accuracy under real conditions, the enriched half has enough real cases for a stable κ. A variable is dropped from L3 if κ < 0.6 on the enriched half. [OPEN] confirm κ 0.6.
- **Leakage test.** What people mention can carry their mood, e.g. "Gold member for 20 years, never again". We regress the real rating on the extracted traits, then on the L2 attributes. If the traits add more than **0.10** R² on top of the L2 attributes, L3 is flagged as possibly leaking outcome information, and the L3 results are reported with that caveat.
- **Extraction model.** The same local model as §5.5, run at temperature 0 so the extraction is deterministic. Every call is logged.
- **Output check.** The model must answer in JSON with one value per variable. Every value is checked against `taxonomy.json`. An answer outside the allowed values is retried once with the same seed plus a note listing the allowed values. If it is still invalid, it is stored as `invalid` (never fixed by hand or guessed) and counted in `results/behaviour_validation.csv`.

### 5.4 Persona richness levels (experiment for H6)
| Level | What the persona knows |
|---|---|
| **L1 Minimal** | traveller type + seat type |
| **L2 Context** | L1 + route, haul, connecting or direct, month/year flown, aircraft (when known) |
| **L3 Behavioural** | L2 + pre-flight behaviours from §5.3 (without `itinerary`) |

Every level also gets the airline: its name (named condition) or its profile from §4.2 (anonymised condition).

**Trait subset (decided 2026-11-12).** For a review where no behaviour is found, the L3 persona is identical to L2, so including such reviews only dilutes any L2-vs-L3 difference towards zero. H6's L2 − L3 test is therefore run on the **trait subset**: behaviour-subsample reviews with at least one extracted trait other than `not_mentioned` (excluding `itinerary`). Its size is reported. The same metrics on all 1,000 are reported as a secondary result, as is the share of reviews with any trait. That share is itself a business-relevant finding: how much persona detail public reviews can supply. The L1 − L2 test uses all 1,000.

### 5.5 Models
- **Primary model: a local open-source model via Ollama** (professor's preference). It is a Qwen, Llama or Mistral model in the 7–8B range, which fits the user's M2 MacBook with 16 GB of RAM.
  - **Decided 2026-11-12: `llama3.1:8b`** (Ollama digest `46e0c10c039e`, Q4_K_M, 8.0B parameters, Llama 3.1 Community Licence), run on Ollama 0.40.16. Training data ends around December 2023, so the 2024–2025 reviews cannot have been seen in training (useful for H5).
  - Smoke test (2026-11-12, not part of results): the same seed gave an identical answer twice; JSON was valid in 4/4 calls; ~2.3 s per call after loading, so ~9,000 local calls take about 6 hours.
  - Settings: temperature **0.8** for persona answers (not 0, so natural spread is possible; [OPEN] confirm 0.8), a **fixed seed per call** (derived from the review ID), and JSON output. Local weights with fixed seeds make the run exactly reproducible.
- **Second model: `claude-haiku-5-5`** via the Anthropic API (professor-approved). It repeats the main run (§5.6).
  - This model does not accept custom temperature settings, so its default sampling is used and recorded. Its exact reproducibility comes from the call cache.
  - [OPEN] effort level `low` (cheap, enough for a short rating task) vs. the default `medium`.
  - Estimated cost: a few dollars at most; measured in the pilot.
- **Prompt.** A fixed template in `src/prompts/persona_v1.txt`. It contains only persona and flight attributes, never a real rating or review text. The output is strict JSON: `{"overall": int, "seat_comfort": int, ..., "recommended": bool, "short_review": str}`.
- **Leak check.** A script asserts that no persona prompt contains any real rating value or any review text.
- **Logging and cache.** Every call is appended to `data/derived/model_calls.jsonl` with: timestamp, model and version, parameters, seed, full prompt, raw response, parsed result and review ID. A call that already exists in the log is never re-sent.
- **Key.** `ANTHROPIC_API_KEY` lives only in `.env` (git-ignored).

### 5.6 Sample and call budget — decided
- **Main sample.** **30 airlines, ~3,000 reviews** (~100 per airline), stratified by airline × seat type × traveller type. Seed `20595`.
- **Behaviour subsample.** 1,000 of the 3,000 (seeded) for the richness experiment. The 200 hand-label reviews (100 random + 100 enriched, §5.3) are drawn from these 1,000, topped up from the main sample if needed.
- **Pilot.** 50 reviews to measure parsing, prompt behaviour, local speed and API cost. The full runs start only after the user approves.
- **Row counts.** Every filter prints rows before and after, and the reason (AGENTS.md rule 2).

| Run | Reviews | Conditions | Calls |
|---|---|---|---|
| Main, local model | 3,000 | L2 × {named, anonymised} | 6,000 |
| Richness, local model | 1,000 | L1, L3 × anonymised (L2 reused from the main run) | 2,000 |
| Behaviour extraction, local model | 1,000 (+ up to 100 enriched top-ups) | — | ≤ 1,100 |
| Second model, Haiku 5.5 | 3,000 | L2 × {named, anonymised} | 6,000 |

The local runs take several hours, so they run overnight in the background; the pilot measures the actual time.

### 5.7 Calibration (for the "new product" forecast)
- **Split by airline.** 15 calibration and 15 held-out airlines (seeded), which mimics forecasting airlines the correction has never seen.
- **Correction.** A linear map, real ≈ a + b × synthetic, fitted on the calibration airlines. This is a two-parameter correction, not a machine-learning model.
- **Evaluation.** On the held-out airlines: MAE, bias and ρ.
- [OPEN] Fit the correction overall (recommended, with a per-seat-type version as a robustness check) or per seat type.

---

### 5.8 Data taxonomy (`taxonomy.json`)
One machine-readable file in the project root defines **every category the project uses**: for each variable, a definition, its source (a column in `reviews_clean.csv`, model extraction, the airline table, or a derived rule such as haul), and the allowed values with a one-line meaning each. It is the single source of truth for:
- **Behaviour extraction (§5.3):** the prompt lists the allowed values taken from the file, and the model's answers are validated against it.
- **Hand labels:** `handlabel_200.csv` uses the same values, so κ compares like with like. `codebook.md` gives the human labelling rules (edge cases, examples) for the same values and never adds or renames one.
- **Personas (§5.2, §5.4):** the wording of each trait in the prompt comes from the file, so all prompts describe the same value the same way.
- **UI (§9):** the dropdowns of the new-product simulator come from the file, so only tested values can be entered.

Rules: the taxonomy is written and **frozen before any model labels are seen**. A later change is logged in §14 with the reason and forces a re-run of the extraction. A test in `04_extract_behaviour.py` checks that every value in `reviews_clean.csv`, `behaviour.csv` and the hand labels is in the taxonomy.

## 6. Analysis

| Step | Metric | Hypothesis |
|---|---|---|
| 6.1 Bias | Mean paired difference (synthetic − real) in overall rating; the same for each sub-rating; recommended share | H1 |
| 6.2 Spread | SD ratio (synthetic SD / real SD), overall and within each airline × seat cell; distribution plots | H2 |
| 6.3 Ranking | Spearman ρ between real and synthetic airline means | H4 |
| 6.4 Segment gaps | Real vs. synthetic gap for business vs. economy, full-service vs. low-cost, business vs. leisure traveller; ratio of gaps | H3 |
| 6.5 Named vs. anonymised | Error metrics in the named vs. anonymised condition | H5 |
| 6.6 Persona richness | MAE, bias and SD ratio for L1 vs. L2 (all 1,000) and L2 vs. L3 (trait subset; all 1,000 as secondary); share of reviews with any trait | H6 |
| 6.7 Memorisation check | Accuracy for flights before vs. after each model's training cutoff (enabled by the 2026 Mendeley data) | H5 (extra) |
| 6.8 Calibration | Held-out MAE, bias and ρ after correction | Verdict rule |
| 6.9 Second model | Repeat 6.1–6.5 with Haiku 5.5; explain any differences | Brief requirement |

- **Inference.** Cluster bootstrap by airline, 2,000 resamples, seed `20595`.
- **No causal claims.** This is a measurement-validity study. H6 compares persona designs on the same reviews, which is a controlled comparison of prompts, not a causal claim about passengers (AGENTS.md rule 6).

---

## 7. Verification plan (20% of the grade)

1. **Parsing check.** 30 random rows of `data/derived/reviews_clean.csv` are compared by hand with the raw file.
2. **Leak checks.** An automated assertion confirms no rating or review text appears in any persona prompt; 10 prompts are read by hand; plus the leakage regression in §5.3.
3. **Behaviour labels.** 200 hand labels (100 random + 100 enriched) made before seeing model labels; accuracy and κ per variable and per half. Plus the extracted `itinerary` vs. route-based `is_connecting` on all extracted reviews.
   - **Haul check.** 30 random matched routes: the agent's distance vs. a manual lookup; plus the match rate.
4. **Headline number recomputed without the agent.** The mean paired difference and ρ are recomputed in a spreadsheet from `results/pairs.csv`.
5. **Fresh-session re-run.** A new agent session reruns the analysis from `plan.md` alone; differences are documented.
6. **Second model.** As in §6.9.
7. **Critic pass.** A fresh session audits the scripts line by line; the user decides which criticisms hold.
8. **Traceability.** Every model answer is traceable in `model_calls.jsonl`.
9. **Taxonomy compliance.** Share of extraction answers that were outside `taxonomy.json` on the first try, after the retry, and stored as `invalid`, reported per variable.

Everything found goes into `mistakes.md`: what happened, the cause, how it was caught, and the lesson.

---

## 8. Pipeline (scripts in `src/`, numbered in run order)

| Script | Does | Writes |
|---|---|---|
| `01_load_clean.py` | Load the raw xlsx, deduplicate, recode the verified flag, strip artefacts, parse route/dates, print row counts | `data/derived/reviews_clean.csv` (done) |
| `01a_add_haul.py` | Match route ends to `data/raw/airports.csv`, compute great-circle km and haul class, print match rate | `data/derived/route_haul.csv`, `results/01a_haul_match.csv` |
| `02_describe.py` | First data report: counts, missing values, distributions, date range | `results/data_report.md`, figures |
| `03_sample.py` | Select airlines; main sample; behaviour subsample; stratified hand-label set (random + enriched); calibration/held-out split | `data/derived/sample.csv`, `data/derived/handlabel_200.csv` |
| `04_extract_behaviour.py` | Taxonomy-constrained extraction of pre-flight behaviours (local model, logged, validated against `taxonomy.json`) | `data/derived/behaviour.csv` |
| `05_validate_behaviour.py` | Hand labels vs. model labels (accuracy, κ); leakage regression | `results/behaviour_validation.csv` |
| `06_build_personas.py` | Persona profiles L1/L2/L3 × named/anonymised; prompts; leak check | `data/derived/prompts.jsonl` |
| `07_generate.py` | Cached, logged calls (local model, then Haiku) | `data/derived/model_calls.jsonl`, `data/derived/synthetic.csv` |
| `08_compare.py` | Metrics 6.1–6.7 with bootstrap CIs | `results/metrics.csv`, `results/pairs.csv` |
| `09_calibrate.py` | Calibration and held-out evaluation | `results/calibration.csv` |
| `10_figures.py` | All figures for the write-up and the UI | `results/*.png` |

`taxonomy.json` and `codebook.md` are hand-written (with the agent) before `04`, not generated by a script.

`airline_attributes_draft.csv` is produced by a helper step `03a_airline_attributes_draft.py` once the airline list from `03_sample.py` is known.

New dependencies (added with `uv add` when needed): `ollama`, `anthropic`, `python-dotenv`, `scikit-learn` (only for κ), `streamlit`.

Every number in the write-up names its file in `results/` and the script that produced it (AGENTS.md rule 3).

---

## 9. UI (bonus)

A **Streamlit** app (`src/app.py`). It reads only from `results/` and `data/derived/`, and never recomputes the graded numbers.

1. **Verdict.** Metric cards for bias, spread ratio, ρ and held-out MAE, plus a one-line verdict from the §3 rule.
2. **Validation explorer.** Pick an airline and see real vs. synthetic distributions per seat and traveller type, plus the L1/L2/L3 comparison.
3. **New product simulator.**
   - **Inputs (only validated fields, values from `taxonomy.json`):** business model, alliance, region, route/haul, seat type, aircraft.
   - **Personas:** drawn by conditional bootstrap (§5.2) from comparable real reviewers; optional segment-share sliders; a number-of-personas slider.
   - **Output:** the raw synthetic score, the **calibrated** score with an uncertainty band from the held-out error, a warning on the underestimated spread, and example synthetic reviews labelled as synthetic.
   - Live calls are logged and marked "demo, not part of results".
4. **Method.** Model IDs and versions, the prompt, the persona technique, the sample, the limitations, and a summary of `mistakes.md`.

---

## 10. Analysis choices made so far (AGENTS.md rule 4)

1. Unit = individual review; matched-pair (digital-twin) design.
2. Outcome = overall rating 1–10 (primary); sub-ratings and recommended are secondary.
3. Personas come from the empirical joint distribution (whole real profiles); no invented demographics.
4. Behavioural variables are extracted from text and limited to pre-flight traits, validated with 200 hand labels.
5. Three persona richness levels (L1/L2/L3); two information conditions (named/anonymised).
6. Primary model = local open-source via Ollama, temperature 0.8, fixed seeds; second model = Claude Haiku 5.5.
7. Sample = 30 airlines, ~3,000 reviews; behaviour subsample 1,000; seed 20595.
8. Calibration = linear map, split by airline.
9. Inference = cluster bootstrap by airline, 2,000 resamples.
10. Review text is never sent to a model as persona input; it is used only for the behaviour extraction.
11. Verdict thresholds are fixed before seeing results. [OPEN]
12. All categories are defined in `taxonomy.json`, frozen before model labels are seen; invalid model answers are retried once, then stored as `invalid`.
13. Haul from great-circle distance via OurAirports; unmatched routes stay `unknown`.
14. Hand-label set stratified (100 random + 100 enriched by trigger words); κ threshold applied on the enriched half.
15. `itinerary` extracted only as an accuracy check; personas use `is_connecting`.
16. H6 L2 − L3 tested on the trait subset.

## 11. Known limitations

- Skytrax reviewers self-select; people with strong experiences post more. "Real" means real Skytrax reviewers, not all passengers.
- Few true demographics are available (no age, gender or income), so personas are thin on demographics by design.
- The behavioural traits come from what reviewers chose to mention, and they may carry sentiment (addressed by the leakage test, but not ruled out).
- A real person rates after flying, while the model imagines the flight.
- The models may have read these reviews (addressed by H5 and 6.7, but not ruled out).
- A 7–8B local model is weaker than large hosted models, so the results may not hold for the strongest models. This is partly checked with Haiku.
- The airline attribute table is hand-built and coarse.
- Haul is only known for routes that can be matched to an airport; city names with several airports use the largest one.
- Behaviours are rarely stated in reviews (~13% contain any trigger word), so the trait subset for H6 is small (expected ~100–150 reviews) and the L2-vs-L3 test has limited power. [OPEN] Option: extract behaviours for all 3,000 main-sample reviews (+2,000 extraction calls) to enlarge it.
- The data has no reviewer country (and no names), so personas can't use nationality or home market.
- Reviews per airline are almost all multiples of 10: the scrape took whole pages and stopped somewhere. The rows are not a random sample of each airline's reviews, and older vs. newer reviews may be over-represented differently by airline (see `data/README.md`).

## 12. Timeline

| When | Target |
|---|---|
| Thu 12 Nov | Data in `data/raw/`, `data/README.md`, Ollama installed, `codebook.md`, pilot run, main analysis run twice (step by step, and agent alone), choices list |
| By Mon 16 Nov | 200 hand labels, headline recomputed without the agent, second-model and fresh-session re-runs, `mistakes.md` complete, first draft |
| After | UI, final write-up |

## 13. Open decisions

1. Verdict thresholds (§3).
2. Calibration fitted overall or per seat type (§5.7).
3. κ threshold for keeping behaviour variables (§5.3).
4. Local model temperature (0.8 proposed); Haiku effort level (§5.5), set after the pilot. The model tag is decided (`llama3.1:8b`).

## 14. Decision log

| Date | Decision | By |
|---|---|---|
| 2026-11-10 | Idea 12 (synthetic customers) with Skytrax airline data | User |
| 2026-11-10 | Dataset: Mendeley Skytrax (~64k reviews) | User |
| 2026-11-10 | Sample: 30 airlines, ~3,000 reviews | User |
| 2026-11-10 | Airline attributes: agent drafts, user verifies and places in `data/raw/` | User |
| 2026-11-11 | Professor approves the approach; asks for an explicit persona technique; prefers an open-source model, Haiku allowed | Professor |
| 2026-11-12 | Primary model local open-source (Ollama), Haiku 5.5 second; joint-distribution personas; behaviour extraction; L1/L2/L3 experiment | User |
| 2026-11-12 | Dataset verified (CC BY 4.0, all key columns present, Kaggle fallback not needed); cleaning rules C1–C8 in `data/README.md`; two limitations added to §11 | User |
| 2026-11-12 | Local model: `llama3.1:8b` only (Qwen 3.5 not downloaded) | User |
| 2026-11-12 | Add `taxonomy.json` as the single source of categories (extraction, hand labels, prompts, UI), following the professor's in-class suggestion | User |
| 2026-11-12 | Haul via OurAirports (user downloads to `data/raw/`); `itinerary` becomes an extractor accuracy check; hand labels stratified 100 random + 100 enriched; H6 L2 − L3 on the trait subset. Reason: keyword scan showed behaviours are rare | User |
