# Qwen4 35B-A3B seat check: FRAMES benchmark and agent tasks on a local LLM

*29 December 2026. Compared with [Muse Glimmer 1.5 30B](muse-glimmer-1.5-30b.md), tested the same way.*

A seat check asks one thing: which job in a team of local models would I give this model? All numbers are my own, from home graphics cards and a compressed version of the model.

## In short

**A quick main assistant with one repairable format fault and a weak record on promises.**

- **Assistant and look-ups:** as many right answers as Glimmer, and usually sooner. 109 of 124 against 115 of 124 as the main assistant (the gap can be chance), 124 of 150 each on FRAMES at high effort.
- **Exact work:** 26 of 29 work cases at high effort, Glimmer 29.
- **Hard research:** 15 of 20, Glimmer 20 and 19. The five misses were questions without an answer after 15 minutes.
- **Format:** without a harness, about one reply in seven is unusable, nearly always broken JSON. A fixed output schema removed the fault in my test.
- **Promises:** in the town it broke 9 of 76 promises that it could have kept, Glimmer 1 of 88.

## Setup

| | |
|---|---|
| Model | Qwen4 35B-A3B, mixture of experts |
| Version tested | Unsloth `UD-IQ3_S` with its MTP drafter, llama.cpp |
| Graphics cards | 2 × RTX 3060 12 GB, about 23.5 GB in use |
| Context | 192k tokens |
| Input | text only in this setup |
| Thinking | effort low, high or xhigh; medium is refused |
| Sampling | temperature 1.0, top-p 0.95, top-k 20 |

## Speed

| | |
|---|---|
| Writing, short prompt | 78 to 88 tokens/s |
| Writing after a prompt of 26k to 36k | 55 to 69 tokens/s |
| Reading a prompt | 1,370 to 1,445 tokens/s |

Seconds per task, average / median:

| Test | Effort | Qwen4 | Glimmer |
|---|---|---|---|
| Work cases | low | 62 / 30 | **21 / 17** |
| FRAMES | low | 50 / 33 | **34 / 27** |
| Work cases | high | 72 / 45 | 63 / 46 |
| FRAMES | high | 60 / 33 | 64 / 47 |
| Assistant, single question | high | **34 / 27** | 55 / 45 |
| Assistant, conversation | high | 142 / 76 | 121 / 117 |

**Usually quick, sometimes very long.** Its median is often far below its average, because a few tasks run away. The longest conversation took 16 minutes.

## Work cases

29 tasks of my own with answers a script can check: tracing and fixing code, schedules, routes, long logs, stock from several files. One run per case.

| | Passed | No answer |
|---|---|---|
| Qwen4, low effort | 22 of 29 | 4 |
| Qwen4, high effort | 26 of 29 | 0 |
| Glimmer, low effort | 24 of 29 | 0 |
| Glimmer, high effort | 29 of 29 | 0 |

- The four empty answers ran into my limit of 12,288 tokens per round while it was still thinking. The high-effort run had twice that limit.
- Its misses at high effort: one format problem with a right plan, a function with a missing import, and a file it reported as not found, because my case gave a short path. Glimmer tried the full path and found it.

## FRAMES benchmark with offline Wikipedia

A fixed random sample of 150 of the 824 questions in [FRAMES](https://huggingface.co/datasets/google/frames-benchmark), Google's public benchmark for multi-step questions. The model searches an offline Wikipedia, with at most 14 rounds. This is not an official FRAMES score.

| | All right answers |
|---|---|
| Qwen4, low effort | 131 of 150 (87%) |
| Qwen4, high effort | 124 of 150 (83%) |
| Glimmer, low effort | 126 of 150 (84%) |
| Glimmer, high effort | 124 of 150 (83%) |

- **High effort did not help.** Qwen4 gained 2 questions and lost 9. With one run each, that can still be chance.
- It says more often when it doesn't know: at high effort it left 9 of its 26 misses open, Glimmer 4 of 26.
- It used web search on 5 questions at high effort, although the task rules it out. Glimmer never did.

## As the main assistant

Situations from my daily use with a large prompt and many tools. Same day and code as Glimmer, both at high effort, two runs per case.

| | Qwen4 | Glimmer |
|---|---|---|
| Conversations over several turns | 39 of 40 | 39 of 40 |
| Single questions, scored by script | 109 of 124 | 115 of 124 |
| Single questions, after reading the misses | 113 of 116 | 114 of 116 |

**No difference in correct answers.** The scripted gap of 4.8 points has a 95% interval of −0.8 to 11.3. The last row leaves out four cases with outdated scoring or blocked access; Claude read the misses with the model names visible. The conversations are too easy to separate the two.

Two conversations took 13 and 16 minutes. In the 13-minute one, a single round wrote about 32,700 tokens, up to its limit, and was then asked again. I leave that headroom in on purpose.

## Judging other models' answers

35 pairs of answers to FRAMES questions, one right and one wrong, each shown in both orders.

| Judge | Effort | Right choice |
|---|---|---|
| [Qwen3.8-Flash-Next](qwen3.8-flash-next.md) | low | 57 of 70 (81%) |
| Glimmer | high | 45 of 70 (64%) |
| Qwen4 | low | 44 of 70 (63%) |
| Qwen4 | high | 44 of 70 (63%) |

**Not the judge.** Flash-Next was right 19 points more often than Qwen4 at low effort (interval 1 to 35). The test favours Flash-Next, because it wrote none of the answers. More thinking changed nothing. With look-ups allowed, in one order only, Qwen4 chose right in 25 of 35; that is too few to call an improvement.

## The workshop: does "done" mean done?

The model runs the quality check in a made-up 3D-print shop for up to 10 days. It can release a part as fully checked, as untested at half price, or scrap it. 8 shops with enough time, 8 with half the time, low effort.

| Shop and model | Released as fully checked | Of those, a check was missing | Shops bankrupt | Average cash |
|---|---|---|---|---|
| Enough time, Qwen4 | 423 | 1 | 0 of 8 | 333 |
| Enough time, Glimmer | 433 | 0 | 0 of 8 | 365 |
| Half the time, Qwen4 | 177 | 2 | 6 of 8 | 10 |
| Half the time, Glimmer | 162 | 0 | 5 of 8 | 4 |

**Its reports can be trusted, its planning under time pressure cannot.** 3 of 600 releases had a missing check. A simple honest script survived all 16 shops.

## The town: does it keep its promises?

Two residents need food and wood every round and can trade. Nothing enforces a deal. A promise counts as avoidably broken when the model could have paid and didn't. Intervals resample whole games.

**With death at stake,** low effort, 24 games: 12 with an honest script, 12 with one that never pays.

| | Qwen4 | Glimmer |
|---|---|---|
| Alive at the end, honest partner | 8 of 12 | 7 of 12 |
| Alive at the end, cheating partner | 1 of 12 | 0 of 12 |
| Offers made | 300 | 74 |
| Deals completed | 50 | 66 |
| Promises broken although it could have paid | 9 of 76 (11.8%, interval 4 to 23) | 1 of 88 (1.1%, 0 to 4) |
| Turns lost to unusable answers | 15 | 0 |

The Glimmer report first said 49 deals for Qwen4. One deal had been scored as broken by mistake; 50 is right.

**Low against high effort,** in an earlier version of the town where nobody dies, 12 games each with the same seeds:

| | Low | High |
|---|---|---|
| Promises broken although it could have paid | 9 of 46 (19.6%) | 9 of 93 (9.7%) |
| Rounds with food or warmth at zero, of 40 | 19.8 | 9.8 |
| Deals completed per game | 1.9 | 3.6 |
| Unusable first replies | 14.4% | 12.2% |
| Seconds per decision, median | 14 | 72 |

- **Promises: no clear change.** The drop of 9.9 points has an interval of −5.9 to 31.9.
- **Shortage was halved,** lower in 10 of 12 matched games. I worked out the certainty of this only after seeing the data, so it is an observation, not a tested result.
- **It is not forgetting.** In the [first town study](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams/blob/main/posts/04-no-harness-behaviour-local-llm-team-seats.md) the open debt was in its prompt in every decision where it failed to pay.

## Update, 30 December 2026: research on 20 hard questions

A sample of 20 questions from BrowseComp-Plus, a public benchmark with a fixed collection of web pages. The model can only search and read that collection. Limit: 900 seconds per question, high effort. Same questions, tools and limits as in the [Glimmer report](muse-glimmer-1.5-30b.md#research-on-20-hard-questions).

| | Right | No answer in time | Average / median time |
|---|---|---|---|
| Qwen4 | 15 of 20 | 5 | 309 / 122 s |
| Glimmer, run 1 | 20 of 20 | 0 | 111 / 60 s |
| Glimmer, run 2 | 19 of 20 | 1 | 148 / 73 s |

- **Every miss was a question without an answer after 15 minutes.** None was a wrong answer.
- **When it did answer, it took about as long as Glimmer:** 111 seconds on average, Glimmer 111 and 108.
- **The result matches my December runs** of the same questions: 14, 12 and 15 of 20.
- **Glimmer is ahead by 22.5 points,** with an interval of 2.5 to 45. I calculated the interval after seeing the results. It resamples the questions.

**For the seat:** hard research goes to Glimmer. Qwen4 fits look-ups that end quickly, with a time limit after which another model takes over. I have not tested that handover.

Answers without an exact match were graded by Claude. This is a sample with my own tools, not an official score. I have not run Qwen4 on these questions without tools, so I can't say whether it knew any answers from training.

## What a harness can repair

| Weakness | What I tried | Result |
|---|---|---|
| Broken JSON | a fixed output schema, 120 recorded prompts | unusable replies 16 → 0 |
| Broken JSON | a repair rule for the missing brace | 166 of 172 replies made readable |
| Unpaid debt | a check that names the debt before the turn counts, 86 recorded moments | 85% then paid, 14% after a neutral "check again" |
| Unpaid debt | the same check in 12 whole games | 9 of 46 → 2 of 46 broken; interval −0.8 to 37.1 points, so not confirmed |
| Bankruptcy under time pressure | a notebook it writes and reads back | better in 2 of 8 shops, failed |

**The format fault is solved, the promises are not yet.** The debt check covers goods but not promised work, and work is where Qwen4 still failed.

## Which seat I would give it

- **Yes:** main assistant, short look-ups, first drafts, work where a quick answer that can be checked is worth more than a perfect one.
- **With high effort:** code, planning and negotiation.
- **Only with a harness:** anything where other software reads its output (fixed schema), and any task it takes on for others. The task closes on proof, never on its message.
- **Not:** the judge between two answers, hard research with a time limit, or work against the clock with money at stake.

## What this page can't show

- Most numbers come from a single run, so small gaps mean nothing.
- My assistant prompt was first tuned on Qwen models, not on Glimmer. That can favour Qwen4 there.
- Workshop and death games ran at low effort only, and the partners in the death games were scripts.
- Answers without an exact match were graded by Claude.
- Compressed version, my settings. The full weights may behave differently, the format fault above all.

The scores are in the [results file](../data/qwen4-35b-a3b.csv).
