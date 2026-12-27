# Muse Glimmer 1.5 30B seat check: FRAMES benchmark and agent tasks on a local LLM

27 December 2026

A seat check asks one thing: which job in a team of local models would I give this model? Every model gets the same page. All numbers are my own, from ordinary home hardware and a compressed version of the model.

## In short

**A fast worker that gets careful work right when it is allowed to think longer.** On 29 work cases it passed 24 at low effort and all 29 at high effort, at three times the time. Qwen4 35B-A3B passed 26 at high effort. On 150 questions from the FRAMES benchmark the two are level at high effort, with 124 right each. Low effort was just as good there and faster: 126 for Glimmer, 131 for Qwen4. In my workshop simulation it called 595 parts fully checked, and not one had a check missing. Under time pressure it stayed honest but went bankrupt in 5 of 8 shops.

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

These are my own simulations. Both models played at low effort, with the same rules and without a harness (extra rules and tools) of their own. I have no high-effort runs here yet.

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
| Deals completed | 66 | 49 |
| Promises broken although it could have paid | 1 | 9 |
| Turns lost to unusable answers | 0 | 15 |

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

**Level with the other judges, on a test that was too easy.** Glimmer had to choose between a right and a wrong answer: 13 pairs, each shown in both orders. At low effort Glimmer, Qwen4 and Inkling were each right in 22 of 26. At high effort Glimmer had 20 and Qwen4 21. Two of the 13 pairs turned out to be unfair, so a harder test follows.

## As the main assistant

**Glimmer passed 115 of 126 answers at high effort, about 91%.** That is 63 situations from my daily use, two runs each, with a large prompt and many tools. Five of the cases have outdated answers; without them it is 111 of 116. It also passed all 9 long file jobs and 6 of 9 seat tests. In its three seat-test misses it held back or didn't finish the expected action, and gave its reasons. There is no fresh comparison run with Qwen4 yet.

## Which seat I would give it

My reading of the results so far:

- **Yes:** look-ups and reading files at low effort; code and planning at high effort; checks where an honest "done" matters.
- **Not yet known:** long conversations, judging hard cases, and how it does inside a team.
- **Not alone:** work against the clock with money at stake, or deals with someone who may cheat.
- **No, in this setup:** anything with pictures.

## What this page can't show

- Most numbers come from a single run, so small gaps mean nothing.
- I wrote the 29 work cases, and they look like the work in my own shop.
- The simulations ran at low effort only, and their partners were scripts.
- Compressed version, my settings. Don't compare these numbers with the maker's own scores.
- Qwen4 is the only comparison so far, and it is also a compressed version.

The scores are in the [results file](../data/muse-glimmer-1.5-30b.csv).
