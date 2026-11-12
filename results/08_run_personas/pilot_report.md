# Pilot: 50 random L2 personas

Made by `src/08_run_personas.py --pilot 50` (llama3.1:8b, temperature 0.8, seed = raw_row).
This is a check of the pipeline, **not a result**: 50 reviews are too few for any conclusion.

- **Valid answers:** 50 of 50.
- **Speed:** 11.2 s per call on average (while the behaviour extraction was running at the same time).
- **Overall rating, synthetic vs. real (same 50 passengers):**
  - mean 6.38 vs. 4.60
  - SD 1.46 vs. 3.52
  - distinct values used: 6 vs. 9
- **Recommend:** 36% synthetic vs. 40% real.

| Rating | Synthetic | Real |
|---|---|---|
| 1 | 0 | 15 |
| 2 | 0 | 6 |
| 3 | 0 | 5 |
| 4 | 7 | 1 |
| 5 | 4 | 5 |
| 6 | 19 | 3 |
| 7 | 7 | 0 |
| 8 | 9 | 2 |
| 9 | 4 | 5 |
| 10 | 0 | 8 |

## Five example answers

- real 1, synthetic 6: "Tight seating and limited legroom made the long-haul flight uncomfortable for my family."
- real 1, synthetic 8: "The crew's attentiveness and kindness, especially towards my young children, really made a big difference during the long journey."
- real 3, synthetic 6: "The lack of in-flight entertainment on the Mumbai to Rajkot leg was frustrating."
- real 10, synthetic 6: "The cabin was too cold and the blanket provided was insufficient for the duration of the flight."
- real 5, synthetic 8: "The exceptional service provided by the flight attendants made the long-haul flight enjoyable."
