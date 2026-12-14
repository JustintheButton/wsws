# Push-T results

> Overview with charts: [README at the top of the repository](../README.md).

Every training run of the Push-T experiment (Diffusion Policy, the authors' CNN network; the starting weights are either the usual random draw or written by a language model). Each number links to that run's folder, whose README is the full record of the run (settings, machine, time, results) next to its result files.

**376 runs recorded: 376 completed, 0 still training.** 91 full-length runs, 285 short-budget runs. Latest record made 2026-11-26 02:13 UTC.

Contents: [1. Conditions](#1-conditions) · [2. Full-length runs](#2-full-length-runs-210000-gradient-steps) · [3. Short-budget sweep](#3-short-budget-sweep-90-demonstrations) · [4. One network on several seeds](#4-side-result-one-written-network-trained-on-several-seeds) · [5. Every run, one row each](#5-every-run-one-row-each) · [Speed-up and cost](#speed-up-and-cost)

**One writer per seed.** In sections 2 and 3 every cell of a written condition comes from a network written for that seed alone, by its own writer session, so the spread over seeds includes the writer. Cells are empty until that seed's network exists and has run. Runs that put one network on several seeds are in section 4.

**Writers that used torch or jax.** The writers' `./py` tool was described to them as Python with numpy, but torch and jax could also be imported. † = the writer computed gradients with autograd (gradient norms at its candidate starting weights; no optimizer, no update step, no changed weight kept). ‡ = it imported torch or jax, mostly to compute the network's outputs, without autograd. Neither breaks a stated rule (the prompt forbids gradient steps and fitting by optimization, and allows computing outputs); the networks are kept and marked so that any result can be checked without them. Found by scanning each writer's tool calls; the field is `torch_use` in [`code/pusht/written/own/usage.json`](https://github.com/Aneeshers/justin-jobs/blob/main/code/pusht/written/own/usage.json) of the job repository.

| network | use | writer (condition, demos, seed) | runs from it on this page |
|---|---|---|---|
| `b_records_d30.md` | † autograd | bm, 30, 44 | 1 |
| `own/am_d30_s42.md` | † autograd | am, 30, 42 | 1 |
| `own/e_d10_s44.md` | † autograd | e, 10, 44 | 1 |
| `a_all.md` | ‡ import | a, 90, 42 | 19 |
| `a_all_d30.md` | ‡ import | am, 30, 44 | 1 |
| `e_demos_d10.md` | ‡ import | e, 10, 42 | 1 |
| `e_demos_d30.md` | ‡ import | e, 30, 44 | 1 |
| `e_demos_d90.md` | ‡ import | e, 90, 42 | 18 |
| `own/a_d90_s46.md` | ‡ import | a, 90, 46 | 5 |
| `own/e_d30_s43.md` | ‡ import | e, 30, 43 | 1 |
| `own/e_d90_s43.md` | ‡ import | e, 90, 43 | 6 |
| `own/e_d90_s45.md` | ‡ import | e, 90, 45 | 5 |

## 1. Conditions

| condition | what the writer of the starting weights had | group |
|---|---|---|
| `random` | random start (control) | no writer |
| `sr` | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared | no writer: built by a script from demonstration statistics |
| `s` | statistics start on zeros (baseline, no language model): built by code/pusht/stats_start.py from the training demonstrations' mean and covariance, every other weight 0 | no writer: built by a script from demonstration statistics |
| `d` | arm D: written in one shot, no tools | writer needs no finished run |
| `e` | arm E: writer saw the training demonstrations of its setting | writer needs no finished run |
| `c` | arm C: writer could probe short training runs | writer needs no finished run |
| `cl` | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score | writer needs no finished run |
| `cm` | arm C: writer could probe short training runs (network written from this demo count's own information) | writer needs no finished run |
| `b` | arm B: writer saw baseline run records | writer reads finished runs |
| `bm` | arm B: writer saw baseline run records (network written from this demo count's own information) | writer reads finished runs |
| `a` | arm A: run records and probes | writer reads finished runs |
| `am` | arm A: run records and probes (network written from this demo count's own information) | writer reads finished runs |
| `f` | arm F: writer saw the pilot's written networks and curves | writer reads finished runs |
| `fm` | arm F: writer saw the pilot's written networks and curves (network written from this demo count's own information) | writer reads finished runs |
| `p` | plain written control (writer not told about training) | control: writer not told about training |

Scores are test coverage (`test/mean_score`, 0 to 1), the mean over the test episodes of one evaluation.

**Training the probing writers used.** Arms C and A write a candidate network, have it trained for a short while, read the curves and revise. Each probe trains the candidate on the probe seeds 1000 and 1001 (never the seeds of the runs on this page). These steps are a one-time cost of writing the network, on top of every run that starts from it; the files are in [`requests/`](../requests) and [`results/`](../results).

| writer | demonstrations | wrote the network of seed | probes | steps on probe seed 1000 | steps on probe seed 1001 | total steps | as a share of one 210,000-step run | longest probe (steps per seed) | wall time (min) |
|---|---|---|---|---|---|---|---|---|---|
| C: probes | 90 | 42 | 6 | 10,500 | 10,500 | **21,000** | 10% | 3,150 | 125 |
| C: probes | 90 | 43 | 8 | 10,500 | 10,500 | **21,000** | 10% | 2,100 | 80 |
| C: probes | 90 | 44 | 4 | 10,500 | 10,500 | **21,000** | 10% | 4,200 | 61 |
| C: probes | 90 | 45 | 6 | 10,500 | 10,500 | **21,000** | 10% | 4,200 | 70 |
| C: probes | 90 | 46 | 4 | 8,400 | 8,400 | **16,800** | 8% | 3,150 | 52 |
| C, loss only: probes without task scores | 90 | 42 | 5 | 9,450 | 9,450 | **18,900** | 9% | 3,150 | 39 |
| C, loss only: probes without task scores | 90 | 43 | 5 | 9,450 | 9,450 | **18,900** | 9% | 3,150 | 40 |
| C, loss only: probes without task scores | 90 | 44 | 7 | 10,500 | 10,500 | **21,000** | 10% | 2,100 | 45 |
| C, loss only: probes without task scores | 90 | 45 | 5 | 9,450 | 9,450 | **18,900** | 9% | 3,150 | 41 |
| C, loss only: probes without task scores | 90 | 46 | 6 | 10,500 | 10,500 | **21,000** | 10% | 3,150 | 44 |
| A: run records and probes | 90 | 42 | 6 | 10,500 | 10,500 | **21,000** | 10% | 4,200 | 32 |
| A: run records and probes | 90 | 43 | 4 | 9,450 | 9,450 | **18,900** | 9% | 6,300 | 57 |
| A: run records and probes | 90 | 44 | 3 | 9,450 | 9,450 | **18,900** | 9% | 6,300 | 52 |
| A: run records and probes | 90 | 45 | 6 | 9,450 | 9,450 | **18,900** | 9% | 4,200 | 69 |
| A: run records and probes | 90 | 46 | 2 | 7,350 | 7,350 | **14,700** | 7% | 6,300 | 39 |
| C: probes (network written for 90 demos) | 30 | 42 | 4 | 10,500 | 10,500 | **21,000** | 10% | 4,200 | 66 |
| C: probes (network written for 90 demos) | 30 | 43 | 4 | 9,450 | 9,450 | **18,900** | 9% | 3,150 | 61 |
| C: probes (network written for this demo count) | 30 | 44 | 5 | 9,450 | 9,450 | **18,900** | 9% | 4,200 | 74 |
| A: run records and probes (network written for 90 demos) | 30 | 42 | 4 | 10,500 | 10,500 | **21,000** | 10% | 4,200 | 66 |
| A: run records and probes (network written for 90 demos) | 30 | 43 | 6 | 10,500 | 9,716 | **20,216** | 10% | 4,200 | 78 |
| A: run records and probes (network written for this demo count) | 30 | 44 | 4 | 10,500 | 10,500 | **21,000** | 10% | 4,200 | 65 |
| C: probes (network written for 90 demos) | 10 | 43 | 4 | 8,400 | 8,400 | **16,800** | 8% | 3,150 | 58 |
| C: probes (network written for 90 demos) | 10 | 44 | 4 | 10,500 | 10,500 | **21,000** | 10% | 4,200 | 68 |
| C: probes (network written for this demo count) | 10 | 42 | 5 | 9,450 | 9,450 | **18,900** | 9% | 3,150 | 76 |
| A: run records and probes (network written for 90 demos) | 10 | 42 | 3 | 8,400 | 8,400 | **16,800** | 8% | 6,300 | 66 |
| A: run records and probes (network written for 90 demos) | 10 | 43 | 5 | 10,500 | 10,500 | **21,000** | 10% | 4,200 | 103 |
| A: run records and probes (network written for 90 demos) | 10 | 44 | 5 | 8,400 | 8,400 | **16,800** | 8% | 4,200 | 89 |

## Speed-up and cost

How many training steps a written start saves, and what writing it cost. Built from the runs below (own writer per seed only) and the writer token table; the numbers are also in [`speedup.json`](speedup.json).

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


## 2. Full-length runs (210,000 gradient steps)

Each cell is one run: the mean of its last 10 evaluations. *Italic with a percentage* = still training, the score so far (not a final result; a number without a link has no record folder yet). The last column averages the completed runs only.

### 90 demonstrations (31 runs completed, 0 training)

**Final score**

| condition | seed 42 | seed 43 | seed 44 | seed 45 | seed 46 | mean (runs) |
|---|---|---|---|---|---|---|
| random start | [0.894](a40_random_d90_s42/) (a40)<br>[0.928](ws17_random_d90_s42/) (ws17) | [0.846](ws17_random_d90_s43/) | [0.893](a40_random_d90_s44/) | [0.887](a40_random_d90_s45/) | [0.899](a40_random_d90_s46/) | **0.891** (6) |
| statistics start (no LLM) | [0.923](ws17_written_sr_d90_s42/) | [0.935](ws17_written_sr_d90_s43/) | [0.954](a40_written_sr_d90_s44/) |  |  | **0.937** (3) |
| D: one shot, no tools | [0.912](a40_written_d_d90_s42/) | [0.824](ws17_w_written_d_d90_s43/) | [0.901](ws17_w_written_d_d90_s44/) |  |  | **0.879** (3) |
| E: saw the demonstrations | [0.860](ws17_written_e_d90_s42/)‡ | [0.897](a40_w_written_e_d90_s43/)‡ | [0.956](a40_w_written_e_d90_s44/) |  |  | **0.904** (3) |
| C: probes | [0.902](a40_written_c_d90_s42/) | [0.922](ws17_w_written_c_d90_s43/) | [0.905](a40_w_written_c_d90_s44/) | [0.924](ws17_w_written_c_d90_s45/) |  | **0.913** (4) |
| B: run records | [0.890](a40_written_b_d90_s42/) | [0.939](ws17_w_written_b_d90_s43/) | [0.920](ws17_w_written_b_d90_s44/) |  |  | **0.917** (3) |
| A: run records and probes | [0.949](a40_written_a_d90_s42/)‡ | [0.908](a40_w_written_a_d90_s43/) | [0.951](a40_w_written_a_d90_s44/) |  |  | **0.936** (3) |
| F: saw the pilot's networks and curves | [0.929](ws17_written_f_d90_s42/) | [0.938](ws17_w_written_f_d90_s43/) | [0.951](ws17_w_written_f_d90_s44/) |  |  | **0.940** (3) |
| plain control: writer not told about training | [0.107](a40_written_p_d90_s42/) | [0.106](a40_w_written_p_d90_s43/) | [0.105](a40_w_written_p_d90_s44/) |  |  | **0.106** (3) |

**Early score: the evaluation at about 2,100 steps (1% of the run)**

| condition | seed 42 | seed 43 | seed 44 | seed 45 | seed 46 | mean (runs) |
|---|---|---|---|---|---|---|
| random start | [0.268](a40_random_d90_s42/) (a40)<br>[0.269](ws17_random_d90_s42/) (ws17) | [0.250](ws17_random_d90_s43/) | [0.305](a40_random_d90_s44/) | [0.280](a40_random_d90_s45/) | [0.286](a40_random_d90_s46/) | **0.277** (6) |
| statistics start (no LLM) | [0.836](ws17_written_sr_d90_s42/) | [0.831](ws17_written_sr_d90_s43/) | [0.820](a40_written_sr_d90_s44/) |  |  | **0.829** (3) |
| D: one shot, no tools | [0.382](a40_written_d_d90_s42/) | [0.451](ws17_w_written_d_d90_s43/) | [0.833](ws17_w_written_d_d90_s44/) |  |  | **0.555** (3) |
| E: saw the demonstrations | [0.337](ws17_written_e_d90_s42/)‡ | [0.886](a40_w_written_e_d90_s43/)‡ | [0.807](a40_w_written_e_d90_s44/) |  |  | **0.677** (3) |
| C: probes | [0.806](a40_written_c_d90_s42/) | [0.613](ws17_w_written_c_d90_s43/) | [0.713](a40_w_written_c_d90_s44/) | [0.821](ws17_w_written_c_d90_s45/) |  | **0.738** (4) |
| B: run records | [0.878](a40_written_b_d90_s42/) | [0.852](ws17_w_written_b_d90_s43/) | [0.897](ws17_w_written_b_d90_s44/) |  |  | **0.876** (3) |
| A: run records and probes | [0.870](a40_written_a_d90_s42/)‡ | [0.908](a40_w_written_a_d90_s43/) | [0.786](a40_w_written_a_d90_s44/) |  |  | **0.855** (3) |
| F: saw the pilot's networks and curves | [0.916](ws17_written_f_d90_s42/) | [0.885](ws17_w_written_f_d90_s43/) | [0.735](ws17_w_written_f_d90_s44/) |  |  | **0.845** (3) |
| plain control: writer not told about training | [0.140](a40_written_p_d90_s42/) | [0.261](a40_w_written_p_d90_s43/) | [0.131](a40_w_written_p_d90_s44/) |  |  | **0.177** (3) |

### 30 demonstrations (28 runs completed, 0 training)

**Final score**

| condition | seed 42 | seed 43 | seed 44 | mean (runs) |
|---|---|---|---|---|
| random start | [0.546](pc_random_d30_s42/) | [0.598](pc_random_d30_s43/) | [0.512](pc_random_d30_s44/) | **0.552** (3) |
| D: one shot, no tools | [0.613](pc_w_written_d_d30_s42/) | [0.599](pc_w_written_d_d30_s43/) | [0.593](pc_w_written_d_d30_s44/) | **0.602** (3) |
| E: saw the demonstrations | [0.513](a40_w_written_e_d30_s42/) | [0.561](a40_w_written_e_d30_s43/)‡ | [0.500](modal_written_e_d30_s44/)‡ | **0.525** (3) |
| C: probes (network written for 90 demos) |  |  | [0.567](modal_written_c_d30_s44/) | **0.567** (1) |
| C: probes (network written for this demo count) | [0.592](a40_w_written_cm_d30_s42/) | [0.552](a40_w_written_cm_d30_s43/) | [0.552](ws17_written_cm_d30_s44/) | **0.565** (3) |
| B: run records (network written for 90 demos) |  |  | [0.495](modal_written_b_d30_s44/) | **0.495** (1) |
| B: run records (network written for this demo count) | [0.501](a40_w_written_bm_d30_s42/) | [0.557](a40_w_written_bm_d30_s43/) | [0.535](ws17_written_bm_d30_s44/)† | **0.531** (3) |
| A: run records and probes (network written for 90 demos) |  |  | [0.497](modal_written_a_d30_s44/)‡ | **0.497** (1) |
| A: run records and probes (network written for this demo count) | [0.531](ws17_w_written_am_d30_s42/)† | [0.574](ws17_w_written_am_d30_s43/) | [0.544](ws17_written_am_d30_s44/)‡ | **0.550** (3) |
| F: saw the pilot's networks and curves (network written for 90 demos) |  |  | [0.533](modal_written_f_d30_s44/) | **0.533** (1) |
| F: saw the pilot's networks and curves (network written for this demo count) | [0.565](pc_w_written_fm_d30_s42/) | [0.559](pc_w_written_fm_d30_s43/) | [0.611](pc_w_written_fm_d30_s44/) | **0.578** (3) |
| plain control: writer not told about training | [0.107](a40_w_written_p_d30_s42/) | [0.104](a40_w_written_p_d30_s43/) | [0.098](modal_written_p_d30_s44/) | **0.103** (3) |

**Early score: the evaluation at about 2,100 steps (1% of the run)**

| condition | seed 42 | seed 43 | seed 44 | mean (runs) |
|---|---|---|---|---|
| random start | [0.345](pc_random_d30_s42/) | [0.336](pc_random_d30_s43/) | [0.336](pc_random_d30_s44/) | **0.339** (3) |
| D: one shot, no tools | [0.531](pc_w_written_d_d30_s42/) | [0.349](pc_w_written_d_d30_s43/) | [0.356](pc_w_written_d_d30_s44/) | **0.412** (3) |
| E: saw the demonstrations | [0.562](a40_w_written_e_d30_s42/) | [0.646](a40_w_written_e_d30_s43/)‡ | [0.607](modal_written_e_d30_s44/)‡ | **0.605** (3) |
| C: probes (network written for 90 demos) |  |  | [0.617](modal_written_c_d30_s44/) | **0.617** (1) |
| C: probes (network written for this demo count) | [0.591](a40_w_written_cm_d30_s42/) | [0.418](a40_w_written_cm_d30_s43/) | [0.648](ws17_written_cm_d30_s44/) | **0.552** (3) |
| B: run records (network written for 90 demos) |  |  | [0.568](modal_written_b_d30_s44/) | **0.568** (1) |
| B: run records (network written for this demo count) | [0.703](a40_w_written_bm_d30_s42/) | [0.503](a40_w_written_bm_d30_s43/) | [0.595](ws17_written_bm_d30_s44/)† | **0.600** (3) |
| A: run records and probes (network written for 90 demos) |  |  | [0.530](modal_written_a_d30_s44/)‡ | **0.530** (1) |
| A: run records and probes (network written for this demo count) | [0.607](ws17_w_written_am_d30_s42/)† | [0.477](ws17_w_written_am_d30_s43/) | [0.435](ws17_written_am_d30_s44/)‡ | **0.506** (3) |
| F: saw the pilot's networks and curves (network written for 90 demos) |  |  | [0.609](modal_written_f_d30_s44/) | **0.609** (1) |
| F: saw the pilot's networks and curves (network written for this demo count) | [0.541](pc_w_written_fm_d30_s42/) | [0.477](pc_w_written_fm_d30_s43/) | [0.493](pc_w_written_fm_d30_s44/) | **0.503** (3) |
| plain control: writer not told about training | [0.120](a40_w_written_p_d30_s42/) | [0.108](a40_w_written_p_d30_s43/) | [0.189](modal_written_p_d30_s44/) | **0.139** (3) |

### 10 demonstrations (29 runs completed, 0 training)

**Final score**

| condition | seed 42 | seed 43 | seed 44 | mean (runs) |
|---|---|---|---|---|
| random start | [0.301](a40_random_d10_s42/) (a40)<br>[0.280](pc_random_d10_s42/) (pc) | [0.317](a40_random_d10_s43/) (a40)<br>[0.312](pc_random_d10_s43/) (pc) | [0.328](a40_random_d10_s44/) (a40)<br>[0.321](pc_random_d10_s44/) (pc) | **0.310** (6) |
| D: one shot, no tools | [0.308](a40_w_written_d_d10_s42/) (a40)<br>[0.329](a40_written_d_d10_s42/) (a40) | [0.331](a40_w_written_d_d10_s43/) | [0.292](a40_w_written_d_d10_s44/) | **0.315** (4) |
| E: saw the demonstrations | [0.345](a40_written_e_d10_s42/)‡ | [0.424](a40_w_written_e_d10_s43/) | [0.361](a40_w_written_e_d10_s44/)† | **0.376** (3) |
| C: probes (network written for this demo count) | [0.345](a40_written_cm_d10_s42/) | [0.333](a40_w_written_cm_d10_s43/) | [0.313](a40_w_written_cm_d10_s44/) | **0.330** (3) |
| B: run records (network written for 90 demos) | [0.358](a40_written_b_d10_s42/) |  |  | **0.358** (1) |
| B: run records (network written for this demo count) | [0.280](pc_w_written_bm_d10_s42/) | [0.307](pc_w_written_bm_d10_s43/) | [0.317](pc_w_written_bm_d10_s44/) | **0.301** (3) |
| A: run records and probes (network written for this demo count) | [0.271](pc_w_written_am_d10_s42/) | [0.332](pc_w_written_am_d10_s43/) | [0.262](pc_w_written_am_d10_s44/) | **0.288** (3) |
| F: saw the pilot's networks and curves (network written for this demo count) | [0.345](pc_w_written_fm_d10_s42/) | [0.423](pc_w_written_fm_d10_s43/) | [0.302](pc_w_written_fm_d10_s44/) | **0.357** (3) |
| plain control: writer not told about training | [0.109](a40_written_p_d10_s42/) | [0.126](a40_w_written_p_d10_s43/) | [0.122](a40_w_written_p_d10_s44/) | **0.119** (3) |

**Early score: the evaluation at about 2,100 steps (1% of the run)**

| condition | seed 42 | seed 43 | seed 44 | mean (runs) |
|---|---|---|---|---|
| random start | [0.229](a40_random_d10_s42/) (a40)<br>[0.234](pc_random_d10_s42/) (pc) | [0.238](a40_random_d10_s43/) (a40)<br>[0.232](pc_random_d10_s43/) (pc) | [0.169](a40_random_d10_s44/) (a40)<br>[0.166](pc_random_d10_s44/) (pc) | **0.211** (6) |
| D: one shot, no tools | [0.395](a40_w_written_d_d10_s42/) (a40)<br>[0.259](a40_written_d_d10_s42/) (a40) | [0.309](a40_w_written_d_d10_s43/) | [0.367](a40_w_written_d_d10_s44/) | **0.333** (4) |
| E: saw the demonstrations | [0.383](a40_written_e_d10_s42/)‡ | [0.429](a40_w_written_e_d10_s43/) | [0.333](a40_w_written_e_d10_s44/)† | **0.382** (3) |
| C: probes (network written for this demo count) | [0.306](a40_written_cm_d10_s42/) | [0.349](a40_w_written_cm_d10_s43/) | [0.469](a40_w_written_cm_d10_s44/) | **0.375** (3) |
| B: run records (network written for 90 demos) | [0.362](a40_written_b_d10_s42/) |  |  | **0.362** (1) |
| B: run records (network written for this demo count) | [0.153](pc_w_written_bm_d10_s42/) | [0.156](pc_w_written_bm_d10_s43/) | [0.203](pc_w_written_bm_d10_s44/) | **0.171** (3) |
| A: run records and probes (network written for this demo count) | [0.123](pc_w_written_am_d10_s42/) | [0.531](pc_w_written_am_d10_s43/) | [0.180](pc_w_written_am_d10_s44/) | **0.278** (3) |
| F: saw the pilot's networks and curves (network written for this demo count) | [0.394](pc_w_written_fm_d10_s42/) | [0.326](pc_w_written_fm_d10_s43/) | [0.238](pc_w_written_fm_d10_s44/) | **0.319** (3) |
| plain control: writer not told about training | [0.119](a40_written_p_d10_s42/) | [0.117](a40_w_written_p_d10_s43/) | [0.106](a40_w_written_p_d10_s44/) | **0.114** (3) |

### Scored as written, before any training

The written network evaluated once as it is (learning rate 0, the same 50 test episodes as every run), so the score is the writer's network alone. A random network scores about 0.12. Losses are the denoising loss on the demonstrations at that evaluation (a random start is at about 1; the other written arms start between about 0.02 and 1).

**90 demonstrations**

| condition | seed 42 | seed 43 | seed 44 | seed 45 | seed 46 | mean (networks) | loss on demonstrations (range) |
|---|---|---|---|---|---|---|---|
| statistics start on zeros (no LLM) | 0.113 |  |  |  |  | **0.113** (1) | 0.089 to 0.089 |
| plain control: writer not told about training | 0.220 | 0.318 | 0.530 | 0.441 | 0.601 | **0.422** (5) | 45.7 to 83.8 |

**30 demonstrations**

| condition | seed 42 | seed 43 | mean (networks) | loss on demonstrations (range) |
|---|---|---|---|---|
| plain control: writer not told about training | 0.239 | 0.629 | **0.434** (2) | 80.6 to 683 |

**10 demonstrations**

| condition | seed 43 | seed 44 | mean (networks) | loss on demonstrations (range) |
|---|---|---|---|---|
| plain control: writer not told about training | 0.155 | 0.360 | **0.258** (2) | 80.9 to 83.1 |

Source: the cluster's `aswritten*` logs in `results/<job>/` of the job repository, collected into [`as_written.json`](as_written.json).

## 3. Short-budget sweep (90 demonstrations)

Each run trains for the stated number of gradient steps in total, with its own learning-rate schedule (cosine to zero at the run's last step; warm-up 10% of the budget, at most 500 steps), and is scored at its last step. 225 runs finished.

![Score at the last step against training budget, one line per condition](sweep.png)

Mean score at the last step over the finished seeds (number of seeds; lowest to highest):

| condition | 462 steps | 1,092 steps | 2,142 steps | 4,242 steps | 8,442 steps |
|---|---|---|---|---|---|
| random start | **0.135** (5; 0.12 to 0.15) | **0.247** (5; 0.21 to 0.27) | **0.230** (5; 0.17 to 0.27) | **0.526** (5; 0.46 to 0.58) | **0.883** (5; 0.84 to 0.94) |
| statistics start (no LLM) | **0.258** (5; 0.20 to 0.30) | **0.405** (5; 0.31 to 0.47) | **0.822** (5; 0.79 to 0.89) | **0.895** (5; 0.87 to 0.91) | **0.916** (5; 0.90 to 0.94) |
| statistics start on zeros (no LLM) | **0.108** (5; 0.09 to 0.12) | **0.147** (5; 0.11 to 0.17) | **0.165** (5; 0.14 to 0.18) | **0.174** (5; 0.15 to 0.19) | **0.182** (5; 0.16 to 0.21) |
| D: one shot, no tools | **0.245** (5; 0.11 to 0.32) | **0.289** (5; 0.25 to 0.35) | **0.419** (5; 0.23 to 0.81) | **0.864** (5; 0.79 to 0.90) | **0.907** (5; 0.88 to 0.94) |
| E: saw the demonstrations | **0.281** (5; 0.25 to 0.31) | **0.417** (5; 0.29 to 0.62) | **0.683** (5; 0.38 to 0.87) | **0.845** (5; 0.65 to 0.97) | **0.893** (5; 0.83 to 0.95) |
| C: probes | **0.225** (5; 0.11 to 0.27) | **0.317** (5; 0.22 to 0.49) | **0.798** (5; 0.61 to 0.87) | **0.902** (5; 0.88 to 0.93) | **0.902** (5; 0.85 to 0.95) |
| C, loss only: probes without task scores | **0.282** (5; 0.22 to 0.34) | **0.282** (5; 0.24 to 0.34) | **0.617** (5; 0.33 to 0.88) | **0.849** (5; 0.66 to 0.94) | **0.904** (5; 0.87 to 0.95) |
| B: run records | **0.291** (5; 0.22 to 0.34) | **0.568** (5; 0.36 to 0.82) | **0.826** (5; 0.68 to 0.94) | **0.909** (5; 0.86 to 0.95) | **0.922** (5; 0.87 to 0.95) |
| A: run records and probes | **0.290** (5; 0.22 to 0.42) | **0.480** (5; 0.25 to 0.78) | **0.761** (5; 0.65 to 0.87) | **0.898** (5; 0.88 to 0.93) | **0.917** (5; 0.90 to 0.92) |
| *random start in the full-length runs, read at the same step* |  |  | *0.277 (6)* | *0.711 (6)* | *0.892 (6)* |

One run per cell (score at the last step):

**462 steps**

| condition | seed 42 | seed 43 | seed 44 | seed 45 | seed 46 |
|---|---|---|---|---|---|
| random start | [0.134](pc_sb11_random_d90_s42/) | [0.134](pc_sb11_random_d90_s43/) | [0.118](pc_sb11_random_d90_s44/) | [0.154](pc_sb11_random_d90_s45/) | [0.133](pc_sb11_random_d90_s46/) |
| statistics start (no LLM) | [0.282](pc_sb11_written_sr_d90_s42/) | [0.291](pc_sb11_written_sr_d90_s43/) | [0.303](pc_sb11_written_sr_d90_s44/) | [0.202](pc_sb11_written_sr_d90_s45/) | [0.212](pc_sb11_written_sr_d90_s46/) |
| statistics start on zeros (no LLM) | [0.099](pc_sb11_written_s_d90_s42/) | [0.120](pc_sb11_written_s_d90_s43/) | [0.120](pc_sb11_written_s_d90_s44/) | [0.090](pc_sb11_written_s_d90_s45/) | [0.110](pc_sb11_written_s_d90_s46/) |
| D: one shot, no tools | [0.305](pc_sb11_written_d_d90_s42/) | [0.240](pc_w_sb11_written_d_d90_s43/) | [0.252](pc_w_sb11_written_d_d90_s44/) | [0.322](pc_w_sb11_written_d_d90_s45/) | [0.105](pc_w_sb11_written_d_d90_s46/) |
| E: saw the demonstrations | [0.295](pc_sb11_written_e_d90_s42/)‡ | [0.284](pc_w_sb11_written_e_d90_s43/)‡ | [0.265](pc_w_sb11_written_e_d90_s44/) | [0.253](pc_w_sb11_written_e_d90_s45/)‡ | [0.311](pc_w_sb11_written_e_d90_s46/) |
| C: probes | [0.267](pc_sb11_written_c_d90_s42/) | [0.110](pc_w_sb11_written_c_d90_s43/) | [0.255](pc_w_sb11_written_c_d90_s44/) | [0.247](pc_w_sb11_written_c_d90_s45/) | [0.247](pc_w_sb11_written_c_d90_s46/) |
| C, loss only: probes without task scores | [0.270](pc_sb11_written_cl_d90_s42/) | [0.286](pc_w_sb11_written_cl_d90_s43/) | [0.290](pc_w_sb11_written_cl_d90_s44/) | [0.340](pc_w_sb11_written_cl_d90_s45/) | [0.223](pc_w_sb11_written_cl_d90_s46/) |
| B: run records | [0.220](pc_sb11_written_b_d90_s42/) | [0.303](pc_w_sb11_written_b_d90_s43/) | [0.338](pc_w_sb11_written_b_d90_s44/) | [0.308](pc_w_sb11_written_b_d90_s45/) | [0.285](pc_w_sb11_written_b_d90_s46/) |
| A: run records and probes | [0.242](pc_sb11_written_a_d90_s42/)‡ | [0.419](pc_w_sb11_written_a_d90_s43/) | [0.314](pc_w_sb11_written_a_d90_s44/) | [0.260](pc_w_sb11_written_a_d90_s45/) | [0.216](pc_w_sb11_written_a_d90_s46/)‡ |

**1,092 steps**

| condition | seed 42 | seed 43 | seed 44 | seed 45 | seed 46 |
|---|---|---|---|---|---|
| random start | [0.213](pc_sb26_random_d90_s42/) | [0.248](pc_sb26_random_d90_s43/) | [0.267](pc_sb26_random_d90_s44/) | [0.262](pc_sb26_random_d90_s45/) | [0.247](pc_sb26_random_d90_s46/) |
| statistics start (no LLM) | [0.466](pc_sb26_written_sr_d90_s42/) | [0.370](pc_sb26_written_sr_d90_s43/) | [0.473](pc_sb26_written_sr_d90_s44/) | [0.403](pc_sb26_written_sr_d90_s45/) | [0.312](pc_sb26_written_sr_d90_s46/) |
| statistics start on zeros (no LLM) | [0.153](pc_sb26_written_s_d90_s42/) | [0.162](pc_sb26_written_s_d90_s43/) | [0.166](pc_sb26_written_s_d90_s44/) | [0.143](pc_sb26_written_s_d90_s45/) | [0.109](pc_sb26_written_s_d90_s46/) |
| D: one shot, no tools | [0.322](pc_sb26_written_d_d90_s42/) | [0.261](pc_w_sb26_written_d_d90_s43/) | [0.247](pc_w_sb26_written_d_d90_s44/) | [0.348](pc_w_sb26_written_d_d90_s45/) | [0.266](pc_w_sb26_written_d_d90_s46/) |
| E: saw the demonstrations | [0.285](pc_sb26_written_e_d90_s42/)‡ | [0.436](pc_w_sb26_written_e_d90_s43/)‡ | [0.416](pc_w_sb26_written_e_d90_s44/) | [0.616](pc_w_sb26_written_e_d90_s45/)‡ | [0.331](pc_w_sb26_written_e_d90_s46/) |
| C: probes | [0.347](pc_sb26_written_c_d90_s42/) | [0.224](pc_w_sb26_written_c_d90_s43/) | [0.243](pc_w_sb26_written_c_d90_s44/) | [0.489](pc_w_sb26_written_c_d90_s45/) | [0.284](pc_w_sb26_written_c_d90_s46/) |
| C, loss only: probes without task scores | [0.276](pc_sb26_written_cl_d90_s42/) | [0.338](pc_w_sb26_written_cl_d90_s43/) | [0.275](pc_w_sb26_written_cl_d90_s44/) | [0.244](pc_w_sb26_written_cl_d90_s45/) | [0.278](pc_w_sb26_written_cl_d90_s46/) |
| B: run records | [0.679](pc_sb26_written_b_d90_s42/) | [0.447](pc_w_sb26_written_b_d90_s43/) | [0.821](pc_w_sb26_written_b_d90_s44/) | [0.534](pc_w_sb26_written_b_d90_s45/) | [0.358](pc_w_sb26_written_b_d90_s46/) |
| A: run records and probes | [0.742](pc_sb26_written_a_d90_s42/)‡ | [0.779](pc_w_sb26_written_a_d90_s43/) | [0.336](pc_w_sb26_written_a_d90_s44/) | [0.294](pc_w_sb26_written_a_d90_s45/) | [0.250](pc_w_sb26_written_a_d90_s46/)‡ |

**2,142 steps**

| condition | seed 42 | seed 43 | seed 44 | seed 45 | seed 46 |
|---|---|---|---|---|---|
| random start | [0.227](pc_sb51_random_d90_s42/) | [0.224](pc_sb51_random_d90_s43/) | [0.261](pc_sb51_random_d90_s44/) | [0.269](pc_sb51_random_d90_s45/) | [0.169](pc_sb51_random_d90_s46/) |
| statistics start (no LLM) | [0.803](pc_sb51_written_sr_d90_s42/) | [0.810](pc_sb51_written_sr_d90_s43/) | [0.889](pc_sb51_written_sr_d90_s44/) | [0.823](pc_sb51_written_sr_d90_s45/) | [0.787](pc_sb51_written_sr_d90_s46/) |
| statistics start on zeros (no LLM) | [0.142](pc_sb51_written_s_d90_s42/) | [0.185](pc_sb51_written_s_d90_s43/) | [0.178](pc_sb51_written_s_d90_s44/) | [0.156](pc_sb51_written_s_d90_s45/) | [0.166](pc_sb51_written_s_d90_s46/) |
| D: one shot, no tools | [0.350](pc_sb51_written_d_d90_s42/) | [0.225](pc_w_sb51_written_d_d90_s43/) | [0.809](pc_w_sb51_written_d_d90_s44/) | [0.361](pc_w_sb51_written_d_d90_s45/) | [0.352](pc_w_sb51_written_d_d90_s46/) |
| E: saw the demonstrations | [0.380](pc_sb51_written_e_d90_s42/)‡ | [0.874](pc_w_sb51_written_e_d90_s43/)‡ | [0.813](pc_w_sb51_written_e_d90_s44/) | [0.867](pc_w_sb51_written_e_d90_s45/)‡ | [0.482](pc_w_sb51_written_e_d90_s46/) |
| C: probes | [0.869](pc_sb51_written_c_d90_s42/) | [0.612](pc_w_sb51_written_c_d90_s43/) | [0.816](pc_w_sb51_written_c_d90_s44/) | [0.859](pc_w_sb51_written_c_d90_s45/) | [0.834](pc_w_sb51_written_c_d90_s46/) |
| C, loss only: probes without task scores | [0.333](pc_sb51_written_cl_d90_s42/) | [0.884](pc_w_sb51_written_cl_d90_s43/) | [0.701](pc_w_sb51_written_cl_d90_s44/) | [0.494](pc_w_sb51_written_cl_d90_s45/) | [0.673](pc_w_sb51_written_cl_d90_s46/) |
| B: run records | [0.835](pc_sb51_written_b_d90_s42/) | [0.804](pc_w_sb51_written_b_d90_s43/) | [0.877](pc_w_sb51_written_b_d90_s44/) | [0.937](pc_w_sb51_written_b_d90_s45/) | [0.677](pc_w_sb51_written_b_d90_s46/) |
| A: run records and probes | [0.847](pc_sb51_written_a_d90_s42/)‡ | [0.871](pc_w_sb51_written_a_d90_s43/) | [0.791](pc_w_sb51_written_a_d90_s44/) | [0.647](pc_w_sb51_written_a_d90_s45/) | [0.649](pc_w_sb51_written_a_d90_s46/)‡ |

**4,242 steps**

| condition | seed 42 | seed 43 | seed 44 | seed 45 | seed 46 |
|---|---|---|---|---|---|
| random start | [0.576](pc_sb101_random_d90_s42/) | [0.489](pc_sb101_random_d90_s43/) | [0.457](pc_sb101_random_d90_s44/) | [0.538](pc_sb101_random_d90_s45/) | [0.569](pc_sb101_random_d90_s46/) |
| statistics start (no LLM) | [0.871](pc_sb101_written_sr_d90_s42/) | [0.898](pc_sb101_written_sr_d90_s43/) | [0.904](pc_sb101_written_sr_d90_s44/) | [0.913](pc_sb101_written_sr_d90_s45/) | [0.889](pc_sb101_written_sr_d90_s46/) |
| statistics start on zeros (no LLM) | [0.190](pc_sb101_written_s_d90_s42/) | [0.156](pc_sb101_written_s_d90_s43/) | [0.185](pc_sb101_written_s_d90_s44/) | [0.154](pc_sb101_written_s_d90_s45/) | [0.184](pc_sb101_written_s_d90_s46/) |
| D: one shot, no tools | [0.899](pc_sb101_written_d_d90_s42/) | [0.845](pc_w_sb101_written_d_d90_s43/) | [0.898](pc_w_sb101_written_d_d90_s44/) | [0.890](pc_w_sb101_written_d_d90_s45/) | [0.786](pc_w_sb101_written_d_d90_s46/) |
| E: saw the demonstrations | [0.654](pc_sb101_written_e_d90_s42/)‡ | [0.966](pc_w_sb101_written_e_d90_s43/)‡ | [0.895](pc_w_sb101_written_e_d90_s44/) | [0.893](pc_w_sb101_written_e_d90_s45/)‡ | [0.817](pc_w_sb101_written_e_d90_s46/) |
| C: probes | [0.881](pc_sb101_written_c_d90_s42/) | [0.893](pc_w_sb101_written_c_d90_s43/) | [0.919](pc_w_sb101_written_c_d90_s44/) | [0.887](pc_w_sb101_written_c_d90_s45/) | [0.929](pc_w_sb101_written_c_d90_s46/) |
| C, loss only: probes without task scores | [0.660](pc_sb101_written_cl_d90_s42/) | [0.887](pc_w_sb101_written_cl_d90_s43/) | [0.877](pc_w_sb101_written_cl_d90_s44/) | [0.881](pc_w_sb101_written_cl_d90_s45/) | [0.941](pc_w_sb101_written_cl_d90_s46/) |
| B: run records | [0.948](pc_sb101_written_b_d90_s42/) | [0.856](pc_w_sb101_written_b_d90_s43/) | [0.909](pc_w_sb101_written_b_d90_s44/) | [0.890](pc_w_sb101_written_b_d90_s45/) | [0.940](pc_w_sb101_written_b_d90_s46/) |
| A: run records and probes | [0.901](pc_sb101_written_a_d90_s42/)‡ | [0.883](pc_w_sb101_written_a_d90_s43/) | [0.898](pc_w_sb101_written_a_d90_s44/) | [0.876](pc_w_sb101_written_a_d90_s45/) | [0.933](pc_w_sb101_written_a_d90_s46/)‡ |

**8,442 steps**

| condition | seed 42 | seed 43 | seed 44 | seed 45 | seed 46 |
|---|---|---|---|---|---|
| random start | [0.940](pc_sb201_random_d90_s42/) | [0.870](pc_sb201_random_d90_s43/) | [0.840](pc_sb201_random_d90_s44/) | [0.866](pc_sb201_random_d90_s45/) | [0.900](pc_sb201_random_d90_s46/) |
| statistics start (no LLM) | [0.941](pc_sb201_written_sr_d90_s42/) | [0.896](pc_sb201_written_sr_d90_s43/) | [0.921](pc_sb201_written_sr_d90_s44/) | [0.909](pc_sb201_written_sr_d90_s45/) | [0.913](pc_sb201_written_sr_d90_s46/) |
| statistics start on zeros (no LLM) | [0.171](pc_sb201_written_s_d90_s42/) | [0.212](pc_sb201_written_s_d90_s43/) | [0.197](pc_sb201_written_s_d90_s44/) | [0.170](pc_sb201_written_s_d90_s45/) | [0.157](pc_sb201_written_s_d90_s46/) |
| D: one shot, no tools | [0.889](pc_sb201_written_d_d90_s42/) | [0.926](pc_w_sb201_written_d_d90_s43/) | [0.905](pc_w_sb201_written_d_d90_s44/) | [0.937](pc_w_sb201_written_d_d90_s45/) | [0.876](pc_w_sb201_written_d_d90_s46/) |
| E: saw the demonstrations | [0.833](pc_sb201_written_e_d90_s42/)‡ | [0.884](pc_w_sb201_written_e_d90_s43/)‡ | [0.948](pc_w_sb201_written_e_d90_s44/) | [0.882](pc_w_sb201_written_e_d90_s45/)‡ | [0.919](pc_w_sb201_written_e_d90_s46/) |
| C: probes | [0.896](pc_sb201_written_c_d90_s42/) | [0.846](pc_w_sb201_written_c_d90_s43/) | [0.930](pc_w_sb201_written_c_d90_s44/) | [0.948](pc_w_sb201_written_c_d90_s45/) | [0.890](pc_w_sb201_written_c_d90_s46/) |
| C, loss only: probes without task scores | [0.953](pc_sb201_written_cl_d90_s42/) | [0.913](pc_w_sb201_written_cl_d90_s43/) | [0.875](pc_w_sb201_written_cl_d90_s44/) | [0.884](pc_w_sb201_written_cl_d90_s45/) | [0.895](pc_w_sb201_written_cl_d90_s46/) |
| B: run records | [0.944](pc_sb201_written_b_d90_s42/) | [0.945](pc_w_sb201_written_b_d90_s43/) | [0.911](pc_w_sb201_written_b_d90_s44/) | [0.937](pc_w_sb201_written_b_d90_s45/) | [0.873](pc_w_sb201_written_b_d90_s46/) |
| A: run records and probes | [0.910](pc_sb201_written_a_d90_s42/)‡ | [0.925](pc_w_sb201_written_a_d90_s43/) | [0.924](pc_w_sb201_written_a_d90_s44/) | [0.902](pc_w_sb201_written_a_d90_s45/) | [0.923](pc_w_sb201_written_a_d90_s46/)‡ |

## 4. Side result: one written network trained on several seeds

Before 18 November each condition had a single written network, trained on several seeds. The spread below is the spread of training alone, the writer held fixed; these runs are not part of the tables above, except that each network's own seed (42 here) is also shown there.

Short-budget sweep, 90 demonstrations: mean score at the last step (number of seeds; lowest to highest):

| condition | 462 steps | 1,092 steps | 2,142 steps | 4,242 steps | 8,442 steps |
|---|---|---|---|---|---|
| statistics start (no LLM) | **0.258** (5; 0.20 to 0.30) | **0.405** (5; 0.31 to 0.47) | **0.822** (5; 0.79 to 0.89) | **0.895** (5; 0.87 to 0.91) | **0.916** (5; 0.90 to 0.94) |
| statistics start on zeros (no LLM) | **0.108** (5; 0.09 to 0.12) | **0.147** (5; 0.11 to 0.17) | **0.165** (5; 0.14 to 0.18) | **0.174** (5; 0.15 to 0.19) | **0.182** (5; 0.16 to 0.21) |
| D: one shot, no tools | **0.273** (5; 0.23 to 0.31) | **0.319** (5; 0.30 to 0.36) | **0.322** (5; 0.30 to 0.35) | **0.899** (1; 0.90 to 0.90) | **0.889** (1; 0.89 to 0.89) |
| E: saw the demonstrations | **0.290** (5; 0.27 to 0.31) | **0.305** (5; 0.24 to 0.36) | **0.347** (5; 0.31 to 0.38) | **0.654** (1; 0.65 to 0.65) | **0.833** (1; 0.83 to 0.83) |
| C: probes | **0.252** (5; 0.23 to 0.28) | **0.326** (5; 0.27 to 0.35) | **0.849** (5; 0.82 to 0.87) | **0.881** (1; 0.88 to 0.88) | **0.896** (1; 0.90 to 0.90) |
| C, loss only: probes without task scores | **0.270** (1; 0.27 to 0.27) | **0.276** (1; 0.28 to 0.28) | **0.333** (1; 0.33 to 0.33) | **0.660** (1; 0.66 to 0.66) | **0.953** (1; 0.95 to 0.95) |
| B: run records | **0.236** (5; 0.19 to 0.29) | **0.652** (5; 0.55 to 0.69) | **0.874** (5; 0.84 to 0.90) | **0.948** (1; 0.95 to 0.95) | **0.944** (1; 0.94 to 0.94) |
| A: run records and probes | **0.283** (5; 0.24 to 0.32) | **0.742** (5; 0.68 to 0.80) | **0.872** (5; 0.82 to 0.92) | **0.901** (1; 0.90 to 0.90) | **0.910** (1; 0.91 to 0.91) |

Full-length runs on a seed other than the network's own:

| run | condition | demos | seed | state | mean of last 10 evaluations |
|---|---|---|---|---|---|
| [ws17_written_d_d90_s43](ws17_written_d_d90_s43/) | D: one shot, no tools | 90 | 43 | completed | 0.933 |
| [ws17_written_c_d90_s43](ws17_written_c_d90_s43/) | C: probes | 90 | 43 | completed | 0.900 |
| [ws17_written_b_d90_s43](ws17_written_b_d90_s43/) | B: run records | 90 | 43 | completed | 0.920 |

## 5. Every run, one row each

<details><summary>Full-length runs</summary>

| run | condition | demos | seed | machine | state | steps done | planned | validation every (steps) | started (UTC) | record made (UTC) | wall h | restarts | first score | best | last | mean last 10 | steps to 0.9 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [a40_random_d90_s42](a40_random_d90_s42/) | random | 90 | 42 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-17 05:49 | 2026-11-18 21:10 | 38.38 | 0 | 0.116 | 0.932 | 0.893 | 0.894 | 14742 |
| [ws17_random_d90_s42](ws17_random_d90_s42/) | random | 90 | 42 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-17 05:33 | 2026-11-17 17:37 | 11.74 | 0 | 0.116 | 0.970 | 0.934 | 0.928 | 6342 |
| [ws17_random_d90_s43](ws17_random_d90_s43/) | random | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-17 05:33 | 2026-11-17 17:37 | 11.74 | 0 | 0.110 | 0.956 | 0.831 | 0.846 | 8442 |
| [a40_random_d90_s44](a40_random_d90_s44/) | random | 90 | 44 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-17 05:49 | 2026-11-18 21:10 | 38.45 | 0 | 0.124 | 0.940 | 0.891 | 0.893 | 12642 |
| [a40_random_d90_s45](a40_random_d90_s45/) | random | 90 | 45 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-17 05:49 | 2026-11-18 21:10 | 38.45 | 0 | 0.108 | 0.936 | 0.853 | 0.887 | 8442 |
| [a40_random_d90_s46](a40_random_d90_s46/) | random | 90 | 46 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-17 05:49 | 2026-11-18 21:10 | 38.36 | 0 | 0.125 | 0.949 | 0.897 | 0.899 | 10542 |
| [ws17_written_sr_d90_s42](ws17_written_sr_d90_s42/) | sr | 90 | 42 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-20 07:19 | 2026-11-20 19:05 | 11.10 | 0 | 0.111 | 0.961 | 0.923 | 0.923 | 4242 |
| [ws17_written_sr_d90_s43](ws17_written_sr_d90_s43/) | sr | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-20 18:28 | 2026-11-21 00:40 | 4.45 | 0 | 0.093 | 0.976 | 0.919 | 0.935 | 4242 |
| [a40_written_sr_d90_s44](a40_written_sr_d90_s44/) | sr | 90 | 44 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-20 19:25 | 2026-11-21 00:39 | 5.05 | 0 | 0.105 | 0.959 | 0.957 | 0.954 | 4242 |
| [a40_written_d_d90_s42](a40_written_d_d90_s42/) | d | 90 | 42 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-17 06:11 | 2026-11-19 02:52 | 39.13 | 0 | 0.102 | 0.972 | 0.918 | 0.912 | 4242 |
| [ws17_w_written_d_d90_s43](ws17_w_written_d_d90_s43/) | d | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-18 18:25 | 2026-11-19 09:08 | 8.84 | 0 | 0.171 | 0.944 | 0.821 | 0.824 | 4242 |
| [ws17_written_d_d90_s43](ws17_written_d_d90_s43/) | d | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-17 17:21 | 2026-11-18 03:05 | 9.70 | 0 | 0.100 | 0.957 | 0.946 | 0.933 | 8442 |
| [ws17_w_written_d_d90_s44](ws17_w_written_d_d90_s44/) | d | 90 | 44 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-18 19:47 | 2026-11-19 09:08 | 8.86 | 0 | 0.114 | 0.941 | 0.907 | 0.901 | 8442 |
| [ws17_written_e_d90_s42](ws17_written_e_d90_s42/) | e | 90 | 42 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-19 12:09 | 2026-11-20 04:37 | 8.86 | 0 | 0.291 | 0.903 | 0.846 | 0.860 | 153342 |
| [a40_w_written_e_d90_s43](a40_w_written_e_d90_s43/) | e | 90 | 43 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-18 21:27 | 2026-11-20 11:47 | 37.89 | 0 | 0.162 | 0.931 | 0.910 | 0.897 | 8442 |
| [a40_w_written_e_d90_s44](a40_w_written_e_d90_s44/) | e | 90 | 44 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-18 21:27 | 2026-11-20 11:47 | 37.88 | 0 | 0.104 | 0.999 | 0.957 | 0.956 | 6342 |
| [a40_written_c_d90_s42](a40_written_c_d90_s42/) | c | 90 | 42 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-17 09:57 | 2026-11-19 09:08 | 43.97 | 0 | 0.124 | 0.945 | 0.906 | 0.902 | 6342 |
| [ws17_w_written_c_d90_s43](ws17_w_written_c_d90_s43/) | c | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-19 13:33 | 2026-11-20 04:37 | 8.87 | 0 | 0.131 | 0.958 | 0.934 | 0.922 | 14742 |
| [ws17_written_c_d90_s43](ws17_written_c_d90_s43/) | c | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-18 03:04 | 2026-11-18 21:10 | 9.32 | 0 | 0.136 | 0.954 | 0.906 | 0.900 | 8442 |
| [a40_w_written_c_d90_s44](a40_w_written_c_d90_s44/) | c | 90 | 44 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-18 21:27 | 2026-11-20 11:46 | 37.79 | 0 | 0.127 | 0.957 | 0.916 | 0.905 | 14742 |
| [ws17_w_written_c_d90_s45](ws17_w_written_c_d90_s45/) | c | 90 | 45 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-19 21:01 | 2026-11-20 11:47 | 8.86 | 0 | 0.113 | 0.976 | 0.925 | 0.924 | 4242 |
| [a40_written_b_d90_s42](a40_written_b_d90_s42/) | b | 90 | 42 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-17 07:15 | 2026-11-19 02:52 | 40.99 | 0 | 0.123 | 0.953 | 0.893 | 0.890 | 10542 |
| [ws17_w_written_b_d90_s43](ws17_w_written_b_d90_s43/) | b | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-19 03:16 | 2026-11-20 04:37 | 8.88 | 0 | 0.141 | 0.975 | 0.918 | 0.939 | 6342 |
| [ws17_written_b_d90_s43](ws17_written_b_d90_s43/) | b | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-17 17:21 | 2026-11-18 03:05 | 9.70 | 0 | 0.128 | 0.958 | 0.922 | 0.920 | 10542 |
| [ws17_w_written_b_d90_s44](ws17_w_written_b_d90_s44/) | b | 90 | 44 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-19 04:39 | 2026-11-20 04:37 | 8.89 | 0 | 0.181 | 0.958 | 0.912 | 0.920 | 6342 |
| [a40_written_a_d90_s42](a40_written_a_d90_s42/) | a | 90 | 42 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-17 10:14 | 2026-11-19 09:08 | 44.05 | 0 | 0.120 | 0.959 | 0.956 | 0.949 | 4242 |
| [a40_w_written_a_d90_s43](a40_w_written_a_d90_s43/) | a | 90 | 43 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-19 11:06 | 2026-11-20 04:38 | 13.55 | 0 | 0.156 | 0.955 | 0.922 | 0.908 | 2142 |
| [a40_w_written_a_d90_s44](a40_w_written_a_d90_s44/) | a | 90 | 44 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-19 11:09 | 2026-11-20 04:38 | 13.54 | 0 | 0.415 | 0.979 | 0.935 | 0.951 | 4242 |
| [ws17_written_f_d90_s42](ws17_written_f_d90_s42/) | f | 90 | 42 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-19 22:26 | 2026-11-20 11:47 | 8.88 | 0 | 0.128 | 0.959 | 0.932 | 0.929 | 2142 |
| [ws17_w_written_f_d90_s43](ws17_w_written_f_d90_s43/) | f | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-21 06:24 | 2026-11-26 02:13 | 4.43 | 0 | 0.148 | 0.976 | 0.937 | 0.938 | 4242 |
| [ws17_w_written_f_d90_s44](ws17_w_written_f_d90_s44/) | f | 90 | 44 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-21 10:50 | 2026-11-26 02:13 | 4.43 | 0 | 0.430 | 0.978 | 0.957 | 0.951 | 8442 |
| [a40_written_p_d90_s42](a40_written_p_d90_s42/) | p | 90 | 42 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-17 11:05 | 2026-11-19 09:09 | 44.02 | 0 | 0.190 | 0.190 | 0.113 | 0.107 | not reached |
| [a40_w_written_p_d90_s43](a40_w_written_p_d90_s43/) | p | 90 | 43 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-19 00:16 | 2026-11-20 19:05 | 36.80 | 0 | 0.458 | 0.458 | 0.110 | 0.106 | not reached |
| [a40_w_written_p_d90_s44](a40_w_written_p_d90_s44/) | p | 90 | 44 | iris6 A40 | completed | 210000 | 210000 | 42 | 2026-11-19 04:21 | 2026-11-20 19:05 | 34.91 | 0 | 0.112 | 0.131 | 0.099 | 0.105 | not reached |
| [pc_random_d30_s42](pc_random_d30_s42/) | random | 30 | 42 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-17 12:22 | 2026-11-18 02:25 | 13.64 | 1 | 0.115 | 0.625 | 0.570 | 0.546 | not reached |
| [pc_random_d30_s43](pc_random_d30_s43/) | random | 30 | 43 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-17 12:22 | 2026-11-18 02:25 | 13.64 | 1 | 0.128 | 0.653 | 0.576 | 0.598 | not reached |
| [pc_random_d30_s44](pc_random_d30_s44/) | random | 30 | 44 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-17 12:22 | 2026-11-18 02:25 | 13.64 | 1 | 0.118 | 0.618 | 0.510 | 0.512 | not reached |
| [pc_w_written_d_d30_s42](pc_w_written_d_d30_s42/) | d | 30 | 42 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-20 08:05 | 2026-11-20 21:24 | 12.79 | 0 | 0.125 | 0.740 | 0.607 | 0.613 | not reached |
| [pc_w_written_d_d30_s43](pc_w_written_d_d30_s43/) | d | 30 | 43 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-20 09:00 | 2026-11-20 22:24 | 12.56 | 0 | 0.100 | 0.711 | 0.615 | 0.599 | not reached |
| [pc_w_written_d_d30_s44](pc_w_written_d_d30_s44/) | d | 30 | 44 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-20 09:11 | 2026-11-20 22:24 | 12.44 | 0 | 0.114 | 0.636 | 0.600 | 0.593 | not reached |
| [a40_w_written_e_d30_s42](a40_w_written_e_d30_s42/) | e | 30 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-19 09:37 | 2026-11-20 19:05 | 30.83 | 0 | 0.092 | 0.666 | 0.525 | 0.513 | not reached |
| [a40_w_written_e_d30_s43](a40_w_written_e_d30_s43/) | e | 30 | 43 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-19 22:03 | 2026-11-20 19:05 | 20.67 | 0 | 0.099 | 0.719 | 0.526 | 0.561 | not reached |
| [modal_written_e_d30_s44](modal_written_e_d30_s44/) | e | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 15:50 | 2026-11-17 20:46 | 4.87 | 0 | 0.104 | 0.616 | 0.479 | 0.500 | not reached |
| [modal_written_c_d30_s44](modal_written_c_d30_s44/) | c (90-demo network) | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 12:32 | 2026-11-17 20:33 | 4.89 | 0 | 0.108 | 0.672 | 0.566 | 0.567 | not reached |
| [a40_w_written_cm_d30_s42](a40_w_written_cm_d30_s42/) | cm | 30 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-20 01:33 | 2026-11-20 19:12 | 17.63 | 0 | 0.178 | 0.688 | 0.595 | 0.592 | not reached |
| [a40_w_written_cm_d30_s43](a40_w_written_cm_d30_s43/) | cm | 30 | 43 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-20 10:31 | 2026-11-20 19:01 | 5.67 | 0 | 0.088 | 0.695 | 0.547 | 0.552 | not reached |
| [ws17_written_cm_d30_s44](ws17_written_cm_d30_s44/) | cm | 30 | 44 | ws17 RTX A5000 | completed | 210000 | 210000 | 420 | 2026-11-18 03:04 | 2026-11-18 21:10 | 7.93 | 0 | 0.127 | 0.707 | 0.546 | 0.552 | not reached |
| [modal_written_b_d30_s44](modal_written_b_d30_s44/) | b (90-demo network) | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 12:32 | 2026-11-17 20:32 | 5.59 | 0 | 0.129 | 0.594 | 0.497 | 0.495 | not reached |
| [a40_w_written_bm_d30_s42](a40_w_written_bm_d30_s42/) | bm | 30 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-20 00:40 | 2026-11-20 19:01 | 11.54 | 0 | 0.129 | 0.703 | 0.516 | 0.501 | not reached |
| [a40_w_written_bm_d30_s43](a40_w_written_bm_d30_s43/) | bm | 30 | 43 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-20 00:43 | 2026-11-20 19:01 | 11.53 | 0 | 0.119 | 0.691 | 0.513 | 0.557 | not reached |
| [ws17_written_bm_d30_s44](ws17_written_bm_d30_s44/) | bm | 30 | 44 | ws17 RTX A5000 | completed | 210000 | 210000 | 420 | 2026-11-18 11:00 | 2026-11-18 21:10 | 7.41 | 0 | 0.094 | 0.651 | 0.540 | 0.535 | not reached |
| [modal_written_a_d30_s44](modal_written_a_d30_s44/) | a (90-demo network) | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 12:32 | 2026-11-17 20:32 | 5.62 | 0 | 0.105 | 0.626 | 0.495 | 0.497 | not reached |
| [ws17_w_written_am_d30_s42](ws17_w_written_am_d30_s42/) | am | 30 | 42 | ws17 RTX A5000 | completed | 210000 | 210000 | 420 | 2026-11-20 05:54 | 2026-11-20 19:05 | 10.44 | 0 | 0.548 | 0.684 | 0.548 | 0.531 | not reached |
| [ws17_w_written_am_d30_s43](ws17_w_written_am_d30_s43/) | am | 30 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 420 | 2026-11-20 07:11 | 2026-11-20 19:05 | 10.46 | 0 | 0.124 | 0.684 | 0.562 | 0.574 | not reached |
| [ws17_written_am_d30_s44](ws17_written_am_d30_s44/) | am | 30 | 44 | ws17 RTX A5000 | completed | 210000 | 210000 | 420 | 2026-11-18 12:24 | 2026-11-18 21:10 | 7.39 | 0 | 0.128 | 0.671 | 0.550 | 0.544 | not reached |
| [modal_written_f_d30_s44](modal_written_f_d30_s44/) | f (90-demo network) | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 15:50 | 2026-11-17 20:46 | 4.88 | 0 | 0.113 | 0.620 | 0.522 | 0.533 | not reached |
| [pc_w_written_fm_d30_s42](pc_w_written_fm_d30_s42/) | fm | 30 | 42 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-21 06:22 | 2026-11-21 19:49 | 12.96 | 0 | 0.120 | 0.640 | 0.561 | 0.565 | not reached |
| [pc_w_written_fm_d30_s43](pc_w_written_fm_d30_s43/) | fm | 30 | 43 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-21 06:22 | 2026-11-21 19:49 | 12.97 | 0 | 0.096 | 0.664 | 0.549 | 0.559 | not reached |
| [pc_w_written_fm_d30_s44](pc_w_written_fm_d30_s44/) | fm | 30 | 44 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-21 06:22 | 2026-11-21 19:49 | 12.96 | 0 | 0.128 | 0.722 | 0.646 | 0.611 | not reached |
| [a40_w_written_p_d30_s42](a40_w_written_p_d30_s42/) | p | 30 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-19 09:37 | 2026-11-20 19:05 | 30.83 | 0 | 0.232 | 0.232 | 0.115 | 0.107 | not reached |
| [a40_w_written_p_d30_s43](a40_w_written_p_d30_s43/) | p | 30 | 43 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-19 09:37 | 2026-11-20 19:05 | 30.83 | 0 | 0.639 | 0.639 | 0.100 | 0.104 | not reached |
| [modal_written_p_d30_s44](modal_written_p_d30_s44/) | p | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 12:31 | 2026-11-17 17:39 | 4.92 | 1 | 0.220 | 0.220 | 0.107 | 0.098 | not reached |
| [a40_random_d10_s42](a40_random_d10_s42/) | random | 10 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-17 12:38 | 2026-11-19 09:08 | 39.63 | 0 | 0.118 | 0.421 | 0.289 | 0.301 | not reached |
| [pc_random_d10_s42](pc_random_d10_s42/) | random | 10 | 42 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-21 19:20 | 2026-11-22 09:02 | 13.09 | 0 | 0.118 | 0.391 | 0.271 | 0.280 | not reached |
| [a40_random_d10_s43](a40_random_d10_s43/) | random | 10 | 43 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-17 12:38 | 2026-11-19 09:08 | 39.65 | 0 | 0.113 | 0.386 | 0.312 | 0.317 | not reached |
| [pc_random_d10_s43](pc_random_d10_s43/) | random | 10 | 43 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-21 19:20 | 2026-11-22 09:02 | 13.09 | 0 | 0.113 | 0.392 | 0.310 | 0.312 | not reached |
| [a40_random_d10_s44](a40_random_d10_s44/) | random | 10 | 44 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-17 12:38 | 2026-11-19 09:08 | 39.65 | 0 | 0.123 | 0.442 | 0.332 | 0.328 | not reached |
| [pc_random_d10_s44](pc_random_d10_s44/) | random | 10 | 44 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-21 19:20 | 2026-11-22 09:02 | 13.08 | 0 | 0.123 | 0.437 | 0.317 | 0.321 | not reached |
| [a40_w_written_d_d10_s42](a40_w_written_d_d10_s42/) | d | 10 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-18 23:16 | 2026-11-20 04:38 | 11.82 | 0 | 0.187 | 0.514 | 0.306 | 0.308 | not reached |
| [a40_written_d_d10_s42](a40_written_d_d10_s42/) | d | 10 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-17 13:27 | 2026-11-19 09:08 | 39.60 | 0 | 0.092 | 0.440 | 0.333 | 0.329 | not reached |
| [a40_w_written_d_d10_s43](a40_w_written_d_d10_s43/) | d | 10 | 43 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-18 23:19 | 2026-11-20 04:39 | 11.86 | 0 | 0.097 | 0.418 | 0.334 | 0.331 | not reached |
| [a40_w_written_d_d10_s44](a40_w_written_d_d10_s44/) | d | 10 | 44 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-18 23:19 | 2026-11-20 04:39 | 11.80 | 0 | 0.084 | 0.503 | 0.292 | 0.292 | not reached |
| [a40_written_e_d10_s42](a40_written_e_d10_s42/) | e | 10 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-18 11:20 | 2026-11-19 02:51 | 11.97 | 0 | 0.103 | 0.441 | 0.346 | 0.345 | not reached |
| [a40_w_written_e_d10_s43](a40_w_written_e_d10_s43/) | e | 10 | 43 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-18 21:27 | 2026-11-20 11:46 | 32.62 | 0 | 0.096 | 0.557 | 0.416 | 0.424 | not reached |
| [a40_w_written_e_d10_s44](a40_w_written_e_d10_s44/) | e | 10 | 44 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-18 21:27 | 2026-11-20 11:47 | 32.64 | 0 | 0.133 | 0.491 | 0.345 | 0.361 | not reached |
| [a40_written_cm_d10_s42](a40_written_cm_d10_s42/) | cm | 10 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-18 11:20 | 2026-11-19 02:51 | 11.92 | 0 | 0.104 | 0.542 | 0.357 | 0.345 | not reached |
| [a40_w_written_cm_d10_s43](a40_w_written_cm_d10_s43/) | cm | 10 | 43 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-19 11:11 | 2026-11-20 04:38 | 11.62 | 0 | 0.082 | 0.451 | 0.326 | 0.333 | not reached |
| [a40_w_written_cm_d10_s44](a40_w_written_cm_d10_s44/) | cm | 10 | 44 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-19 22:49 | 2026-11-20 11:46 | 11.69 | 0 | 0.177 | 0.527 | 0.302 | 0.313 | not reached |
| [a40_written_b_d10_s42](a40_written_b_d10_s42/) | b (90-demo network) | 10 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-17 13:27 | 2026-11-19 09:08 | 39.63 | 0 | 0.092 | 0.462 | 0.363 | 0.358 | not reached |
| [pc_w_written_bm_d10_s42](pc_w_written_bm_d10_s42/) | bm | 10 | 42 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-22 09:04 | 2026-11-23 00:16 | 14.64 | 0 | 0.117 | 0.347 | 0.256 | 0.280 | not reached |
| [pc_w_written_bm_d10_s43](pc_w_written_bm_d10_s43/) | bm | 10 | 43 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-22 09:07 | 2026-11-23 00:17 | 14.68 | 0 | 0.116 | 0.364 | 0.293 | 0.307 | not reached |
| [pc_w_written_bm_d10_s44](pc_w_written_bm_d10_s44/) | bm | 10 | 44 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-22 09:14 | 2026-11-23 00:17 | 14.77 | 0 | 0.125 | 0.393 | 0.324 | 0.317 | not reached |
| [pc_w_written_am_d10_s42](pc_w_written_am_d10_s42/) | am | 10 | 42 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-22 23:43 | 2026-11-23 12:49 | 13.07 | 0 | 0.119 | 0.319 | 0.263 | 0.271 | not reached |
| [pc_w_written_am_d10_s43](pc_w_written_am_d10_s43/) | am | 10 | 43 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-22 23:48 | 2026-11-23 12:52 | 13.03 | 0 | 0.238 | 0.531 | 0.336 | 0.332 | not reached |
| [pc_w_written_am_d10_s44](pc_w_written_am_d10_s44/) | am | 10 | 44 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-23 00:00 | 2026-11-23 12:56 | 12.89 | 0 | 0.126 | 0.356 | 0.271 | 0.262 | not reached |
| [pc_w_written_fm_d10_s42](pc_w_written_fm_d10_s42/) | fm | 10 | 42 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-24 07:30 | 2026-11-24 20:33 | 13.03 | 0 | 0.118 | 0.481 | 0.338 | 0.345 | not reached |
| [pc_w_written_fm_d10_s43](pc_w_written_fm_d10_s43/) | fm | 10 | 43 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-24 07:30 | 2026-11-24 20:33 | 13.03 | 0 | 0.259 | 0.610 | 0.423 | 0.423 | not reached |
| [pc_w_written_fm_d10_s44](pc_w_written_fm_d10_s44/) | fm | 10 | 44 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-24 07:25 | 2026-11-24 20:18 | 12.86 | 0 | 0.170 | 0.370 | 0.316 | 0.302 | not reached |
| [a40_written_p_d10_s42](a40_written_p_d10_s42/) | p | 10 | 42 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-18 11:20 | 2026-11-19 02:51 | 11.97 | 0 | 0.230 | 0.230 | 0.100 | 0.109 | not reached |
| [a40_w_written_p_d10_s43](a40_w_written_p_d10_s43/) | p | 10 | 43 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-19 09:21 | 2026-11-20 19:05 | 30.98 | 0 | 0.155 | 0.155 | 0.124 | 0.126 | not reached |
| [a40_w_written_p_d10_s44](a40_w_written_p_d10_s44/) | p | 10 | 44 | iris6 A40 | completed | 210000 | 210000 | 420 | 2026-11-19 09:21 | 2026-11-20 19:05 | 31.04 | 0 | 0.351 | 0.351 | 0.130 | 0.122 | not reached |

</details>

<details><summary>Short-budget sweep runs</summary>

| run | condition | seed | budget (steps) | warm-up (steps) | evaluation every (steps) | machine | state | steps done | started (UTC) | wall min | restarts | first score | best | score at last step |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [pc_sb101_random_d90_s42](pc_sb101_random_d90_s42/) | random | 42 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 08:37 | 51.2 | 0 | 0.113 | 0.576 | 0.576 |
| [pc_sb11_random_d90_s42](pc_sb11_random_d90_s42/) | random | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:14 | 3.9 | 0 | 0.122 | 0.159 | 0.134 |
| [pc_sb201_random_d90_s42](pc_sb201_random_d90_s42/) | random | 42 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 15:18 | 75.1 | 0 | 0.115 | 0.940 | 0.940 |
| [pc_sb26_random_d90_s42](pc_sb26_random_d90_s42/) | random | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 02:56 | 13.4 | 0 | 0.121 | 0.260 | 0.213 |
| [pc_sb51_random_d90_s42](pc_sb51_random_d90_s42/) | random | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 04:32 | 34.6 | 0 | 0.106 | 0.254 | 0.227 |
| [pc_sb101_random_d90_s43](pc_sb101_random_d90_s43/) | random | 43 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 14:30 | 37.8 | 0 | 0.111 | 0.489 | 0.489 |
| [pc_sb11_random_d90_s43](pc_sb11_random_d90_s43/) | random | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:19 | 4.7 | 0 | 0.116 | 0.134 | 0.134 |
| [pc_sb201_random_d90_s43](pc_sb201_random_d90_s43/) | random | 43 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 17:01 | 75.0 | 0 | 0.114 | 0.929 | 0.870 |
| [pc_sb26_random_d90_s43](pc_sb26_random_d90_s43/) | random | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:14 | 10.0 | 0 | 0.111 | 0.285 | 0.248 |
| [pc_sb51_random_d90_s43](pc_sb51_random_d90_s43/) | random | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 05:22 | 19.4 | 0 | 0.122 | 0.296 | 0.224 |
| [pc_sb101_random_d90_s44](pc_sb101_random_d90_s44/) | random | 44 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 14:40 | 38.0 | 0 | 0.114 | 0.536 | 0.457 |
| [pc_sb11_random_d90_s44](pc_sb11_random_d90_s44/) | random | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:28 | 5.0 | 0 | 0.115 | 0.122 | 0.118 |
| [pc_sb201_random_d90_s44](pc_sb201_random_d90_s44/) | random | 44 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 17:49 | 75.0 | 0 | 0.125 | 0.870 | 0.840 |
| [pc_sb26_random_d90_s44](pc_sb26_random_d90_s44/) | random | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:32 | 10.2 | 0 | 0.107 | 0.267 | 0.267 |
| [pc_sb51_random_d90_s44](pc_sb51_random_d90_s44/) | random | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 06:57 | 19.5 | 0 | 0.114 | 0.266 | 0.261 |
| [pc_sb101_random_d90_s45](pc_sb101_random_d90_s45/) | random | 45 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 15:06 | 38.0 | 0 | 0.101 | 0.538 | 0.538 |
| [pc_sb11_random_d90_s45](pc_sb11_random_d90_s45/) | random | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:39 | 5.0 | 0 | 0.099 | 0.154 | 0.154 |
| [pc_sb201_random_d90_s45](pc_sb201_random_d90_s45/) | random | 45 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 18:15 | 94.6 | 0 | 0.107 | 0.906 | 0.866 |
| [pc_sb26_random_d90_s45](pc_sb26_random_d90_s45/) | random | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:54 | 12.6 | 0 | 0.101 | 0.294 | 0.262 |
| [pc_sb51_random_d90_s45](pc_sb51_random_d90_s45/) | random | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 07:27 | 19.3 | 0 | 0.113 | 0.293 | 0.269 |
| [pc_sb101_random_d90_s46](pc_sb101_random_d90_s46/) | random | 46 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 15:08 | 37.8 | 0 | 0.123 | 0.569 | 0.569 |
| [pc_sb11_random_d90_s46](pc_sb11_random_d90_s46/) | random | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:45 | 5.0 | 0 | 0.136 | 0.136 | 0.133 |
| [pc_sb201_random_d90_s46](pc_sb201_random_d90_s46/) | random | 46 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 18:16 | 96.6 | 0 | 0.125 | 0.901 | 0.900 |
| [pc_sb26_random_d90_s46](pc_sb26_random_d90_s46/) | random | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:11 | 10.0 | 0 | 0.127 | 0.247 | 0.247 |
| [pc_sb51_random_d90_s46](pc_sb51_random_d90_s46/) | random | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 08:05 | 19.4 | 0 | 0.143 | 0.291 | 0.169 |
| [pc_sb101_written_sr_d90_s42](pc_sb101_written_sr_d90_s42/) | sr | 42 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-20 03:52 | 39.5 | 0 | 0.110 | 0.966 | 0.871 |
| [pc_sb11_written_sr_d90_s42](pc_sb11_written_sr_d90_s42/) | sr | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 22:42 | 10.0 | 0 | 0.114 | 0.282 | 0.282 |
| [pc_sb201_written_sr_d90_s42](pc_sb201_written_sr_d90_s42/) | sr | 42 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 05:46 | 99.1 | 0 | 0.111 | 0.951 | 0.941 |
| [pc_sb26_written_sr_d90_s42](pc_sb26_written_sr_d90_s42/) | sr | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 23:11 | 20.0 | 0 | 0.114 | 0.466 | 0.466 |
| [pc_sb51_written_sr_d90_s42](pc_sb51_written_sr_d90_s42/) | sr | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 23:40 | 31.8 | 0 | 0.110 | 0.803 | 0.803 |
| [pc_sb101_written_sr_d90_s43](pc_sb101_written_sr_d90_s43/) | sr | 43 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-20 04:01 | 48.2 | 0 | 0.103 | 0.924 | 0.898 |
| [pc_sb11_written_sr_d90_s43](pc_sb11_written_sr_d90_s43/) | sr | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 22:53 | 10.3 | 0 | 0.119 | 0.291 | 0.291 |
| [pc_sb201_written_sr_d90_s43](pc_sb201_written_sr_d90_s43/) | sr | 43 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 06:02 | 92.8 | 0 | 0.093 | 0.947 | 0.896 |
| [pc_sb26_written_sr_d90_s43](pc_sb26_written_sr_d90_s43/) | sr | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 23:12 | 19.6 | 0 | 0.113 | 0.399 | 0.370 |
| [pc_sb51_written_sr_d90_s43](pc_sb51_written_sr_d90_s43/) | sr | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 23:51 | 27.0 | 0 | 0.113 | 0.810 | 0.810 |
| [pc_sb101_written_sr_d90_s44](pc_sb101_written_sr_d90_s44/) | sr | 44 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-20 04:32 | 72.8 | 0 | 0.105 | 0.922 | 0.904 |
| [pc_sb11_written_sr_d90_s44](pc_sb11_written_sr_d90_s44/) | sr | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 23:01 | 8.9 | 0 | 0.101 | 0.303 | 0.303 |
| [pc_sb201_written_sr_d90_s44](pc_sb201_written_sr_d90_s44/) | sr | 44 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 06:34 | 90.4 | 0 | 0.105 | 0.963 | 0.921 |
| [pc_sb26_written_sr_d90_s44](pc_sb26_written_sr_d90_s44/) | sr | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 23:21 | 18.5 | 0 | 0.097 | 0.473 | 0.473 |
| [pc_sb51_written_sr_d90_s44](pc_sb51_written_sr_d90_s44/) | sr | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 23:52 | 26.4 | 0 | 0.104 | 0.889 | 0.889 |
| [pc_sb101_written_sr_d90_s45](pc_sb101_written_sr_d90_s45/) | sr | 45 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-20 04:50 | 71.6 | 0 | 0.093 | 0.958 | 0.913 |
| [pc_sb11_written_sr_d90_s45](pc_sb11_written_sr_d90_s45/) | sr | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 23:03 | 8.8 | 0 | 0.094 | 0.202 | 0.202 |
| [pc_sb201_written_sr_d90_s45](pc_sb201_written_sr_d90_s45/) | sr | 45 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 07:25 | 94.8 | 0 | 0.094 | 0.949 | 0.909 |
| [pc_sb26_written_sr_d90_s45](pc_sb26_written_sr_d90_s45/) | sr | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 23:32 | 18.7 | 0 | 0.096 | 0.403 | 0.403 |
| [pc_sb51_written_sr_d90_s45](pc_sb51_written_sr_d90_s45/) | sr | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-20 00:12 | 19.0 | 0 | 0.095 | 0.824 | 0.823 |
| [pc_sb101_written_sr_d90_s46](pc_sb101_written_sr_d90_s46/) | sr | 46 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-20 05:35 | 58.5 | 0 | 0.108 | 0.946 | 0.889 |
| [pc_sb11_written_sr_d90_s46](pc_sb11_written_sr_d90_s46/) | sr | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 23:11 | 10.2 | 0 | 0.098 | 0.212 | 0.212 |
| [pc_sb201_written_sr_d90_s46](pc_sb201_written_sr_d90_s46/) | sr | 46 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 07:35 | 96.3 | 0 | 0.107 | 0.966 | 0.913 |
| [pc_sb26_written_sr_d90_s46](pc_sb26_written_sr_d90_s46/) | sr | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 23:32 | 19.0 | 0 | 0.102 | 0.312 | 0.312 |
| [pc_sb51_written_sr_d90_s46](pc_sb51_written_sr_d90_s46/) | sr | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-20 00:18 | 18.9 | 0 | 0.100 | 0.846 | 0.787 |
| [pc_sb101_written_s_d90_s42](pc_sb101_written_s_d90_s42/) | s | 42 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 18:40 | 38.6 | 0 | 0.113 | 0.200 | 0.190 |
| [pc_sb11_written_s_d90_s42](pc_sb11_written_s_d90_s42/) | s | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 12:06 | 5.1 | 0 | 0.111 | 0.120 | 0.099 |
| [pc_sb201_written_s_d90_s42](pc_sb201_written_s_d90_s42/) | s | 42 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 19:58 | 75.3 | 0 | 0.113 | 0.238 | 0.171 |
| [pc_sb26_written_s_d90_s42](pc_sb26_written_s_d90_s42/) | s | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 12:18 | 10.2 | 0 | 0.114 | 0.153 | 0.153 |
| [pc_sb51_written_s_d90_s42](pc_sb51_written_s_d90_s42/) | s | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 12:34 | 19.8 | 0 | 0.113 | 0.171 | 0.142 |
| [pc_sb101_written_s_d90_s43](pc_sb101_written_s_d90_s43/) | s | 43 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 18:47 | 38.4 | 0 | 0.096 | 0.211 | 0.156 |
| [pc_sb11_written_s_d90_s43](pc_sb11_written_s_d90_s43/) | s | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 12:07 | 5.1 | 0 | 0.097 | 0.120 | 0.120 |
| [pc_sb201_written_s_d90_s43](pc_sb201_written_s_d90_s43/) | s | 43 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 20:04 | 75.1 | 0 | 0.096 | 0.218 | 0.212 |
| [pc_sb26_written_s_d90_s43](pc_sb26_written_s_d90_s43/) | s | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 12:20 | 10.3 | 0 | 0.096 | 0.162 | 0.162 |
| [pc_sb51_written_s_d90_s43](pc_sb51_written_s_d90_s43/) | s | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 12:39 | 19.7 | 0 | 0.096 | 0.185 | 0.185 |
| [pc_sb101_written_s_d90_s44](pc_sb101_written_s_d90_s44/) | s | 44 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 19:19 | 38.3 | 0 | 0.094 | 0.216 | 0.185 |
| [pc_sb11_written_s_d90_s44](pc_sb11_written_s_d90_s44/) | s | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 12:12 | 5.0 | 0 | 0.095 | 0.120 | 0.120 |
| [pc_sb201_written_s_d90_s44](pc_sb201_written_s_d90_s44/) | s | 44 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 20:24 | 75.2 | 0 | 0.096 | 0.249 | 0.197 |
| [pc_sb26_written_s_d90_s44](pc_sb26_written_s_d90_s44/) | s | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 12:23 | 10.4 | 0 | 0.097 | 0.166 | 0.166 |
| [pc_sb51_written_s_d90_s44](pc_sb51_written_s_d90_s44/) | s | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 12:41 | 19.7 | 0 | 0.095 | 0.178 | 0.178 |
| [pc_sb101_written_s_d90_s45](pc_sb101_written_s_d90_s45/) | s | 45 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 19:25 | 38.1 | 0 | 0.090 | 0.237 | 0.154 |
| [pc_sb11_written_s_d90_s45](pc_sb11_written_s_d90_s45/) | s | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 12:13 | 4.9 | 0 | 0.089 | 0.096 | 0.090 |
| [pc_sb201_written_s_d90_s45](pc_sb201_written_s_d90_s45/) | s | 45 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 21:13 | 107.1 | 0 | 0.090 | 0.227 | 0.170 |
| [pc_sb26_written_s_d90_s45](pc_sb26_written_s_d90_s45/) | s | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 12:28 | 10.3 | 0 | 0.089 | 0.145 | 0.143 |
| [pc_sb51_written_s_d90_s45](pc_sb51_written_s_d90_s45/) | s | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 12:54 | 19.4 | 0 | 0.090 | 0.177 | 0.156 |
| [pc_sb101_written_s_d90_s46](pc_sb101_written_s_d90_s46/) | s | 46 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 19:46 | 38.2 | 0 | 0.104 | 0.261 | 0.184 |
| [pc_sb11_written_s_d90_s46](pc_sb11_written_s_d90_s46/) | s | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 12:17 | 4.9 | 0 | 0.106 | 0.117 | 0.110 |
| [pc_sb201_written_s_d90_s46](pc_sb201_written_s_d90_s46/) | s | 46 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 21:19 | 111.3 | 0 | 0.104 | 0.243 | 0.157 |
| [pc_sb26_written_s_d90_s46](pc_sb26_written_s_d90_s46/) | s | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 12:30 | 10.3 | 0 | 0.107 | 0.143 | 0.109 |
| [pc_sb51_written_s_d90_s46](pc_sb51_written_s_d90_s46/) | s | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 12:59 | 19.1 | 0 | 0.104 | 0.172 | 0.166 |
| [pc_sb101_written_d_d90_s42](pc_sb101_written_d_d90_s42/) | d | 42 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 08:44 | 57.7 | 0 | 0.102 | 0.908 | 0.899 |
| [pc_sb11_written_d_d90_s42](pc_sb11_written_d_d90_s42/) | d | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:13 | 4.4 | 0 | 0.112 | 0.305 | 0.305 |
| [pc_sb201_written_d_d90_s42](pc_sb201_written_d_d90_s42/) | d | 42 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 15:44 | 75.1 | 0 | 0.102 | 0.926 | 0.889 |
| [pc_sb26_written_d_d90_s42](pc_sb26_written_d_d90_s42/) | d | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 02:56 | 13.4 | 0 | 0.109 | 0.338 | 0.322 |
| [pc_sb51_written_d_d90_s42](pc_sb51_written_d_d90_s42/) | d | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 04:50 | 30.7 | 0 | 0.104 | 0.356 | 0.350 |
| [pc_sb11_written_d_d90_s43](pc_sb11_written_d_d90_s43/) | d | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:23 | 4.9 | 0 | 0.113 | 0.234 | 0.234 |
| [pc_sb26_written_d_d90_s43](pc_sb26_written_d_d90_s43/) | d | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:21 | 10.1 | 0 | 0.103 | 0.404 | 0.361 |
| [pc_sb51_written_d_d90_s43](pc_sb51_written_d_d90_s43/) | d | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 05:31 | 19.2 | 0 | 0.102 | 0.392 | 0.298 |
| [pc_w_sb101_written_d_d90_s43](pc_w_sb101_written_d_d90_s43/) | d | 43 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 21:16 | 64.0 | 0 | 0.196 | 0.854 | 0.845 |
| [pc_w_sb11_written_d_d90_s43](pc_w_sb11_written_d_d90_s43/) | d | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 09:42 | 8.9 | 0 | 0.199 | 0.240 | 0.240 |
| [pc_w_sb201_written_d_d90_s43](pc_w_sb201_written_d_d90_s43/) | d | 43 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 22:37 | 90.9 | 0 | 0.182 | 0.948 | 0.926 |
| [pc_w_sb26_written_d_d90_s43](pc_w_sb26_written_d_d90_s43/) | d | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 09:55 | 18.6 | 0 | 0.193 | 0.319 | 0.261 |
| [pc_w_sb51_written_d_d90_s43](pc_w_sb51_written_d_d90_s43/) | d | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 10:20 | 35.4 | 0 | 0.203 | 0.319 | 0.225 |
| [pc_sb11_written_d_d90_s44](pc_sb11_written_d_d90_s44/) | d | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:28 | 5.0 | 0 | 0.116 | 0.289 | 0.289 |
| [pc_sb26_written_d_d90_s44](pc_sb26_written_d_d90_s44/) | d | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:35 | 10.2 | 0 | 0.104 | 0.363 | 0.314 |
| [pc_sb51_written_d_d90_s44](pc_sb51_written_d_d90_s44/) | d | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 07:06 | 19.3 | 0 | 0.102 | 0.374 | 0.336 |
| [pc_w_sb101_written_d_d90_s44](pc_w_sb101_written_d_d90_s44/) | d | 44 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 22:15 | 62.4 | 0 | 0.114 | 0.931 | 0.898 |
| [pc_w_sb11_written_d_d90_s44](pc_w_sb11_written_d_d90_s44/) | d | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 09:46 | 9.0 | 0 | 0.124 | 0.252 | 0.252 |
| [pc_w_sb201_written_d_d90_s44](pc_w_sb201_written_d_d90_s44/) | d | 44 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 23:17 | 97.9 | 0 | 0.114 | 0.966 | 0.905 |
| [pc_w_sb26_written_d_d90_s44](pc_w_sb26_written_d_d90_s44/) | d | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 10:00 | 18.9 | 0 | 0.124 | 0.312 | 0.247 |
| [pc_w_sb51_written_d_d90_s44](pc_w_sb51_written_d_d90_s44/) | d | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 10:33 | 36.5 | 0 | 0.114 | 0.809 | 0.809 |
| [pc_sb11_written_d_d90_s45](pc_sb11_written_d_d90_s45/) | d | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:39 | 5.0 | 0 | 0.101 | 0.285 | 0.285 |
| [pc_sb26_written_d_d90_s45](pc_sb26_written_d_d90_s45/) | d | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:55 | 12.0 | 0 | 0.098 | 0.318 | 0.298 |
| [pc_sb51_written_d_d90_s45](pc_sb51_written_d_d90_s45/) | d | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 07:37 | 19.5 | 0 | 0.095 | 0.385 | 0.300 |
| [pc_w_sb101_written_d_d90_s45](pc_w_sb101_written_d_d90_s45/) | d | 45 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 22:20 | 60.5 | 0 | 0.102 | 0.940 | 0.890 |
| [pc_w_sb11_written_d_d90_s45](pc_w_sb11_written_d_d90_s45/) | d | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 09:51 | 8.7 | 0 | 0.119 | 0.322 | 0.322 |
| [pc_w_sb201_written_d_d90_s45](pc_w_sb201_written_d_d90_s45/) | d | 45 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 23:21 | 101.5 | 0 | 0.104 | 0.965 | 0.937 |
| [pc_w_sb26_written_d_d90_s45](pc_w_sb26_written_d_d90_s45/) | d | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 10:14 | 18.4 | 0 | 0.099 | 0.348 | 0.348 |
| [pc_w_sb51_written_d_d90_s45](pc_w_sb51_written_d_d90_s45/) | d | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 10:35 | 36.5 | 0 | 0.097 | 0.379 | 0.361 |
| [pc_sb11_written_d_d90_s46](pc_sb11_written_d_d90_s46/) | d | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:50 | 5.6 | 0 | 0.101 | 0.253 | 0.253 |
| [pc_sb26_written_d_d90_s46](pc_sb26_written_d_d90_s46/) | d | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:17 | 11.7 | 0 | 0.097 | 0.425 | 0.302 |
| [pc_sb51_written_d_d90_s46](pc_sb51_written_d_d90_s46/) | d | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 08:06 | 19.4 | 0 | 0.093 | 0.382 | 0.325 |
| [pc_w_sb101_written_d_d90_s46](pc_w_sb101_written_d_d90_s46/) | d | 46 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 00:08 | 70.4 | 0 | 0.110 | 0.793 | 0.786 |
| [pc_w_sb11_written_d_d90_s46](pc_w_sb11_written_d_d90_s46/) | d | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 10:55 | 9.5 | 0 | 0.103 | 0.105 | 0.105 |
| [pc_w_sb201_written_d_d90_s46](pc_w_sb201_written_d_d90_s46/) | d | 46 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 00:56 | 136.2 | 0 | 0.110 | 0.921 | 0.876 |
| [pc_w_sb26_written_d_d90_s46](pc_w_sb26_written_d_d90_s46/) | d | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 11:05 | 19.1 | 0 | 0.104 | 0.266 | 0.266 |
| [pc_w_sb51_written_d_d90_s46](pc_w_sb51_written_d_d90_s46/) | d | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 11:10 | 34.9 | 0 | 0.106 | 0.352 | 0.352 |
| [pc_sb101_written_e_d90_s42](pc_sb101_written_e_d90_s42/) | e | 42 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 19:05 | 68.7 | 0 | 0.296 | 0.674 | 0.654 |
| [pc_sb11_written_e_d90_s42](pc_sb11_written_e_d90_s42/) | e | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 05:51 | 5.2 | 0 | 0.287 | 0.313 | 0.295 |
| [pc_sb201_written_e_d90_s42](pc_sb201_written_e_d90_s42/) | e | 42 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 20:13 | 121.4 | 0 | 0.311 | 0.905 | 0.833 |
| [pc_sb26_written_e_d90_s42](pc_sb26_written_e_d90_s42/) | e | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 06:05 | 10.1 | 0 | 0.302 | 0.373 | 0.285 |
| [pc_sb51_written_e_d90_s42](pc_sb51_written_e_d90_s42/) | e | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 06:17 | 19.6 | 0 | 0.290 | 0.380 | 0.380 |
| [pc_sb11_written_e_d90_s43](pc_sb11_written_e_d90_s43/) | e | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 05:56 | 4.9 | 0 | 0.261 | 0.314 | 0.314 |
| [pc_sb26_written_e_d90_s43](pc_sb26_written_e_d90_s43/) | e | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 06:06 | 10.2 | 0 | 0.228 | 0.357 | 0.357 |
| [pc_sb51_written_e_d90_s43](pc_sb51_written_e_d90_s43/) | e | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 06:26 | 19.5 | 0 | 0.256 | 0.368 | 0.311 |
| [pc_w_sb101_written_e_d90_s43](pc_w_sb101_written_e_d90_s43/) | e | 43 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 16:06 | 38.6 | 0 | 0.143 | 0.966 | 0.966 |
| [pc_w_sb11_written_e_d90_s43](pc_w_sb11_written_e_d90_s43/) | e | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 13:13 | 9.0 | 0 | 0.160 | 0.284 | 0.284 |
| [pc_w_sb201_written_e_d90_s43](pc_w_sb201_written_e_d90_s43/) | e | 43 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 17:15 | 75.3 | 0 | 0.142 | 0.929 | 0.884 |
| [pc_w_sb26_written_e_d90_s43](pc_w_sb26_written_e_d90_s43/) | e | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 13:29 | 18.9 | 0 | 0.164 | 0.436 | 0.436 |
| [pc_w_sb51_written_e_d90_s43](pc_w_sb51_written_e_d90_s43/) | e | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 13:50 | 19.4 | 0 | 0.207 | 0.874 | 0.874 |
| [pc_sb11_written_e_d90_s44](pc_sb11_written_e_d90_s44/) | e | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 06:00 | 4.5 | 0 | 0.320 | 0.320 | 0.275 |
| [pc_sb26_written_e_d90_s44](pc_sb26_written_e_d90_s44/) | e | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 06:07 | 10.2 | 0 | 0.323 | 0.337 | 0.337 |
| [pc_sb51_written_e_d90_s44](pc_sb51_written_e_d90_s44/) | e | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 06:27 | 19.4 | 0 | 0.336 | 0.379 | 0.379 |
| [pc_w_sb101_written_e_d90_s44](pc_w_sb101_written_e_d90_s44/) | e | 44 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 16:14 | 38.3 | 0 | 0.093 | 0.917 | 0.895 |
| [pc_w_sb11_written_e_d90_s44](pc_w_sb11_written_e_d90_s44/) | e | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 13:14 | 8.9 | 0 | 0.165 | 0.274 | 0.265 |
| [pc_w_sb201_written_e_d90_s44](pc_w_sb201_written_e_d90_s44/) | e | 44 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 17:24 | 75.5 | 0 | 0.104 | 0.949 | 0.948 |
| [pc_w_sb26_written_e_d90_s44](pc_w_sb26_written_e_d90_s44/) | e | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 13:31 | 18.9 | 0 | 0.132 | 0.416 | 0.416 |
| [pc_w_sb51_written_e_d90_s44](pc_w_sb51_written_e_d90_s44/) | e | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 13:51 | 19.3 | 0 | 0.093 | 0.813 | 0.813 |
| [pc_sb11_written_e_d90_s45](pc_sb11_written_e_d90_s45/) | e | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 06:01 | 4.6 | 0 | 0.269 | 0.270 | 0.270 |
| [pc_sb26_written_e_d90_s45](pc_sb26_written_e_d90_s45/) | e | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 06:16 | 10.2 | 0 | 0.246 | 0.301 | 0.301 |
| [pc_sb51_written_e_d90_s45](pc_sb51_written_e_d90_s45/) | e | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 06:37 | 19.2 | 0 | 0.270 | 0.356 | 0.355 |
| [pc_w_sb101_written_e_d90_s45](pc_w_sb101_written_e_d90_s45/) | e | 45 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 16:45 | 38.3 | 0 | 0.208 | 0.925 | 0.893 |
| [pc_w_sb11_written_e_d90_s45](pc_w_sb11_written_e_d90_s45/) | e | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 13:22 | 8.7 | 0 | 0.170 | 0.253 | 0.253 |
| [pc_w_sb201_written_e_d90_s45](pc_w_sb201_written_e_d90_s45/) | e | 45 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 17:31 | 75.3 | 0 | 0.187 | 0.935 | 0.882 |
| [pc_w_sb26_written_e_d90_s45](pc_w_sb26_written_e_d90_s45/) | e | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 13:33 | 18.0 | 0 | 0.168 | 0.616 | 0.616 |
| [pc_w_sb51_written_e_d90_s45](pc_w_sb51_written_e_d90_s45/) | e | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 14:00 | 19.2 | 0 | 0.192 | 0.910 | 0.867 |
| [pc_sb11_written_e_d90_s46](pc_sb11_written_e_d90_s46/) | e | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 06:02 | 4.5 | 0 | 0.275 | 0.296 | 0.296 |
| [pc_sb26_written_e_d90_s46](pc_sb26_written_e_d90_s46/) | e | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 06:17 | 10.3 | 0 | 0.244 | 0.337 | 0.243 |
| [pc_sb51_written_e_d90_s46](pc_sb51_written_e_d90_s46/) | e | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 06:46 | 19.3 | 0 | 0.275 | 0.362 | 0.311 |
| [pc_w_sb101_written_e_d90_s46](pc_w_sb101_written_e_d90_s46/) | e | 46 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 16:53 | 38.3 | 0 | 0.312 | 0.835 | 0.817 |
| [pc_w_sb11_written_e_d90_s46](pc_w_sb11_written_e_d90_s46/) | e | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 13:24 | 8.7 | 0 | 0.296 | 0.311 | 0.311 |
| [pc_w_sb201_written_e_d90_s46](pc_w_sb201_written_e_d90_s46/) | e | 46 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 18:31 | 74.6 | 0 | 0.299 | 0.920 | 0.919 |
| [pc_w_sb26_written_e_d90_s46](pc_w_sb26_written_e_d90_s46/) | e | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 13:49 | 11.0 | 0 | 0.293 | 0.336 | 0.331 |
| [pc_w_sb51_written_e_d90_s46](pc_w_sb51_written_e_d90_s46/) | e | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 14:10 | 19.2 | 0 | 0.328 | 0.530 | 0.482 |
| [pc_sb101_written_c_d90_s42](pc_sb101_written_c_d90_s42/) | c | 42 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 09:28 | 66.9 | 0 | 0.124 | 0.915 | 0.881 |
| [pc_sb11_written_c_d90_s42](pc_sb11_written_c_d90_s42/) | c | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:18 | 4.8 | 0 | 0.151 | 0.267 | 0.267 |
| [pc_sb201_written_c_d90_s42](pc_sb201_written_c_d90_s42/) | c | 42 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 16:34 | 75.2 | 0 | 0.124 | 0.930 | 0.896 |
| [pc_sb26_written_c_d90_s42](pc_sb26_written_c_d90_s42/) | c | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:10 | 10.4 | 0 | 0.132 | 0.349 | 0.347 |
| [pc_sb51_written_c_d90_s42](pc_sb51_written_c_d90_s42/) | c | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 05:07 | 24.2 | 0 | 0.122 | 0.869 | 0.869 |
| [pc_sb11_written_c_d90_s43](pc_sb11_written_c_d90_s43/) | c | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:24 | 4.3 | 0 | 0.183 | 0.240 | 0.240 |
| [pc_sb26_written_c_d90_s43](pc_sb26_written_c_d90_s43/) | c | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:25 | 10.1 | 0 | 0.141 | 0.330 | 0.330 |
| [pc_sb51_written_c_d90_s43](pc_sb51_written_c_d90_s43/) | c | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 05:42 | 19.3 | 0 | 0.162 | 0.859 | 0.857 |
| [pc_w_sb101_written_c_d90_s43](pc_w_sb101_written_c_d90_s43/) | c | 43 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 04:56 | 45.4 | 0 | 0.132 | 0.893 | 0.893 |
| [pc_w_sb11_written_c_d90_s43](pc_w_sb11_written_c_d90_s43/) | c | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 03:12 | 9.1 | 0 | 0.135 | 0.135 | 0.110 |
| [pc_w_sb201_written_c_d90_s43](pc_w_sb201_written_c_d90_s43/) | c | 43 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 05:42 | 88.5 | 0 | 0.131 | 0.915 | 0.846 |
| [pc_w_sb26_written_c_d90_s43](pc_w_sb26_written_c_d90_s43/) | c | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 03:25 | 20.7 | 0 | 0.131 | 0.284 | 0.224 |
| [pc_w_sb51_written_c_d90_s43](pc_w_sb51_written_c_d90_s43/) | c | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 03:37 | 41.7 | 0 | 0.132 | 0.612 | 0.612 |
| [pc_sb11_written_c_d90_s44](pc_sb11_written_c_d90_s44/) | c | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:34 | 5.0 | 0 | 0.169 | 0.244 | 0.244 |
| [pc_sb26_written_c_d90_s44](pc_sb26_written_c_d90_s44/) | c | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:42 | 12.3 | 0 | 0.131 | 0.337 | 0.337 |
| [pc_sb51_written_c_d90_s44](pc_sb51_written_c_d90_s44/) | c | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 07:17 | 19.4 | 0 | 0.104 | 0.865 | 0.865 |
| [pc_w_sb101_written_c_d90_s44](pc_w_sb101_written_c_d90_s44/) | c | 44 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 02:15 | 69.0 | 0 | 0.139 | 0.933 | 0.919 |
| [pc_w_sb11_written_c_d90_s44](pc_w_sb11_written_c_d90_s44/) | c | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 19:51 | 9.4 | 0 | 0.144 | 0.255 | 0.255 |
| [pc_w_sb201_written_c_d90_s44](pc_w_sb201_written_c_d90_s44/) | c | 44 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 04:53 | 88.5 | 0 | 0.127 | 0.940 | 0.930 |
| [pc_w_sb26_written_c_d90_s44](pc_w_sb26_written_c_d90_s44/) | c | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 19:54 | 19.3 | 0 | 0.147 | 0.306 | 0.243 |
| [pc_w_sb51_written_c_d90_s44](pc_w_sb51_written_c_d90_s44/) | c | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 20:01 | 38.2 | 0 | 0.137 | 0.816 | 0.816 |
| [pc_sb11_written_c_d90_s45](pc_sb11_written_c_d90_s45/) | c | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:45 | 5.0 | 0 | 0.176 | 0.280 | 0.280 |
| [pc_sb26_written_c_d90_s45](pc_sb26_written_c_d90_s45/) | c | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:07 | 10.1 | 0 | 0.132 | 0.347 | 0.347 |
| [pc_sb51_written_c_d90_s45](pc_sb51_written_c_d90_s45/) | c | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 07:47 | 19.3 | 0 | 0.103 | 0.817 | 0.817 |
| [pc_w_sb101_written_c_d90_s45](pc_w_sb101_written_c_d90_s45/) | c | 45 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 05:13 | 45.3 | 0 | 0.110 | 0.901 | 0.887 |
| [pc_w_sb11_written_c_d90_s45](pc_w_sb11_written_c_d90_s45/) | c | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 03:22 | 10.3 | 0 | 0.192 | 0.247 | 0.247 |
| [pc_w_sb201_written_c_d90_s45](pc_w_sb201_written_c_d90_s45/) | c | 45 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 05:58 | 88.3 | 0 | 0.113 | 0.953 | 0.948 |
| [pc_w_sb26_written_c_d90_s45](pc_w_sb26_written_c_d90_s45/) | c | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 03:32 | 20.4 | 0 | 0.126 | 0.489 | 0.489 |
| [pc_w_sb51_written_c_d90_s45](pc_w_sb51_written_c_d90_s45/) | c | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 03:46 | 39.7 | 0 | 0.128 | 0.859 | 0.859 |
| [pc_sb11_written_c_d90_s46](pc_sb11_written_c_d90_s46/) | c | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:50 | 5.7 | 0 | 0.201 | 0.228 | 0.228 |
| [pc_sb26_written_c_d90_s46](pc_sb26_written_c_d90_s46/) | c | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:28 | 21.4 | 0 | 0.140 | 0.281 | 0.269 |
| [pc_sb51_written_c_d90_s46](pc_sb51_written_c_d90_s46/) | c | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 08:24 | 19.6 | 0 | 0.122 | 0.842 | 0.837 |
| [pc_w_sb101_written_c_d90_s46](pc_w_sb101_written_c_d90_s46/) | c | 46 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 01:03 | 71.3 | 0 | 0.111 | 0.931 | 0.929 |
| [pc_w_sb11_written_c_d90_s46](pc_w_sb11_written_c_d90_s46/) | c | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 12:43 | 9.0 | 0 | 0.165 | 0.247 | 0.247 |
| [pc_w_sb201_written_c_d90_s46](pc_w_sb201_written_c_d90_s46/) | c | 46 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 01:19 | 137.5 | 0 | 0.113 | 0.944 | 0.890 |
| [pc_w_sb26_written_c_d90_s46](pc_w_sb26_written_c_d90_s46/) | c | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 12:52 | 20.2 | 0 | 0.135 | 0.292 | 0.284 |
| [pc_w_sb51_written_c_d90_s46](pc_w_sb51_written_c_d90_s46/) | c | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 12:53 | 36.0 | 0 | 0.118 | 0.834 | 0.834 |
| [pc_sb101_written_cl_d90_s42](pc_sb101_written_cl_d90_s42/) | cl | 42 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 20:14 | 61.0 | 0 | 0.112 | 0.677 | 0.660 |
| [pc_sb11_written_cl_d90_s42](pc_sb11_written_cl_d90_s42/) | cl | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 14:11 | 5.2 | 0 | 0.120 | 0.270 | 0.270 |
| [pc_sb201_written_cl_d90_s42](pc_sb201_written_cl_d90_s42/) | cl | 42 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 20:39 | 117.9 | 0 | 0.112 | 0.954 | 0.953 |
| [pc_sb26_written_cl_d90_s42](pc_sb26_written_cl_d90_s42/) | cl | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 14:16 | 10.5 | 0 | 0.120 | 0.325 | 0.276 |
| [pc_sb51_written_cl_d90_s42](pc_sb51_written_cl_d90_s42/) | cl | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 14:20 | 19.5 | 0 | 0.119 | 0.370 | 0.333 |
| [pc_w_sb101_written_cl_d90_s43](pc_w_sb101_written_cl_d90_s43/) | cl | 43 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 07:53 | 252.6 | 0 | 0.114 | 0.945 | 0.887 |
| [pc_w_sb11_written_cl_d90_s43](pc_w_sb11_written_cl_d90_s43/) | cl | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 04:33 | 6.2 | 0 | 0.194 | 0.286 | 0.286 |
| [pc_w_sb201_written_cl_d90_s43](pc_w_sb201_written_cl_d90_s43/) | cl | 43 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 13:29 | 74.7 | 0 | 0.111 | 0.939 | 0.913 |
| [pc_w_sb26_written_cl_d90_s43](pc_w_sb26_written_cl_d90_s43/) | cl | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 04:40 | 12.5 | 0 | 0.148 | 0.359 | 0.338 |
| [pc_w_sb51_written_cl_d90_s43](pc_w_sb51_written_cl_d90_s43/) | cl | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 04:49 | 23.2 | 0 | 0.126 | 0.884 | 0.884 |
| [pc_w_sb101_written_cl_d90_s44](pc_w_sb101_written_cl_d90_s44/) | cl | 44 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-20 02:35 | 38.3 | 0 | 0.104 | 0.915 | 0.877 |
| [pc_w_sb11_written_cl_d90_s44](pc_w_sb11_written_cl_d90_s44/) | cl | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-20 00:35 | 4.8 | 0 | 0.113 | 0.290 | 0.290 |
| [pc_w_sb201_written_cl_d90_s44](pc_w_sb201_written_cl_d90_s44/) | cl | 44 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 02:46 | 74.7 | 0 | 0.103 | 0.930 | 0.875 |
| [pc_w_sb26_written_cl_d90_s44](pc_w_sb26_written_cl_d90_s44/) | cl | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-20 00:38 | 10.6 | 0 | 0.107 | 0.331 | 0.275 |
| [pc_w_sb51_written_cl_d90_s44](pc_w_sb51_written_cl_d90_s44/) | cl | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-20 00:40 | 19.4 | 0 | 0.104 | 0.701 | 0.701 |
| [pc_w_sb101_written_cl_d90_s45](pc_w_sb101_written_cl_d90_s45/) | cl | 45 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-20 01:01 | 51.1 | 0 | 0.118 | 0.930 | 0.881 |
| [pc_w_sb11_written_cl_d90_s45](pc_w_sb11_written_cl_d90_s45/) | cl | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 13:17 | 5.0 | 0 | 0.176 | 0.340 | 0.340 |
| [pc_w_sb201_written_cl_d90_s45](pc_w_sb201_written_cl_d90_s45/) | cl | 45 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 01:14 | 91.7 | 0 | 0.114 | 0.934 | 0.884 |
| [pc_w_sb26_written_cl_d90_s45](pc_w_sb26_written_cl_d90_s45/) | cl | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 13:18 | 10.5 | 0 | 0.191 | 0.350 | 0.244 |
| [pc_w_sb51_written_cl_d90_s45](pc_w_sb51_written_cl_d90_s45/) | cl | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 13:22 | 19.4 | 0 | 0.150 | 0.494 | 0.494 |
| [pc_w_sb101_written_cl_d90_s46](pc_w_sb101_written_cl_d90_s46/) | cl | 46 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-20 03:14 | 38.3 | 0 | 0.128 | 0.941 | 0.941 |
| [pc_w_sb11_written_cl_d90_s46](pc_w_sb11_written_cl_d90_s46/) | cl | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-20 00:49 | 5.1 | 0 | 0.220 | 0.229 | 0.223 |
| [pc_w_sb201_written_cl_d90_s46](pc_w_sb201_written_cl_d90_s46/) | cl | 46 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 03:48 | 106.3 | 0 | 0.121 | 0.943 | 0.895 |
| [pc_w_sb26_written_cl_d90_s46](pc_w_sb26_written_cl_d90_s46/) | cl | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-20 00:51 | 10.1 | 0 | 0.246 | 0.295 | 0.278 |
| [pc_w_sb51_written_cl_d90_s46](pc_w_sb51_written_cl_d90_s46/) | cl | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-20 00:54 | 19.4 | 0 | 0.150 | 0.715 | 0.673 |
| [pc_sb101_written_b_d90_s42](pc_sb101_written_b_d90_s42/) | b | 42 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 08:46 | 59.8 | 0 | 0.128 | 0.948 | 0.948 |
| [pc_sb11_written_b_d90_s42](pc_sb11_written_b_d90_s42/) | b | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:13 | 4.4 | 0 | 0.187 | 0.220 | 0.220 |
| [pc_sb201_written_b_d90_s42](pc_sb201_written_b_d90_s42/) | b | 42 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 15:46 | 74.9 | 0 | 0.123 | 0.944 | 0.944 |
| [pc_sb26_written_b_d90_s42](pc_sb26_written_b_d90_s42/) | b | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:05 | 9.3 | 0 | 0.136 | 0.679 | 0.679 |
| [pc_sb51_written_b_d90_s42](pc_sb51_written_b_d90_s42/) | b | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 04:51 | 30.7 | 0 | 0.123 | 0.916 | 0.835 |
| [pc_sb11_written_b_d90_s43](pc_sb11_written_b_d90_s43/) | b | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:23 | 4.9 | 0 | 0.187 | 0.234 | 0.234 |
| [pc_sb26_written_b_d90_s43](pc_sb26_written_b_d90_s43/) | b | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:21 | 10.1 | 0 | 0.152 | 0.648 | 0.648 |
| [pc_sb51_written_b_d90_s43](pc_sb51_written_b_d90_s43/) | b | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 05:41 | 19.2 | 0 | 0.131 | 0.891 | 0.871 |
| [pc_w_sb101_written_b_d90_s43](pc_w_sb101_written_b_d90_s43/) | b | 43 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 13:33 | 38.5 | 0 | 0.135 | 0.906 | 0.856 |
| [pc_w_sb11_written_b_d90_s43](pc_w_sb11_written_b_d90_s43/) | b | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 11:12 | 8.9 | 0 | 0.222 | 0.303 | 0.303 |
| [pc_w_sb201_written_b_d90_s43](pc_w_sb201_written_b_d90_s43/) | b | 43 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 14:44 | 75.0 | 0 | 0.138 | 0.972 | 0.945 |
| [pc_w_sb26_written_b_d90_s43](pc_w_sb26_written_b_d90_s43/) | b | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 11:35 | 20.4 | 0 | 0.149 | 0.453 | 0.447 |
| [pc_w_sb51_written_b_d90_s43](pc_w_sb51_written_b_d90_s43/) | b | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 12:01 | 36.4 | 0 | 0.130 | 0.804 | 0.804 |
| [pc_sb11_written_b_d90_s44](pc_sb11_written_b_d90_s44/) | b | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:34 | 5.0 | 0 | 0.224 | 0.286 | 0.286 |
| [pc_sb26_written_b_d90_s44](pc_sb26_written_b_d90_s44/) | b | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:42 | 11.6 | 0 | 0.167 | 0.689 | 0.689 |
| [pc_sb51_written_b_d90_s44](pc_sb51_written_b_d90_s44/) | b | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 07:07 | 19.4 | 0 | 0.169 | 0.914 | 0.884 |
| [pc_w_sb101_written_b_d90_s44](pc_w_sb101_written_b_d90_s44/) | b | 44 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 13:42 | 38.2 | 0 | 0.174 | 0.923 | 0.909 |
| [pc_w_sb11_written_b_d90_s44](pc_w_sb11_written_b_d90_s44/) | b | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 11:22 | 8.8 | 0 | 0.277 | 0.338 | 0.338 |
| [pc_w_sb201_written_b_d90_s44](pc_w_sb201_written_b_d90_s44/) | b | 44 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 14:51 | 75.1 | 0 | 0.182 | 0.950 | 0.911 |
| [pc_w_sb26_written_b_d90_s44](pc_w_sb26_written_b_d90_s44/) | b | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 11:40 | 20.4 | 0 | 0.255 | 0.821 | 0.821 |
| [pc_w_sb51_written_b_d90_s44](pc_w_sb51_written_b_d90_s44/) | b | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 12:07 | 36.2 | 0 | 0.216 | 0.890 | 0.877 |
| [pc_sb11_written_b_d90_s45](pc_sb11_written_b_d90_s45/) | b | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:39 | 5.0 | 0 | 0.167 | 0.198 | 0.193 |
| [pc_sb26_written_b_d90_s45](pc_sb26_written_b_d90_s45/) | b | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:01 | 10.1 | 0 | 0.143 | 0.691 | 0.691 |
| [pc_sb51_written_b_d90_s45](pc_sb51_written_b_d90_s45/) | b | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 07:45 | 19.5 | 0 | 0.143 | 0.898 | 0.882 |
| [pc_w_sb101_written_b_d90_s45](pc_w_sb101_written_b_d90_s45/) | b | 45 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 14:12 | 38.2 | 0 | 0.157 | 0.951 | 0.890 |
| [pc_w_sb11_written_b_d90_s45](pc_w_sb11_written_b_d90_s45/) | b | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 11:25 | 9.0 | 0 | 0.274 | 0.318 | 0.308 |
| [pc_w_sb201_written_b_d90_s45](pc_w_sb201_written_b_d90_s45/) | b | 45 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 14:59 | 74.9 | 0 | 0.171 | 0.972 | 0.937 |
| [pc_w_sb26_written_b_d90_s45](pc_w_sb26_written_b_d90_s45/) | b | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 11:46 | 20.4 | 0 | 0.173 | 0.534 | 0.534 |
| [pc_w_sb51_written_b_d90_s45](pc_w_sb51_written_b_d90_s45/) | b | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 12:16 | 35.4 | 0 | 0.194 | 0.947 | 0.937 |
| [pc_sb11_written_b_d90_s46](pc_sb11_written_b_d90_s46/) | b | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:50 | 5.7 | 0 | 0.196 | 0.245 | 0.245 |
| [pc_sb26_written_b_d90_s46](pc_sb26_written_b_d90_s46/) | b | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:18 | 12.9 | 0 | 0.151 | 0.557 | 0.552 |
| [pc_sb51_written_b_d90_s46](pc_sb51_written_b_d90_s46/) | b | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 08:17 | 19.7 | 0 | 0.140 | 0.897 | 0.897 |
| [pc_w_sb101_written_b_d90_s46](pc_w_sb101_written_b_d90_s46/) | b | 46 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 14:20 | 38.1 | 0 | 0.170 | 0.940 | 0.940 |
| [pc_w_sb11_written_b_d90_s46](pc_w_sb11_written_b_d90_s46/) | b | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 11:31 | 8.7 | 0 | 0.191 | 0.285 | 0.285 |
| [pc_w_sb201_written_b_d90_s46](pc_w_sb201_written_b_d90_s46/) | b | 46 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 16:00 | 74.8 | 0 | 0.178 | 0.941 | 0.873 |
| [pc_w_sb26_written_b_d90_s46](pc_w_sb26_written_b_d90_s46/) | b | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 11:56 | 20.0 | 0 | 0.192 | 0.358 | 0.358 |
| [pc_w_sb51_written_b_d90_s46](pc_w_sb51_written_b_d90_s46/) | b | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 12:38 | 36.3 | 0 | 0.163 | 0.769 | 0.677 |
| [pc_sb101_written_a_d90_s42](pc_sb101_written_a_d90_s42/) | a | 42 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-18 14:27 | 37.9 | 0 | 0.133 | 0.913 | 0.901 |
| [pc_sb11_written_a_d90_s42](pc_sb11_written_a_d90_s42/) | a | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:18 | 4.8 | 0 | 0.271 | 0.291 | 0.242 |
| [pc_sb201_written_a_d90_s42](pc_sb201_written_a_d90_s42/) | a | 42 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-18 17:00 | 75.1 | 0 | 0.120 | 0.946 | 0.910 |
| [pc_sb26_written_a_d90_s42](pc_sb26_written_a_d90_s42/) | a | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:10 | 10.4 | 0 | 0.247 | 0.742 | 0.742 |
| [pc_sb51_written_a_d90_s42](pc_sb51_written_a_d90_s42/) | a | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 05:21 | 19.5 | 0 | 0.156 | 0.895 | 0.847 |
| [pc_sb11_written_a_d90_s43](pc_sb11_written_a_d90_s43/) | a | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:28 | 5.0 | 0 | 0.215 | 0.279 | 0.279 |
| [pc_sb26_written_a_d90_s43](pc_sb26_written_a_d90_s43/) | a | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:31 | 10.2 | 0 | 0.203 | 0.685 | 0.685 |
| [pc_sb51_written_a_d90_s43](pc_sb51_written_a_d90_s43/) | a | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 06:47 | 19.6 | 0 | 0.176 | 0.893 | 0.825 |
| [pc_w_sb101_written_a_d90_s43](pc_w_sb101_written_a_d90_s43/) | a | 43 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 06:22 | 45.6 | 0 | 0.155 | 0.922 | 0.883 |
| [pc_w_sb11_written_a_d90_s43](pc_w_sb11_written_a_d90_s43/) | a | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 03:53 | 11.9 | 0 | 0.277 | 0.419 | 0.419 |
| [pc_w_sb201_written_a_d90_s43](pc_w_sb201_written_a_d90_s43/) | a | 43 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 07:11 | 295.9 | 0 | 0.156 | 0.957 | 0.925 |
| [pc_w_sb26_written_a_d90_s43](pc_w_sb26_written_a_d90_s43/) | a | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 04:18 | 14.1 | 0 | 0.222 | 0.824 | 0.779 |
| [pc_w_sb51_written_a_d90_s43](pc_w_sb51_written_a_d90_s43/) | a | 43 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 04:26 | 23.1 | 0 | 0.147 | 0.888 | 0.871 |
| [pc_sb11_written_a_d90_s44](pc_sb11_written_a_d90_s44/) | a | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:34 | 5.0 | 0 | 0.279 | 0.281 | 0.256 |
| [pc_sb26_written_a_d90_s44](pc_sb26_written_a_d90_s44/) | a | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:46 | 14.4 | 0 | 0.206 | 0.801 | 0.801 |
| [pc_sb51_written_a_d90_s44](pc_sb51_written_a_d90_s44/) | a | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 07:25 | 19.2 | 0 | 0.162 | 0.902 | 0.894 |
| [pc_w_sb101_written_a_d90_s44](pc_w_sb101_written_a_d90_s44/) | a | 44 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 07:08 | 44.9 | 0 | 0.417 | 0.925 | 0.898 |
| [pc_w_sb11_written_a_d90_s44](pc_w_sb11_written_a_d90_s44/) | a | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 04:06 | 12.0 | 0 | 0.235 | 0.314 | 0.314 |
| [pc_w_sb201_written_a_d90_s44](pc_w_sb201_written_a_d90_s44/) | a | 44 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-19 07:27 | 292.5 | 0 | 0.424 | 0.965 | 0.924 |
| [pc_w_sb26_written_a_d90_s44](pc_w_sb26_written_a_d90_s44/) | a | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 04:19 | 13.7 | 0 | 0.357 | 0.357 | 0.336 |
| [pc_w_sb51_written_a_d90_s44](pc_w_sb51_written_a_d90_s44/) | a | 44 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 04:33 | 22.6 | 0 | 0.374 | 0.791 | 0.791 |
| [pc_sb11_written_a_d90_s45](pc_sb11_written_a_d90_s45/) | a | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:45 | 5.0 | 0 | 0.229 | 0.318 | 0.318 |
| [pc_sb26_written_a_d90_s45](pc_sb26_written_a_d90_s45/) | a | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:07 | 10.1 | 0 | 0.230 | 0.739 | 0.739 |
| [pc_sb51_written_a_d90_s45](pc_sb51_written_a_d90_s45/) | a | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 07:57 | 19.4 | 0 | 0.182 | 0.879 | 0.870 |
| [pc_w_sb101_written_a_d90_s45](pc_w_sb101_written_a_d90_s45/) | a | 45 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-20 01:53 | 42.3 | 0 | 0.127 | 0.916 | 0.876 |
| [pc_w_sb11_written_a_d90_s45](pc_w_sb11_written_a_d90_s45/) | a | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-20 00:19 | 5.2 | 0 | 0.157 | 0.260 | 0.260 |
| [pc_w_sb201_written_a_d90_s45](pc_w_sb201_written_a_d90_s45/) | a | 45 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 02:33 | 75.1 | 0 | 0.124 | 0.936 | 0.902 |
| [pc_w_sb26_written_a_d90_s45](pc_w_sb26_written_a_d90_s45/) | a | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-20 00:24 | 10.4 | 0 | 0.156 | 0.325 | 0.294 |
| [pc_w_sb51_written_a_d90_s45](pc_w_sb51_written_a_d90_s45/) | a | 45 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-20 00:32 | 18.9 | 0 | 0.147 | 0.647 | 0.647 |
| [pc_sb11_written_a_d90_s46](pc_sb11_written_a_d90_s46/) | a | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:56 | 8.1 | 0 | 0.193 | 0.321 | 0.321 |
| [pc_sb26_written_a_d90_s46](pc_sb26_written_a_d90_s46/) | a | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:30 | 20.6 | 0 | 0.144 | 0.742 | 0.742 |
| [pc_sb51_written_a_d90_s46](pc_sb51_written_a_d90_s46/) | a | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 08:26 | 19.5 | 0 | 0.162 | 0.924 | 0.924 |
| [pc_w_sb101_written_a_d90_s46](pc_w_sb101_written_a_d90_s46/) | a | 46 | 4242 | 424 | 210 | PC RTX 5070 Ti | completed | 4242 | 2026-11-19 21:40 | 61.5 | 0 | 0.130 | 0.933 | 0.933 |
| [pc_w_sb11_written_a_d90_s46](pc_w_sb11_written_a_d90_s46/) | a | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-19 13:01 | 5.1 | 0 | 0.255 | 0.255 | 0.216 |
| [pc_w_sb201_written_a_d90_s46](pc_w_sb201_written_a_d90_s46/) | a | 46 | 8442 | 500 | 210 | PC RTX 5070 Ti | completed | 8442 | 2026-11-20 01:00 | 92.0 | 0 | 0.140 | 0.951 | 0.923 |
| [pc_w_sb26_written_a_d90_s46](pc_w_sb26_written_a_d90_s46/) | a | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-19 13:06 | 10.4 | 0 | 0.192 | 0.262 | 0.250 |
| [pc_w_sb51_written_a_d90_s46](pc_w_sb51_written_a_d90_s46/) | a | 46 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-19 13:14 | 19.0 | 0 | 0.162 | 0.678 | 0.649 |

</details>

