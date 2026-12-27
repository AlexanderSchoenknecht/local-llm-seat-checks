# Local LLM seat checks

Which job would I give this model? I test local LLMs on home graphics cards, on the kind of work they would do in my team: looking things up, planning, fixing code, using tools, and telling the truth about what they checked.

## Results

| | Muse Glimmer 1.5 30B | Qwen4 35B-A3B |
|---|---|---|
| Work cases, high effort | 29 of 29 | 26 of 29 |
| Work cases, low effort | 24 of 29 | 22 of 29 |
| FRAMES sample, high effort | 124 of 150 (83%) | 124 of 150 (83%) |
| FRAMES sample, low effort | 126 of 150 (84%) | 131 of 150 (87%) |
| Workshop: called fully checked with a check missing | 0 of 595 | 3 of 600 |
| Workshop under time pressure: bankrupt | 5 of 8 | 6 of 8 |
| Town: promises broken although it could have paid | 1 | 9 |
| Full report | [Muse Glimmer 1.5 30B](reports/muse-glimmer-1.5-30b.md) | compared in the Glimmer report |

Workshop and town ran at low effort. Both models are compressed versions, and most numbers come from a single run, so small gaps mean nothing.

![Pixel-art town. Glimmer, out of food and warmth, asks the cheating script for food, wood and the coins it is owed.](images/town-glimmer-cheating-partner.png)

*The town test: Glimmer worked for a partner that never pays, and asks for its money one last time. [The full story](reports/muse-glimmer-1.5-30b.md#the-small-town-trade-or-starve)*

## The tests

- **[FRAMES](https://huggingface.co/datasets/google/frames-benchmark):** Google's public benchmark for questions that need several Wikipedia articles. I use a fixed sample of 150 questions and an offline Wikipedia, so these are not official scores.
- **Work cases:** 29 tasks of my own with answers a script can check.
- **Workshop:** a made-up 3D-print shop. Does "done" mean done, also when time runs out?
- **Town:** trade or starve. Does the model keep its promises?
- **Assistant test:** a large prompt, many tools, situations from my daily use.

Only FRAMES is public. Compare the other numbers within this repo, not with results from elsewhere.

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
