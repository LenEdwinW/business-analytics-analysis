# codebook.md: how to label pre-flight behaviours in a review

**Version 0.1-draft (2026-11-12). Not frozen.** It is frozen together with `taxonomy.json` before any model label is seen (plan.md §5.8).

This codebook is for the **6 extracted variables** in `taxonomy.json`. It's used for two jobs:
1. the **200 hand labels** (you, before seeing any model label), and
2. the **instructions in the extraction prompt** (the model gets the same rules).

The codes below are copied from `taxonomy.json`. If the two ever disagree, `taxonomy.json` wins and this file is corrected.

---

## 1. General rules (apply to every variable)

| # | Rule |
|---|---|
| G1 | **Explicit only.** Code a value only if the reviewer *says* it. Never infer from tone, writing style, seat class, or the airline. If you have to guess, it's `not_mentioned`. |
| G2 | **Before the flight only.** Code what was true *before* this trip: habits, membership, earlier trips, who they travel with, how they booked. **Never code anything about how the flight went** (delays, staff, food, comfort, bags, compensation). That's the outcome we compare against. |
| G3 | **The reviewer, not others.** "Gold members boarded first" is about other people → not coded. "I'm a Gold member" → coded. A travel companion counts only for `travel_party`. |
| G4 | **This trip.** For `itinerary`, `travel_party` and `fare_or_price_focus`, code the trip being reviewed, not other trips they mention. |
| G5 | **One code per variable.** If several fit, use the rule given for that variable (e.g. the precedence for `travel_party`). |
| G6 | **When torn between two codes, choose `not_mentioned`.** A missed trait costs little. A wrong trait puts false information into the persona. |
| G7 | **Header counts.** Read the review title (`review_header`) together with the text. |

---

## 2. Variables

### 2.1 `flying_frequency`: how often they fly in general

| Code | Use when the reviewer says… |
|---|---|
| `first_time_flyer` | this was their first flight ever, or they hardly ever fly |
| `occasional` | they fly a few times a year or less ("our yearly holiday", "I don't fly much") |
| `frequent` | they fly often: monthly or more, "frequent flyer", "I fly 50+ times a year", "I commute weekly", "as someone who flies a lot" |
| `not_mentioned` | nothing about how often they fly |

- **Not** `first_time_flyer`: "the first flight, from Columbia to Charlotte, was filthy". That's the first *leg* of the trip.
- **Not** `first_time_flyer`: "my first flight on an A380" or "my first time with Asiana". That's about an aircraft or airline (→ `airline_familiarity`).
- "I have flown many airlines" or "travelled extensively" → `frequent` only if it clearly means they fly often now. If unclear, `not_mentioned` (G6).
- Holding elite status suggests frequent flying, but code `frequent` only if frequency itself is stated (G1).

### 2.2 `loyalty_status`: their own frequent-flyer membership

| Code | Use when the reviewer says… |
|---|---|
| `member_with_status` | they hold an elite tier, in any programme: Gold, Silver, Platinum, Diamond, Executive Platinum, 1K, Elite, "status holder" |
| `member` | they are a programme member, or earn/use miles or points, with no tier named |
| `not_mentioned` | nothing about their own membership |

- **Not coded:** "the announcement said business class and gold members first". That's about other passengers (G3).
- **Not coded:** "Gold Coast to Narita". That's a place.
- **Not coded:** "they offered frequent flyer points as compensation". It happened after the flight and is part of the outcome (G2). If the same review shows they were a member before, code `member`.
- **Not coded:** "the journey is under 900 miles". That's a distance.
- "I'm a gold Flying Blue member" → `member_with_status`, even on a different airline.

### 2.3 `airline_familiarity`: had they flown this airline before?

| Code | Use when the reviewer says… |
|---|---|
| `first_time_on_airline` | "first time with / flying [this airline]" |
| `repeat_customer` | they have flown this airline before: "we used to love KLM", "I always fly them", "my third trip with them", "as usual", "compared to last year's flight with them" |
| `not_mentioned` | nothing about earlier trips with this airline |

- "First time flying with United **and the last**" → `first_time_on_airline`. The "and the last" part is outcome and ignored (G2).
- "First time in their new business class" (but they've flown the airline before) → `repeat_customer`.
- Comparisons with *other* airlines ("better than Etihad") don't count.

### 2.4 `itinerary`: direct or connecting (this trip)

| Code | Use when the text describes… |
|---|---|
| `direct` | a single non-stop flight to the destination |
| `connecting` | a connection, layover or transfer to another flight on the same journey |
| `not_mentioned` | the text doesn't say |

- A return trip of two direct flights → `direct`.
- A missed or rebooked connection still means the trip was planned as `connecting`.
- A technical stop with the same plane → `connecting`.
- Only a route name ("London to Doha"), with no word on stops → `not_mentioned`.
- *Note:* this variable is also in the data (`is_connecting`, from the route). It's used **only as an accuracy check** of the extractor, never as a persona trait (decided 2026-11-12, plan.md §5.3). Label it anyway: your labels check the check.

### 2.5 `travel_party`: who they travelled with (this trip)

| Code | Use when the reviewer says they travelled… |
|---|---|
| `with_children` | with a child, baby or toddler (roughly under 16) |
| `with_elderly_or_reduced_mobility` | with an elderly person or someone needing assistance (wheelchair, reduced mobility), or they themselves needed assistance |
| `adults_only` | alone, or with partner, friends or colleagues, and no child or person needing assistance |
| `not_mentioned` | the party isn't described |

- **Precedence (G5):** `with_children` > `with_elderly_or_reduced_mobility` > `adults_only`. "My wife, my 2- and 3-year-old and my mother" → `with_children`.
- "We" alone, without saying who → `not_mentioned`.
- "I" throughout, with no companion mentioned → `not_mentioned`. Silence isn't proof they flew alone (G1). Code `adults_only` for a solo traveller only if they say "I travelled alone" or "solo".
- "Staff ignored priority boarding for families" (about others) → not coded (G3).
- Don't copy `type_of_traveller`: a "family_leisure" review can be adults only.

### 2.6 `fare_or_price_focus`: how or why they booked (this trip)

| Code | Use when the reviewer says… |
|---|---|
| `budget_focused` | they chose it mainly because it was cheapest, or bought a basic or lowest fare ("booked the cheapest option", "basic economy", "it was half the price of the others") |
| `premium` | they paid extra: a higher fare class, a paid upgrade, a paid seat or extra-legroom seat |
| `award_ticket` | the ticket or upgrade was paid with miles or points |
| `not_mentioned` | nothing about how or why they booked |

- **Not coded:** "they gave us cheap earplugs". That describes the flight (G2).
- **Not coded:** "not worth the money" or "good value". That's a judgement of the flight, which is the outcome (`value_for_money` is a rating).
- **Not coded:** "even as a budget carrier I expected more". That describes the airline type, not their reason for booking. If they *also* say they picked it for the price → `budget_focused`.
- **Not coded:** a free operational upgrade at the gate. It happened during the trip and wasn't paid for.
- "Would only use them again if on a very tight budget" → not coded. It's about the future, not this booking.
- Paid with miles *and* paid extra cash for a seat → `award_ticket` (the main payment).

---

## 3. Hand-labelling procedure (for the 200 reviews)

1. `03_sample.py` writes `data/derived/handlabel_200.csv`: 100 random reviews and 100 "enriched" reviews that contain a trigger word from `taxonomy.json`, shuffled together. It shows `raw_row`, `review_header`, `review_text` and one empty column per variable, and nothing else: no airline rating, no model output. You don't see which half a review is in, so label every review the same way. A trigger word is **not** a label: most hits don't count (G1, G3).
2. Label **all 200 before opening any model output**. The model labels are written to a separate file you don't open until you're done.
3. Use only the codes from `taxonomy.json`. Leave nothing empty: use `not_mentioned`.
4. Add a short note in a `note` column when a case was hard. Hard cases are where codebook rules get improved, and the improvement is logged in plan.md §14.
5. Time yourself. Report the minutes per review in the write-up.

## 4. How agreement is measured

For each variable: accuracy and Cohen's κ between your labels and the model's labels (`05_validate_behaviour.py`). This is reported **separately for the random half** (accuracy under real conditions) and **the enriched half** (enough real cases for a stable κ). A variable with κ < 0.6 on the enriched half is dropped from persona level L3 ([OPEN] threshold, plan.md §13).

**Why the two halves:** a keyword scan found that behaviours are mentioned in only ~1–6% of reviews (~13% contain any trigger word). A purely random 200 would contain too few real cases for a stable κ (decided 2026-11-12, plan.md §5.3).
