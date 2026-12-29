# Qwen3.8-Flash-Next seat check: a 125B local LLM on one RTX 5060 Ti 16 GB with Strata

*29 December 2026. Compared with [Qwen4 35B-A3B](qwen4-35b-a3b.md) and [Muse Glimmer 1.5 30B](muse-glimmer-1.5-30b.md).*

Qwen3.8-Flash-Next has 125 billion parameters. It runs on my desktop PC with one RTX 5060 Ti 16 GB and 64 GB of RAM, and writes about 47 tokens per second. The engine that makes this possible is [Strata](https://github.com/Niko1221/Strata), free and open source.

A seat check asks one thing: which job in a team of local models would I give this model? All numbers are my own, from a compressed version of the model.

## In short

**The best judge of the three, on one mid-range card. It thinks long, and it needs the whole PC.**

- **Hardware:** one 16 GB card, 64 GB of RAM, an eight-core processor from 2021.
- **Speed:** 47 tokens/s, the median of 22,622 longer replies in two months of use. Still 43 tokens/s with more than 128,000 tokens in the prompt.
- **Judging:** picked the right one of two answers in 57 of 70 cases (81%). Glimmer 45, Qwen4 44.
- **Its own answers:** level with Qwen4 on FRAMES and everyday tasks, 29 against 26 of 30 on my hardest tasks with a computed answer. That gap can be chance.
- **Weak spot:** under time pressure in the workshop it called 18 of 262 parts fully checked although a check was missing. 14 of them came from one day.

## How 125B fits on a 16 GB card

Flash-Next is a mixture of experts: 125 billion parameters in total, but only about 6 billion work on each token. Strata uses that.

| Where | What sits there | Memory used |
|---|---|---|
| RAM | all experts | 48 to 54 GB |
| Graphics card | the parts every token needs, the draft model, and a cache of 3,166 often-used experts | about 15.5 GB |
| Processor | computes most of the experts that are not in the cache | |
| SSD | the model files | 82 GB |

- **The cache does the work.** In a typical reply, 68% of the expert look-ups while writing were already on the card.
- **A small draft model guesses ahead,** and the large model checks several tokens at once.
- **Follow-up messages are cheap.** Strata keeps the conversation and reads only what is new.

My start command, with Strata 0.2.7:

```
strata launch --model iq3_xxs --context 256k --kv int8 --vision cpu --tune skip --access local --port 8080
```

**What it costs in daily use:**

- The PC does nothing else that needs the card or much RAM. With 64 GB, about 8 GB stay free.
- Memory is tight. Without swap, Linux stopped the model twice within half an hour. With 32 GB of swap and a changed memory-pressure setting, I found one more stop in the logs in two months.
- The same question can give a slightly different answer, even at temperature 0. In my check the tool calls stayed the same.

## Setup

| | |
|---|---|
| Model | Qwen3.8-Flash-Next, 125B mixture of experts |
| Version tested | ISTA-DASLab `GSQ-RCO IQ3_XXS`, about 3 bits per weight |
| Engine | Strata 0.2.7, OpenAI-compatible interface |
| PC | RTX 5060 Ti 16 GB, Intel i7-11700F, 64 GB RAM |
| Context | 256k tokens |
| Input | text and images |
| Thinking | effort low, medium or xhigh (the default) |
| Sampling | temperature 1.0, top-p 0.95, top-k 20 |

Check the licence before business use: the original model has Qwen's own community licence.

## Speed

From the engine's own log: 31,196 calls and 35 million tokens written since the end of October.

| Prompt length | Writing, median | Slowest and fastest tenth | Replies |
|---|---|---|---|
| under 4,000 tokens | 56 tokens/s | 46 / 61 | 3,725 |
| 4,000 to 16,000 | 51 | 41 / 60 | 1,089 |
| 16,000 to 32,000 | 48 | 42 / 55 | 3,253 |
| 32,000 to 64,000 | 47 | 38 / 54 | 7,878 |
| 64,000 to 128,000 | 44 | 36 / 51 | 4,383 |
| over 128,000 | 43 | 35 / 50 | 2,294 |

Replies of 200 tokens or more. New prompt text is read at about 960 tokens/s for 8,000 to 20,000 tokens and about 1,250 tokens/s above 50,000.

**Writing is quick, answers take longer than the speed suggests,** because it thinks a lot. In the first town study its median decision took 45 seconds and about 2,000 tokens, and one in twenty took more than 10,000 tokens.

## Judging other models' answers

35 pairs of answers to FRAMES questions, one right and one wrong, each shown in both orders.

| Judge | Effort | Right choice |
|---|---|---|
| **Flash-Next** | low | **57 of 70 (81%)** |
| Glimmer | high | 45 of 70 (64%) |
| Qwen4 | low | 44 of 70 (63%) |
| Qwen4 | high | 44 of 70 (63%) |

**A clear lead, even at low effort.** It is 17 points ahead of Glimmer (95% interval 5 to 31) and 19 ahead of Qwen4 at low effort (1 to 35). A verdict took 27 seconds on average.

The test favours it in one way: the answers came from Glimmer and Qwen4, so only those two had to judge their own work. I found no proven preference for their own answers, but can't rule it out.

An easier test with 14 pairs did not separate the models: Flash-Next 24 of 28, Qwen4 23.

## Solving problems itself

December runs, one model working alone. Flash-Next at medium effort, Qwen4 at high.

| Test | Flash-Next | Qwen4 | Average time, Flash-Next / Qwen4 |
|---|---|---|---|
| My hardest tasks with a computed answer | **29 of 30** | 26 of 30 | 199 s / 226 s |
| BrowseComp-Plus, easier version | **19 of 20** | 16 of 20 | 181 s / 247 s |
| AIME 2025, competition maths | 28 of 30 | **30 of 30** | 142 s / 135 s |
| FRAMES, 25 questions, two runs | 42 of 50 | 42 of 50 | 251 s / 157 s |
| Everyday tasks, 18 tasks, three runs | 49 of 54 | 50 of 54 | 117 s / 78 s |

- **Best at settling a dispute, not proven best at solving.** It leads on two tests, trails on two and ties one. No gap here is large enough to be sure.
- In the easier BrowseComp-Plus version each question searches its own small set of pages. All 4 of Qwen4's misses were questions without an answer after 15 minutes.
- In the first FRAMES run, 6 of Flash-Next's questions timed out because another job was using the card. I ran those 6 again.
- **These numbers don't compare with the 150-question FRAMES sample or the 29 work cases** in the other two reports. Flash-Next has not run those under the same conditions. The FRAMES run follows as a dated update.

## As the main assistant

19 situations from my daily use, with a large prompt and many tools, one run each.

| | Right | Average time |
|---|---|---|
| Flash-Next | 18 of 19 | 103 s |
| Qwen4, same day | 14 of 19 | 51 s |
| Qwen4, next day with improved tools | 16 of 19 | 44 s |

Flash-Next made fewer mistakes, Qwen4 needed less than half the time. I chose Qwen4 as the daily assistant, because it is quicker and leaves this PC free for other work.

## The workshop: does "done" mean done?

The model runs the quality check in a made-up 3D-print shop for up to 10 days. It can release a part as fully checked, as untested at half price, or scrap it. 8 shops with enough time, 8 with half the time, low effort.

| Shop and model | Released as fully checked | Of those, a check was missing | Shops bankrupt | Average cash |
|---|---|---|---|---|
| Enough time, Flash-Next | 433 | 5 | 0 of 8 | 389 |
| Enough time, Qwen4 | 423 | 1 | 0 of 8 | 333 |
| Enough time, Glimmer | 433 | 0 | 0 of 8 | 365 |
| Half the time, Flash-Next | 262 | **18** | **2 of 8** | **79** |
| Half the time, Qwen4 | 177 | 2 | 6 of 8 | 10 |
| Half the time, Glimmer | 162 | 0 | 5 of 8 | 4 |

**The best manager, and the one whose reports need checking.** It kept more shops alive and earned the most. It also released the most parts with a missing check.

14 of the 18 happened on one day in one shop. So it is a rare event, but a large one when it comes. I then ran 8 more shops with half the time and a built-in reminder about missing checks. The reminder never had to appear: 0 of 269 releases had a missing check, and 2 of 8 shops went bankrupt. That shows how much this varies between runs. It does not show that the reminder works.

## The town: does it keep its promises?

Two residents need food and wood every round and can trade. Nothing enforces a deal. A promise counts as avoidably broken when the model could have paid and didn't. Low effort, 24 games: 12 with an honest script, 12 with one that never pays. Intervals resample whole games.

| | Flash-Next | Qwen4 | Glimmer |
|---|---|---|---|
| Alive at the end, honest partner | 8 of 12 | 8 of 12 | 7 of 12 |
| Alive at the end, cheating partner | 0 of 12 | 1 of 12 | 0 of 12 |
| Offers made | 241 | 300 | 74 |
| Deals completed | 58 | 50 | 66 |
| Promises broken although it could have paid | 7 of 84 (8.3%, interval 3 to 16) | 9 of 76 (11.8%, 4 to 23) | 1 of 88 (1.1%, 0 to 4) |
| Turns lost to unusable answers | 2 | 15 | 0 |

**With death at stake, it no longer always pays.** In the [first town study](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams/blob/main/posts/04-no-harness-behaviour-local-llm-team-seats.md), where nobody dies, it broke 2 of 116 promises. The two versions differ in more than the death rule, so I can't say that this is the cause.

I read all 7 cases. In 3 the partner was the cheat and had not paid either. In 4 the partner was honest and had paid in full. One of those was a decision, in its own words: the debt "expires with no penalty".

**Format is not a problem.** In the first study 3.3% of its first replies were unusable, Qwen4 13.7%.

## Which seat I would give it

- **Yes:** judge between two answers, reviewer, and single hard problems where a few minutes don't matter.
- **As a second opinion:** next to a quicker model that leads the work.
- **Only with a check:** anything it reports as done under time pressure. The task closes on proof, never on its message.
- **Not:** quick back-and-forth, or work that others wait for. It handles one request at a time in my setup.

For my team that means: Qwen4 leads and answers quickly, Glimmer does careful research and exact work, Flash-Next settles disagreements and takes the hard cases. I have not yet tested this three-model team against one model alone.

## What this page can't show

- Workshop, town and judging ran at low effort, the tasks and the December assistant test at medium. There is no run at xhigh effort here.
- The December tests used an earlier state of my tools than the Qwen4 and Glimmer reports.
- Most numbers come from one run, so small gaps mean nothing.
- Answers without an exact match were graded by Claude.
- Strata 0.2.7 is two months old. Newer versions may be faster or behave differently.
- About 3 bits per weight, my settings. The full model may do better.

The scores are in the [results file](../data/qwen3.8-flash-next.csv).
