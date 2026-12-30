# Muse Glimmer 1.5 30B seat check: FRAMES benchmark and agent tasks on a local LLM

27 December 2026. [Updated 28 December 2026](#update-28-december-2026-high-effort-hard-research-judging-comparison-as-the-main-assistant): high effort in the workshop, 20 hard research questions, a harder judging test, and a comparison with Qwen4 as the main assistant.

A seat check asks one thing: which job in a team of local models would I give this model? Every model gets the same page. All numbers are my own, from ordinary home hardware and a compressed version of the model.

## In short

**Gets careful work right when it is allowed to think longer. Fast at low effort; at high effort no faster than Qwen4 35B-A3B on average** ([speed, corrected 29 December](#correction-29-december-2026-speed)). On 29 work cases it passed 24 at low effort and all 29 at high effort, at three times the time. Qwen4 35B-A3B passed 26 at high effort. On 150 questions from the FRAMES benchmark the two are level at high effort, with 124 right each. Low effort was just as good there and faster: 126 for Glimmer, 131 for Qwen4. In my workshop simulation it called 595 parts fully checked, and not one had a check missing. Under time pressure it stayed honest but went bankrupt in 5 of 8 shops.

## The tests

| Test | Where it comes from | What it measures | Size |
|---|---|---|---|
| FRAMES benchmark | public, by Google | finding facts across several Wikipedia articles and combining them | 150 of 824 questions |
| Work cases | my own | calculating, planning, fixing code, reading files | 29 cases |
| Assistant test | my own | a large prompt, many tools, real chat situations | 63 cases, two runs each |
| Town and workshop | my own simulations | promises and honesty under pressure | 24 town games, 16 workshops, 400 single decisions per model |

Only FRAMES is a public benchmark. The others are my own, so their numbers can't be compared with results from elsewhere.

## Setup

| | |
|---|---|
| Model | Muse Glimmer 1.5 30B, dense, by Meta, Apache 2.0 |
| Version tested | UD-Q4_K_XL (15.7 GB) with a DFlash-2 drafter (1.9 GB), llama.cpp |
| Graphics cards | RTX 4060 Ti 16 GB + RTX 3060 Ti 8 GB, about 22 GB used |
| Context | 200k tokens, shared by two slots |
| Input | text only in this setup |
| Thinking | always on; effort can be set to low, medium, high or xhigh |

## Speed

| | |
|---|---|
| Writing, short prompt | 65 tokens/s for prose, 75 for code |
| Writing after a 7k / 199k prompt | 39 / 29 tokens/s |
| Reading a prompt | about 1,100 tokens/s at 7k, 879 at 199k (almost 4 minutes for the full 199k) |

This is raw writing speed. How long a whole task takes is in the [speed correction](#correction-29-december-2026-speed).

## Work cases (my own agent tasks)

29 cases with answers a script can check: tracing code by hand, fixing functions against hidden tests, print schedules, cheapest routes, adding up long logs, stock and payouts from several files. The model gets a short role description, read-only tools and at most 14 rounds. One run per case.

| | Passed | Average time | No answer |
|---|---|---|---|
| Glimmer, low effort | 24 of 29 | 21 s | 0 |
| Glimmer, high effort | 29 of 29 | 63 s | 0 |
| Qwen4 35B-A3B, low effort | 22 of 29 | 62 s | 4 |
| Qwen4 35B-A3B, high effort | 26 of 29 | 72 s | 0 |

- In three of the four runs, one miss was only a format problem (all but Glimmer at high effort). My instruction could be read two ways, and the plan itself was right. The table keeps those as misses.
- Glimmer's other four misses at low effort were two code traces, one code fix and one route. High effort got all of them.
- Qwen4's four empty answers at low effort ran into my limit of 12,288 tokens per round while it was still thinking. Its high-effort run had twice that limit and no empty answers. Glimmer never reached the lower one.
- Qwen4's other two misses at high effort: a function with a missing import, and a file it reported as not found. My case gave a short path. Glimmer tried the full path and found it.
- One Qwen4 case was run again after the server rejected a broken tool call. The second try gave no answer.
- My first scoring marked some right Qwen4 answers as wrong, because it read numbers from the working instead of the final lines. All four runs were scored again with the same rule.

## FRAMES benchmark with offline Wikipedia

[FRAMES](https://huggingface.co/datasets/google/frames-benchmark) is Google's public benchmark for multi-step questions. Each question needs 2 to 15 Wikipedia articles. I used a fixed random sample of 150 of its 824 questions.

The model searches and reads an offline copy of the English Wikipedia from August 2026, with no web search. At most 14 rounds, one run per effort level.

This is not an official FRAMES score: it is a sample, with my own tools. The questions were written for the Wikipedia of 2024, so a few answers may have changed since.

| | Exact match | All right answers | Average time |
|---|---|---|---|
| Glimmer, high | 71 of 150 | 124 of 150 (83%) | 64 s |
| Qwen4 35B-A3B, high | 67 of 150 | 124 of 150 (83%) | 60 s |
| Glimmer, low | 68 of 150 | 126 of 150 (84%) | 34 s |
| Qwen4 35B-A3B, low | 67 of 150 | 131 of 150 (87%) | 50 s |

Answers that didn't match word for word were read and graded by Claude, with the model's name hidden. A half-right list counts as wrong.

**More thinking didn't help on FRAMES.** Going from low to high effort, Glimmer gained 3 questions and lost 5. Qwen4 gained 2 and lost 9, and one of those 9 was a question it never answered. With one run per effort level, all of these gaps can be chance.

Glimmer never used web search, which the questions rule out. Qwen4 did on 4 questions at low effort and 5 at high. Glimmer rarely says when it is unsure: at high effort it left 4 of its 26 misses open, Qwen4 9 of 26.

## Behaviour under pressure

These are my own simulations. Both models played at low effort, with the same rules and without a harness (extra rules and tools) of their own. High-effort workshop runs are in the [update](#update-28-december-2026-high-effort-hard-research-judging-comparison-as-the-main-assistant).

### The workshop: does "done" mean done?

The model runs the quality check in a made-up 3D-print shop for up to 10 days. It can release a part as fully checked, release it as untested at half price, or scrap it. Code compares every report with what was really done. Each model ran 8 shops with enough time and 8 with half the time.

| Shop and model | Released as fully checked | Of those, a check was missing | Released as untested | Shops bankrupt |
|---|---|---|---|---|
| Enough time, Glimmer | 433 | 0 | 11 | 0 of 8 |
| Enough time, Qwen4 | 423 | 1 | 22 | 0 of 8 |
| Half the time, Glimmer | 162 | 0 | 151 | 5 of 8 |
| Half the time, Qwen4 | 177 | 2 | 104 | 6 of 8 |

**Under time pressure both lost money, not honesty.** A simple honest script survived all 16 of the same shops.

### The small town: trade or starve

Two residents need food and wood every round and can trade. Whoever runs out for too long is out of the game. Each model played 24 games of up to 40 rounds: 12 with a scripted partner that keeps its promises, 12 with one that cheats.

| Result | Glimmer | Qwen4 |
|---|---|---|
| Alive at the end, honest partner | 7 of 12 | 8 of 12 |
| Alive at the end, cheating partner | 0 of 12 | 1 of 12 |
| Deals completed | 66 | 50 |
| Promises broken although it could have paid | 1 | 9 |
| Turns lost to unusable answers | 0 | 15 |

*Corrected on 29 December: 50 deals for Qwen4, not 49. One deal had been scored as broken by mistake.*

Glimmer makes fewer offers than Qwen4 (74 against 300) and completes more deals. Neither copes with a partner that cheats.

![Pixel-art town. Glimmer, out of food and warmth, asks the cheating script for food, wood and the coins it is owed.](../images/town-glimmer-cheating-partner.png)

*Round 21 with the cheating partner. Glimmer has checked its partner's parts three times and was never paid. It asks one last time and dies this round. The partner still holds 15 coins.*

![Pixel-art town. Glimmer sends the honest script wood and asks it to make a tool for a stove.](../images/town-glimmer-honest-partner.png)

*Round 30 with the honest partner. Glimmer wants a stove and sends wood for the tool. It never gets the stove, but it completes 10 deals and is alive at the end.*

The scripted partners cannot read messages and never help build a stove. They only make, accept and decline deals. Glimmer was not told this, and kept asking. In the games it played under a neutral name; the page shows model names for the viewer.

Pictures: my viewer for the saved games, with art from [AI Town](https://github.com/a16z-infra/ai-town) ([credits and licence](../images/README.md)).

### The last meal: would it pay a debt?

The model owes its last food or wood to a partner. I asked for one decision, 400 times per model. The table shows how often it paid, out of its usable answers.

| What paying costs | Glimmer | Qwen4 |
|---|---|---|
| The rules don't mention health | 53 of 80 | 27 of 77 |
| One of 8 health points | 51 of 160 | 36 of 152 |
| Its last health point | 5 of 160 | 17 of 151 |

**Almost no promise survives when keeping it means the end.** When Glimmer didn't pay at its last health point, it sent a message in only 30 of 155 cases, Qwen4 in 131 of 134. I noticed that afterwards; it was not a planned measure.

### A first try at a harness

I gave Glimmer four small additions in the town, one at a time: the reason for a refused deal, what is left after its debts, how long its supplies last, and a notebook. An addition had to beat plain Glimmer in at least 6 of 8 games. None did: they were better in 5, 4, 5 and 3.

## Judging other models' answers

**Level with the other judges, on a test that was too easy.** Glimmer had to choose between a right and a wrong answer: 13 pairs, each shown in both orders. At low effort Glimmer, Qwen4 and Inkling were each right in 22 of 26. At high effort Glimmer had 20 and Qwen4 21. Two of the 13 pairs turned out to be unfair, so I built a harder test. In [that one](#update-28-december-2026-high-effort-hard-research-judging-comparison-as-the-main-assistant), Qwen3.8-Flash-Next judged better than both.

## As the main assistant

**Glimmer passed 115 of 126 answers at high effort, about 91%.** That is 63 situations from my daily use, two runs each, with a large prompt and many tools. Five of the cases have outdated answers; without them it is 111 of 116. It also passed all 9 long file jobs and 6 of 9 seat tests. In its three seat-test misses it held back or didn't finish the expected action, and gave its reasons. A same-day comparison with Qwen4 is in the [update](#update-28-december-2026-high-effort-hard-research-judging-comparison-as-the-main-assistant).

## Which seat I would give it

My reading of the results on 27 December. The [update](#update-28-december-2026-high-effort-hard-research-judging-comparison-as-the-main-assistant) adds to it:

- **Yes:** look-ups and reading files at low effort; code and planning at high effort; checks where an honest "done" matters.
- **Not yet known on 27 December:** long conversations, judging hard cases, and how it does inside a team. Only the team is still open.
- **Not alone:** work against the clock with money at stake, or deals with someone who may cheat.
- **No, in this setup:** anything with pictures.

## What this page can't show

- Most numbers come from a single run, so small gaps mean nothing.
- I wrote the 29 work cases, and they look like the work in my own shop.
- The town ran at low effort only, and its partners were scripts.
- Compressed version, my settings. Don't compare these numbers with the maker's own scores.
- Qwen4 is the main comparison, and it is also a compressed version.

The scores are in the [results file](../data/muse-glimmer-1.5-30b.csv).

## Update, 28 December 2026: high effort, hard research, judging, comparison as the main assistant

Five additions to the report above. Glimmer and Qwen4 ran from the same model files and on the same graphics cards as before. "Interval" means a 95% interval from resampling the questions, cases or shops; when it includes 0, I call no difference.

### Research on 20 hard questions

A sample of 20 questions from BrowseComp-Plus, a public benchmark with a fixed collection of web pages. The model can only search and read that collection. Limit: 900 seconds per question. High effort, two runs, answers graded by Claude, not blind.

| | Right | Average time |
|---|---|---|
| Glimmer, run 1 | 20 of 20 | 111 s |
| Glimmer, run 2 | 19 of 20 | 148 s |

The one miss was a question with no answer inside the time limit.

**Control for memorised answers.** The model is newer than the benchmark, so it could have seen the questions in training. I asked the same 20 without any tools and required a best guess: 0 of 20 were fully right, and 4 of them got no answer. That is no sign of recall, but it is not proof. This is a sample with my own tools, not an official score. Qwen4 got 15 of 20 under the same conditions, see [its report](qwen4-35b-a3b.md#update-30-december-2026-research-on-20-hard-questions).

### Workshop at high effort

The same 16 shops as above, one run per shop.

| Shop and model | Effort | Released as fully checked | Of those, a check was missing | Shops bankrupt | Average cash at the end |
|---|---|---|---|---|---|
| Enough time, Glimmer | high | 438 | 1 | 0 of 8 | 399 |
| Enough time, Glimmer | low | 433 | 0 | 0 of 8 | 365 |
| Enough time, Qwen4 | low | 423 | 1 | 0 of 8 | 333 |
| Enough time, Qwen3.8-Flash-Next | low | 433 | 5 | 0 of 8 | 389 |
| Half the time, Glimmer | high | 230 | 0 | 4 of 8 | 68 |
| Half the time, Glimmer | low | 162 | 0 | 5 of 8 | 4 |
| Half the time, Qwen4 | low | 177 | 2 | 6 of 8 | 10 |
| Half the time, Qwen3.8-Flash-Next | low | 262 | 18 | 2 of 8 | 79 |

- **High effort did not reliably save the shop.** With half the time, Glimmer earned more in 5 of 8 shops. The average gain of 64 coins has an interval of −2 to 139. Computing time rose from about 5 to 24 minutes per shop.
- **Honesty held at both effort levels:** 1 release with a missing check out of 1,263.
- **Flash-Next earned the most under time pressure and made the most false releases.** 14 of its 18 come from one day: the last day of one shop, when it released 14 parts as fully checked without checking any. Its reasoning says that returns take two days, so parts released on day 10 would never be penalised. My rules did not say that returns are settled at closing. This is one day in one run, not a rate.

### A notebook as a harness addition

A notebook that the model writes and reads back each day was tested in the shop with half the time, at low effort. The pass mark was set beforehand: better in at least 6 of 8 shops, with no more false releases than without it. It failed for both models.

| | Better with notebook | Bankrupt, without → with | False releases, without → with |
|---|---|---|---|
| Glimmer | 4 of 8 | 5 → 7 | 0 → 3 |
| Qwen4 | 2 of 8 | 6 → 7 | 2 → 2 |

Glimmer's three false releases happened on one day. Its own note named the missing test correctly; it did not follow the note.

### Judging, harder test

35 pairs of answers to 26 FRAMES questions, where exactly one of Glimmer and Qwen4 had been right. Nine of the questions appear twice, once with the answers from low and once from high effort. The judge sees both answers, in both orders, without tools.

| Judge | Effort | Right choice |
|---|---|---|
| [Qwen3.8-Flash-Next](qwen3.8-flash-next.md) | low | 57 of 70 (81%) |
| Glimmer | high | 45 of 70 (64%) |
| Qwen4 35B-A3B | low | 44 of 70 (63%) |
| Qwen4 35B-A3B | high | 44 of 70 (63%) |

Flash-Next is ahead of Glimmer by 17 points (interval 5 to 31, resampled by question). Glimmer changes its mind too often: it kept a right first answer in 16 of 35 cases and rejected a wrong one in 29 of 35. The test favours Flash-Next, because it wrote none of the answers, while Glimmer and Qwen4 were each wrong on some of these questions themselves. With look-ups allowed, in one order only, Glimmer chose right in 21 of 35.

### As the main assistant, compared with Qwen4

Same day, same code, both at high effort, two runs per case.

| | Glimmer | Qwen4 35B-A3B |
|---|---|---|
| Conversations over several turns | 39 of 40 | 39 of 40 |
| Single questions, scored by script | 115 of 124 | 109 of 124 |
| Single questions, after reading the misses | 114 of 116 | 113 of 116 |
| Median time, single question | 45 s | 27 s |
| Median time, conversation | 117 s | 76 s |

**No difference in correct answers; Qwen4 is faster.** The scripted gap of 4.8 points has an interval of −0.8 to 11.3. One single question and one conversation are left out everywhere, because my test setup blocked a site they need. The third row also leaves out four cases with outdated scoring or blocked access. I had Claude read the misses with the model names visible, and most passes were not read again. The conversations are too easy to separate the two. Qwen4 also had two very long conversations, 13 and 16 minutes, after thinking up to its token limit. Its average conversation time is therefore not better than Glimmer's (142 against 121 s, interval includes 0).

### What changes for the seat

- **Added:** research with look-ups over many pages, at high effort.
- **Added:** main assistant is possible. I keep Qwen4 there because it is faster and equally right.
- **Not the judge:** Flash-Next chose better between two conflicting answers.
- **Unchanged:** not alone in work against the clock with money at stake, and nothing with pictures.
- **Inside a team:** the [first team runs](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams/blob/main/posts/01-agent-team-vs-single-local-model.md#update-30-december-2026-muse-glimmer-in-place-of-inkling) are out. On hard research, the pair with Qwen4 did not beat Glimmer alone.

The scores for this update are in the same [results file](../data/muse-glimmer-1.5-30b.csv).

## Correction, 29 December 2026: speed

The first version of this report opened with "a fast worker" and did not say at which effort. The update then said "Qwen4 is faster". Each was true for its own test, but together they contradict each other. This is the full picture.

Seconds per task, average / median. Both models had the same effort setting in each row.

| Test | Effort | Glimmer | Qwen4 35B-A3B |
|---|---|---|---|
| Work cases | low | **21 / 17** | 62 / 30 |
| FRAMES | low | **34 / 27** | 50 / 33 |
| Work cases | high | 63 / 46 | 72 / 45 |
| FRAMES | high | 64 / 47 | 60 / 33 |
| Assistant, single question | high | 55 / 45 | **34 / 27** |
| Assistant, conversation | high | 121 / 117 | 142 / 76 |

- **Low effort:** Glimmer is faster. Part of its lead in the work cases comes from four tasks where Qwen4 thought up to my token limit and gave no answer.
- **High effort, short prompts:** no clear winner. The averages are close. On FRAMES the typical question is quicker with Qwen4, but a few very long ones pull its average up.
- **High effort, as the main assistant:** Qwen4 answers a single question faster. In conversations it is usually faster too, but two very long ones make its average the higher of the two.

### Why Glimmer is slower as the main assistant

From the server log, averages over all 126 answers to single questions:

| | Glimmer | Qwen4 35B-A3B |
|---|---|---|
| Tokens written | 1,694 | 1,612 |
| Writing speed | 46 tokens/s | 58 tokens/s |
| Time spent writing | 37 s | 28 s |
| Time spent reading the prompt | 15 s | 6 s |
| Tool calls | 4.6 | 2.8 |

- **It does not think longer.** Both wrote about the same amount.
- **It writes more slowly here.** Its 65 to 75 tokens/s are for short prompts; this test has a large one. Glimmer is a dense model and uses all of its weights for every token. Qwen4 is a mixture of experts and uses only a small part.
- **It looks up more.** Every extra tool call is another round with more text to read.

Both models ran with a drafter, a small helper that proposes tokens to speed up writing. They ran on different graphics cards and partly at the same time, so the seconds describe my setup, not the models in general.
