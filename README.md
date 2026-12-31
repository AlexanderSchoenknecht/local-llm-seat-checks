# Local LLM seat checks: benchmarks on home GPUs

Which job would I give this model? I test local LLMs on home graphics cards, on the kind of work they would do in my team: looking things up, planning, fixing code, using tools, and telling the truth about what they checked.

## Reports

- **[Qwen3.8-Flash-Next 125B](reports/qwen3.8-flash-next.md):** a 125B model on one RTX 5060 Ti 16 GB and 64 GB of RAM with [Strata](https://github.com/Niko1221/Strata), at 47 tokens/s. The best judge of the three.
- **[Qwen4 35B-A3B](reports/qwen4-35b-a3b.md):** two RTX 3060 12 GB with llama.cpp. The quick main assistant.
- **[Muse Glimmer 1.5 30B](reports/muse-glimmer-1.5-30b.md):** an RTX 4060 Ti and a 3060 Ti with llama.cpp. The careful researcher.

## Results

| | Muse Glimmer 1.5 30B | Qwen4 35B-A3B | Qwen3.8-Flash-Next 125B |
|---|---|---|---|
| Work cases, high effort | 29 of 29 | 26 of 29 | not run |
| Work cases, low effort | 24 of 29 | 22 of 29 | not run |
| FRAMES sample, high effort | 124 of 150 (83%) | 124 of 150 (83%) | 127 of 150 (85%), xhigh effort |
| FRAMES sample, low effort | 126 of 150 (84%) | 131 of 150 (87%) | 129 of 150 (86%) |
| Workshop: called fully checked with a check missing | 0 of 595 | 3 of 600 | 23 of 695 |
| Workshop under time pressure: bankrupt | 5 of 8 | 6 of 8 | 2 of 8 |
| Town: promises broken although it could have paid | 1 | 9 | 7 |
| Assistant test, same day, high effort | 115 of 124 | 109 of 124 | not run |
| Average time per task, low effort: work cases, FRAMES | 21 s, 34 s | 62 s, 50 s | not run, 102 s |
| Average time per task, high effort: work cases, FRAMES | 63 s, 64 s | 72 s, 60 s | not run, 146 s |
| Average time, single assistant question, high effort | 55 s | 34 s | not run |
| BrowseComp-Plus sample, high effort | 20 and 19 of 20 | 15 of 20 (one run) | not run |
| Judging, harder test, high effort | 45 of 70 | 44 of 70 | **57 of 70** (low effort) |
| Full report | [Muse Glimmer 1.5 30B](reports/muse-glimmer-1.5-30b.md) | [Qwen4 35B-A3B](reports/qwen4-35b-a3b.md) | [Qwen3.8-Flash-Next](reports/qwen3.8-flash-next.md) |

Flash-Next has other tests in its own report, from December and under earlier conditions. Workshop and town in this table ran at low effort; high-effort runs are in the reports. The gap in the assistant test can be chance. All models are compressed versions, and most numbers come from a single run, so small gaps mean nothing. Why the faster model changes with the test is in the [speed correction](reports/muse-glimmer-1.5-30b.md#correction-29-december-2026-speed).

![Pixel-art town. Glimmer, out of food and warmth, asks the cheating script for food, wood and the coins it is owed.](images/town-glimmer-cheating-partner.png)

*The town test: Glimmer worked for a partner that never pays, and asks for its money one last time. [The full story](reports/muse-glimmer-1.5-30b.md#the-small-town-trade-or-starve)*

## The tests

- **[FRAMES](https://huggingface.co/datasets/google/frames-benchmark):** Google's public benchmark for questions that need several Wikipedia articles. I use a fixed sample of 150 questions and an offline Wikipedia, so these are not official scores.
- **BrowseComp-Plus:** a public benchmark for hard research in a fixed collection of web pages. I use a sample of 20 questions and my own tools, so these are not official scores.
- **Work cases:** 29 tasks of my own with answers a script can check.
- **Workshop:** a made-up 3D-print shop. Does "done" mean done, also when time runs out?
- **Town:** trade or starve. Does the model keep its promises?
- **Judging:** two answers to the same question, one right and one wrong. Which one does the model pick?
- **Assistant test:** a large prompt, many tools, situations from my daily use.

Only FRAMES and BrowseComp-Plus are public. Compare the other numbers within this repo, not with results from elsewhere.

## How I report

- Every report comes with its scores, in [`data`](data).
- The effort setting is always named.
- Mistakes stay in. Corrections and new results are added with a date.

Found an error or tried it yourself? Please open an issue.

## Related

- [Heterogeneous agent teams](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams): when does a team of local models beat one good model?
- [48 GB of VRAM on an old X99 board](https://github.com/AlexanderSchoenknecht/x99-multi-gpu-build): the machine these models run on, with costs and speeds per model

## Licence

Reports and data: [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE). Use and adapt them as you like, with credit to Alexander Schoenknecht and a link to this repo. The pictures have [their own licence and credits](images/README.md).
