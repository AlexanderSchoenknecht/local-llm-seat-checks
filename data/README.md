# Scores behind the reports

`muse-glimmer-1.5-30b.csv`: scores for Muse Glimmer 1.5 30B and Qwen4 35B-A3B. One line per FRAMES question, work case, workshop and town
game. The last-meal, judging and assistant tests have totals only. FRAMES questions carry their row number in the public dataset, counted
from 0; answers that did not match word for word were graded by Claude. My own work cases are numbered, because their content is private.

Added with the update of 28 December 2026, all in the same file:

- **BrowseComp-Plus sample:** 20 questions, two runs, and the same questions without tools. The questions are numbered only, to keep the
  benchmark out of training data. Answers without an exact match were graded by Claude.
- **Workshop:** Glimmer at high effort, Qwen3.8-Flash-Next at low effort, and the notebook runs.
- **Judging, harder test:** one line per decision, with the row number of the FRAMES question. "Wrong first" means that the wrong answer was shown first.
- **Main assistant, compared:** 62 single questions and 20 conversations, two runs each, numbered because their content is private. `result` is
  the script's score. The last column says where reading the answer changed it, or which cases the count after reading leaves out.

Added with the correction of 29 December 2026: two lines `main assistant, speed` with averages from the server log.

`qwen4-35b-a3b.csv`: every Qwen4 line of the file above, plus:

- **Town, first version (nobody dies):** 12 games at low and the same 12 at high effort, one line per game. Deals are counted once per game, also when the model
  plays both residents; the report counts them per resident.
- **BrowseComp-Plus sample,** added 30 December 2026: 20 questions, one run, numbered as in the Glimmer file.
- **Output schema, brace repair, debt check, judging with look-ups:** totals only.

`qwen3.8-flash-next.csv`: the scores behind the Qwen3.8-Flash-Next report.

- **Judging, workshop, town:** one line per decision or game. "With reminder (never triggered)" are the 8 extra shops.
- **December tests:** Flash-Next and Qwen4 working alone, one line per question. My own tasks and the BrowseComp-Plus questions are numbered only. FRAMES and
  everyday tasks have one line per run, from the [team tests](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams/tree/main/data).
- **FRAMES sample,** added 31 December 2026: 150 questions at low and at xhigh effort, one line per question, with its row number in the public dataset. Answers
  that did not match word for word were graded by Claude.
- **Speed, engine log:** medians from 31,196 calls served by Strata between 28 October and 29 December 2026.
