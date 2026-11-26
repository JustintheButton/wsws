### Steps to reach a score (full-length runs)

First evaluation whose score reaches the threshold and whose average with the next two evaluations still does (so one lucky evaluation does not count). The first evaluation is after one epoch. Evaluations come every ~2,100 steps, so a value is known to about that step. Each cell: median over the seeds that reached it (seeds that reached it / seeds that ran far enough to tell). At 30 and 10 demonstrations no run reaches 0.8, so the thresholds there are fractions of the random start's final score at that demonstration count.

**90 demonstrations** (random start's final score: mean 0.891 over 6 runs)

| condition | steps to 0.5 | steps to 0.8 | steps to 0.9 |
|---|---|---|---|
| random start | **4,242** (6/6) | **6,342** (6/6) | **14,742** (6/6) |
| statistics start (no LLM) | **2,142** (3/3) | **2,142** (3/3) | **4,242** (3/3) |
| D: one shot, no tools | **4,242** (3/3) | **4,242** (3/3) | **8,442** (3/3) |
| E: saw the demonstrations | **2,142** (3/3) | **2,142** (3/3) | **44,142** (3/3) |
| C: probes | **2,142** (4/4) | **3,192** (4/4) | **10,542** (4/4) |
| B: run records | **2,142** (3/3) | **2,142** (3/3) | **6,342** (3/3) |
| A: run records and probes | **2,142** (3/3) | **2,142** (3/3) | **4,242** (3/3) |
| F: saw the pilot's networks and curves | **2,142** (3/3) | **2,142** (3/3) | **4,242** (3/3) |
| plain control: writer not told about training | not reached (0/3) | not reached (0/3) | not reached (0/3) |

**30 demonstrations** (random start's final score: mean 0.552 over 3 runs)

| condition | steps to 50% of random's final (0.28) | steps to 80% of random's final (0.44) | steps to 100% of random's final (0.55) |
|---|---|---|---|
| random start | **2,114** (3/3) | **4,214** (3/3) | **10,514** (3/3) |
| D: one shot, no tools | **2,114** (3/3) | **4,214** (3/3) | **4,214** (3/3) |
| E: saw the demonstrations | **2,114** (3/3) | **2,114** (3/3) | **2,114** (3/3) |
| C: probes (network written for 90 demos) | **2,114** (1/1) | **2,114** (1/1) | **2,114** (1/1) |
| C: probes (network written for this demo count) | **2,114** (3/3) | **2,114** (3/3) | **2,114** (3/3) |
| B: run records (network written for 90 demos) | **2,114** (1/1) | **2,114** (1/1) | **2,114** (1/1) |
| B: run records (network written for this demo count) | **2,114** (3/3) | **2,114** (3/3) | **2,114** (3/3) |
| A: run records and probes (network written for 90 demos) | **2,114** (1/1) | **2,114** (1/1) | **4,214** (1/1) |
| A: run records and probes (network written for this demo count) | **2,114** (3/3) | **2,114** (3/3) | **4,214** (3/3) |
| F: saw the pilot's networks and curves (network written for 90 demos) | **2,114** (1/1) | **2,114** (1/1) | **2,114** (1/1) |
| F: saw the pilot's networks and curves (network written for this demo count) | **2,114** (3/3) | **2,114** (3/3) | **4,214** (3/3) |
| plain control: writer not told about training | **14** (1/3) | not reached (0/3) | not reached (0/3) |

**10 demonstrations** (random start's final score: mean 0.310 over 6 runs)

| condition | steps to 50% of random's final (0.15) | steps to 80% of random's final (0.25) | steps to 100% of random's final (0.31) |
|---|---|---|---|
| random start | **2,105** (6/6) | **4,205** (6/6) | **5,255** (6/6) |
| D: one shot, no tools | **2,105** (4/4) | **2,105** (4/4) | **3,155** (4/4) |
| E: saw the demonstrations | **2,105** (3/3) | **2,105** (3/3) | **2,105** (3/3) |
| C: probes (network written for this demo count) | **2,105** (3/3) | **2,105** (3/3) | **2,105** (3/3) |
| B: run records (network written for 90 demos) | **2,105** (1/1) | **2,105** (1/1) | **2,105** (1/1) |
| B: run records (network written for this demo count) | **2,105** (3/3) | **10,505** (3/3) | **21,005** (3/3) |
| A: run records and probes (network written for this demo count) | **2,105** (3/3) | **10,505** (3/3) | **25,205** (3/3) |
| F: saw the pilot's networks and curves (network written for this demo count) | **5** (3/3) | **2,105** (3/3) | **2,105** (3/3) |
| plain control: writer not told about training | **5** (1/3) | not reached (0/3) | not reached (0/3) |

### What a written start is worth in random-start steps (short-budget sweep, 90 demonstrations)

Each run trains for the stated budget with its own learning-rate schedule and is scored at its last step (section 3). For a condition's mean score at a budget, the table gives the budget a random start needs for the same mean score, read off the random-start runs (linear in log steps between their budgets, after making their curve non-decreasing), and in brackets the steps saved. ">" means beyond the longest random-start budget measured; "≤" means no better than the shortest. Random start, mean score: 462 steps 0.135, 1,092 steps 0.247, 2,142 steps 0.230, 4,242 steps 0.526, 8,442 steps 0.883.

| condition | 462 steps | 1,092 steps | 2,142 steps | 4,242 steps | 8,442 steps |
|---|---|---|---|---|---|
| statistics start (no LLM) | 0.258 (5): **2,198** (+1,736) | 0.405 (5): **3,153** (+2,061) | 0.822 (5): **7,511** (+5,369) | 0.895 (5): > 8,442 (> +4,200) | 0.916 (5): > 8,442 |
| statistics start on zeros (no LLM) | 0.108 (5): ≤ 462 | 0.147 (5): **506** (-586) | 0.165 (5): **584** (-1,558) | 0.174 (5): **623** (-3,619) | 0.182 (5): **661** (-7,781) |
| D: one shot, no tools | 0.245 (5): **1,071** (+609) | 0.289 (5): **2,372** (+1,280) | 0.419 (5): **3,268** (+1,126) | 0.864 (5): **8,133** (+3,891) | 0.907 (5): > 8,442 |
| E: saw the demonstrations | 0.281 (5): **2,328** (+1,866) | 0.417 (5): **3,246** (+2,154) | 0.683 (5): **5,745** (+3,603) | 0.845 (5): **7,842** (+3,600) | 0.893 (5): > 8,442 |
| C: probes | 0.225 (5): **921** (+459) | 0.317 (5): **2,542** (+1,450) | 0.798 (5): **7,167** (+5,025) | 0.902 (5): > 8,442 (> +4,200) | 0.902 (5): > 8,442 |
| C, loss only: probes without task scores | 0.282 (5): **2,330** (+1,868) | 0.282 (5): **2,333** (+1,241) | 0.617 (5): **5,059** (+2,917) | 0.849 (5): **7,910** (+3,668) | 0.904 (5): > 8,442 |
| B: run records | 0.291 (5): **2,383** (+1,921) | 0.568 (5): **4,601** (+3,509) | 0.826 (5): **7,561** (+5,419) | 0.909 (5): > 8,442 (> +4,200) | 0.922 (5): > 8,442 |
| A: run records and probes | 0.290 (5): **2,378** (+1,916) | 0.480 (5): **3,796** (+2,704) | 0.761 (5): **6,673** (+4,531) | 0.898 (5): > 8,442 (> +4,200) | 0.917 (5): > 8,442 |

Cell: mean score (seeds): random-start steps for the same score (steps saved).

### What writing a network cost, against what it saved (90 demonstrations)

Probe steps: training the writer had run on its drafts (probe seeds 1000/1001), counted in the same gradient steps as the runs. Best saving: the largest "steps saved" of that condition in the table above (a mean over seeds, at the budget where it is largest). GPU time uses one run alone on the PC (~24 steps/s). Tokens: finished writers only, as counted from the writer sessions (all tokens processed, including re-reads of the conversation; table below).

| condition | writers | probe steps per writer (mean) | probe GPU minutes | tokens per writer (mean) | best saving (steps) | saving in GPU minutes | probe steps minus saving |
|---|---|---|---|---|---|---|---|
| statistics start (no LLM) | none | 0 | 0.0 | 0 (script) | 5,369 (at 2,142 steps) | 3.7 | -5,369 |
| D: one shot, no tools | 5 | 0 | 0.0 | 0.3M | 3,891 (at 4,242 steps) | 2.7 | -3,891 |
| E: saw the demonstrations | 5 | 0 | 0.0 | 7.6M | 3,603 (at 2,142 steps) | 2.5 | -3,603 |
| B: run records | 5 | 0 | 0.0 | 5.7M | 5,419 (at 2,142 steps) | 3.8 | -5,419 |
| C: probes | 5 | 20,160 | 14.0 | 13.6M | 5,025 (at 2,142 steps) | 3.5 | +15,135 |
| C, loss only: probes without task scores | 5 | 19,740 | 13.7 | 8.6M | 3,668 (at 4,242 steps) | 2.5 | +16,072 |
| A: run records and probes | 5 | 18,480 | 12.8 | 16.6M | 4,531 (at 2,142 steps) | 3.1 | +13,949 |

A positive last column means the writer's own probe training was longer than the training its network saved in one run. Conditions D, E and B run no training while writing (0 probe steps). The probe cost is paid once per network, so a network reused for several runs would spread it; here each network starts the runs of one seed.

### Writer tokens, every finished writer

One Claude session (claude-fable-5-2) writes each network. Tokens = input + cache writes + cache re-reads + output; most are re-reads, because the whole conversation is sent again on every tool call, so long probing sessions grow with the number of calls. Wall time is first to last message and includes probe waits and usage-limit pauses. Source: [`usage.json`](https://github.com/Aneeshers/justin-jobs/blob/main/code/pusht/written/own/usage.json), built from the writer transcripts by the queue session.

| condition | demonstrations | writers finished | tokens per writer: median | range | output tokens per writer: median | total tokens | wall time per writer: median (min) |
|---|---|---|---|---|---|---|---|
| D: one shot, no tools | 90 | 5 | 0.3M | 0.2M to 0.4M | 162k | 1.6M | 28 |
| E: saw the demonstrations | 90 | 5 | 6.2M | 2.5M to 17.9M | 250k | 37.9M | 53 |
| C: probes | 90 | 5 | 14.2M | 9.4M to 17.0M | 174k | 68.1M | 611 |
| C, loss only: probes without task scores | 90 | 5 | 8.9M | 5.3M to 11.2M | 204k | 43.1M | 638 |
| B: run records | 90 | 5 | 4.9M | 3.3M to 9.6M | 197k | 28.5M | 43 |
| A: run records and probes | 90 | 5 | 10.4M | 3.9M to 35.9M | 194k | 83.0M | 630 |
| F: saw the pilot's networks and curves | 90 | 3 | 1.6M | 1.5M to 8.8M | 74k | 12.0M | 15 |
| plain control: writer not told about training | 90 | 5 | 0.4M | 0.3M to 0.4M | 240k | 1.9M | 44 |
| D: one shot, no tools | 30 | 3 | 0.3M | 0.3M to 0.3M | 171k | 1.0M | 29 |
| E: saw the demonstrations | 30 | 3 | 5.8M | 2.7M to 6.0M | 217k | 14.5M | 341 |
| C: probes (network written for this demo count) | 30 | 3 | 6.7M | 4.8M to 16.3M | 202k | 27.8M | 1001 |
| B: run records (network written for this demo count) | 30 | 3 | 6.8M | 3.6M to 11.2M | 251k | 21.6M | 179 |
| A: run records and probes (network written for this demo count) | 30 | 3 | 27.2M | 10.9M to 30.0M | 308k | 68.1M | 471 |
| F: saw the pilot's networks and curves (network written for this demo count) | 30 | 3 | 1.7M | 1.3M to 2.5M | 54k | 5.5M | 10 |
| plain control: writer not told about training | 30 | 2 | 0.5M | 0.4M to 0.5M | 230k | 0.9M | 108 |
| D: one shot, no tools | 10 | 3 | 0.3M | 0.2M to 0.4M | 79k | 1.0M | 149 |
| E: saw the demonstrations | 10 | 3 | 8.4M | 2.2M to 9.5M | 218k | 20.1M | 406 |
| C: probes (network written for this demo count) | 10 | 3 | 4.7M | 3.3M to 315.7M | 233k | 323.7M | 294 |
| B: run records (network written for this demo count) | 10 | 3 | 1.4M | 1.4M to 2.4M | 68k | 5.1M | 13 |
| A: run records and probes (network written for this demo count) | 10 | 3 | 18.0M | 3.3M to 23.0M | 261k | 44.4M | 730 |
| F: saw the pilot's networks and curves (network written for this demo count) | 10 | 3 | 2.0M | 2.0M to 2.2M | 92k | 6.3M | 1108 |
| plain control: writer not told about training | 10 | 2 | 0.4M | 0.3M to 0.6M | 263k | 0.9M | 204 |

All 84 writer sessions so far, including 6 not finished or not used (1 abandoned, 1 trial, 4 void): **826M tokens**. Notes on single writers are in usage.json (the C writer at 10 demonstrations, seed 42, polled its probes many times before background waits existed, which explains its size).

