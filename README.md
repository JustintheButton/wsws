# Weight-space warm starts

Can a language model write the starting weights of a neural network so that training goes faster? Here Fable 5.2 writes the first weights as numbers, the network is then trained as usual, and each run is compared with the same training from a random start.

| Task | Network and training | What happened |
|---|---|---|
| [Push-T](#push-t-robot-imitation-learning), robot imitation learning | Diffusion Policy (Chi et al. 2023), the authors' code and network | Written starts learn faster early on, but a start built by a script with no language model does just as well, and after full training every start ends close together. |
| [MinAtar](#minatar-reinforcement-learning), 3 games, reinforcement learning | PPO actor | PPO from a network written in one shot ends far above PPO from a random start, and above random-start PPO trained 5 times longer. |

This page is the overview. Every Push-T run has a full record (settings, machine, time, curves) under [`runs/`](runs/README.md).

## Push-T: robot imitation learning

The policy pushes a T-shaped block onto a target. **Score** is the best coverage of the target reached in an episode, averaged over 50 test episodes (0 to 1). The paper's network ends near 0.90.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/findings-dark.svg">
  <img src="figures/findings-light.svg" alt="Four findings: written starts learn faster; a script does just as well; they finish close together; less data, little difference. The numbers are in the text and tables below." width="880">
</picture>

### The starts we compare

Every start uses the same network and the same training. Only the first weights differ.

| | Start | What it had |
|---|---|---|
| | **No language model** | |
| <img src="figures/sw-random.svg" width="12" height="12" alt=""> | Random start | The usual random weights. No writer. |
| <img src="figures/sw-sr.svg" width="12" height="12" alt=""> | Script start | Built by a script from the demonstrations' average and spread, placed on the random weights. No language model. |
| <img src="figures/sw-s.svg" width="12" height="12" alt=""> | Script start on zeros | The same construction with every other weight set to zero. It trains badly and was only run in the short trainings. |
| | **Language model · needs no finished training** | |
| <img src="figures/sw-d.svg" width="12" height="12" alt=""> | D · One shot | Task description only. No tools, one attempt. |
| <img src="figures/sw-e.svg" width="12" height="12" alt=""> | E · Saw the demos | Also saw the training demonstrations. |
| <img src="figures/sw-c.svg" width="12" height="12" alt=""> | C · Probes | Could run short probe trainings and read their scores. |
| <img src="figures/sw-cl.svg" width="12" height="12" alt=""> | C-loss · Loss-only probes | Probes return only the training loss, never a task score (as on a real robot). Short trainings only. |
| | **Language model · reads finished training (diagnostic)** | |
| <img src="figures/sw-b.svg" width="12" height="12" alt=""> | B · Run records | Read the records of 3 finished random-start runs. |
| <img src="figures/sw-a.svg" width="12" height="12" alt=""> | A · Records and probes | Run records plus probe trainings. |
| <img src="figures/sw-f.svg" width="12" height="12" alt=""> | F · Earlier networks | Saw earlier written networks and their training curves. |
| | **Control · writer not told about training** | |
| <img src="figures/sw-p.svg" width="12" height="12" alt=""> | Plain control | Asked only for a network that does the task. Not told that training follows. |

Each seed of a written start has its own independently written network. At 30 and 10 demonstrations, B, C, A and F were written only from that setting's own information.

### How fast each start learns

Short but complete trainings at 90 demonstrations. Each run has its own learning-rate schedule and is scored at its last step. Lines join the means of 5 seeds; faint dots are single runs.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/sweep-dark.svg">
  <img src="figures/sweep-light.svg" alt="Line chart: score at the end of training against training length for seven starts. The table below has the numbers." width="880">
</picture>

**Shortest training whose mean score reaches 0.8:** Script start at 2,142 steps, B · Run records at 2,142 steps, C · Probes at 4,242 steps, A · Records and probes at 4,242 steps, E · Saw the demos at 4,242 steps, D · One shot at 4,242 steps, Random start at 8,442 steps. At 2,142 steps the best written start (B) scores 0.83 and the script start 0.82, against 0.23 from a random start.

<details>
<summary>Numbers: mean score by training length</summary>

| Start | 462 steps | 1,092 steps | 2,142 steps | 4,242 steps | 8,442 steps |
|---|---:|---:|---:|---:|---:|
| <img src="figures/sw-random.svg" width="12" height="12" alt=""> Random start | 0.13 | 0.25 | 0.23 | 0.53 | 0.88 |
| <img src="figures/sw-sr.svg" width="12" height="12" alt=""> Script start | 0.26 | 0.40 | 0.82 | 0.90 | 0.92 |
| <img src="figures/sw-s.svg" width="12" height="12" alt=""> Script start on zeros | 0.11 | 0.15 | 0.17 | 0.17 | 0.18 |
| <img src="figures/sw-d.svg" width="12" height="12" alt=""> D · One shot | 0.24 | 0.29 | 0.42 | 0.86 | 0.91 |
| <img src="figures/sw-e.svg" width="12" height="12" alt=""> E · Saw the demos | 0.28 | 0.42 | 0.68 | 0.84 | 0.89 |
| <img src="figures/sw-c.svg" width="12" height="12" alt=""> C · Probes | 0.23 | 0.32 | 0.80 | 0.90 | 0.90 |
| <img src="figures/sw-cl.svg" width="12" height="12" alt=""> C-loss · Loss-only probes | 0.28 | 0.28 | 0.62 | 0.85 | 0.90 |
| <img src="figures/sw-b.svg" width="12" height="12" alt=""> B · Run records | 0.29 | 0.57 | 0.83 | 0.91 | 0.92 |
| <img src="figures/sw-a.svg" width="12" height="12" alt=""> A · Records and probes | 0.29 | 0.48 | 0.76 | 0.90 | 0.92 |

Mean of 5 seeds per cell. Every run is in [section 3 of the run records](runs/README.md#3-short-budget-sweep-90-demonstrations).

</details>

### Full training: where each start ends up

The paper's full schedule: 210,000 training steps, scored every 2,100 steps. Fewer demonstrations make the task harder for every start.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/finals-dark.svg">
  <img src="figures/finals-light.svg" alt="Dot strips: final score of every full-length run by start, in three panels for 90, 30 and 10 demonstrations. The table below has the numbers." width="880">
</picture>

**At 90 demonstrations** the starts end between 0.88 and 0.94 (F 0.94, Script 0.94, A 0.94, B 0.92, C 0.91, E 0.90, D 0.88), against 0.89 for a random start. **At 10 demonstrations** no start gets past 0.38, and random is at 0.31. The plain control, whose writer was not told that training follows, stays near 0.11 at every data size: its networks set most weights to zero, and those train badly.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/curves-d90-dark.svg">
  <img src="figures/curves-d90-light.svg" alt="Line chart: score during full training at 90 demonstrations, one line per start. All starts meet near 0.9 after about 20,000 steps." width="880">
</picture>

Thick lines are means over seeds, thin lines single runs. The written starts and the script start are ahead for the first few thousand steps; from about 20,000 steps on the lines overlap.

<details>
<summary>Training curves at 30 and 10 demonstrations</summary>

**30 demonstrations**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/curves-d30-dark.svg">
  <img src="figures/curves-d30-light.svg" alt="Line chart: score during full training at 30 demonstrations, one line per start." width="880">
</picture>

**10 demonstrations**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/curves-d10-dark.svg">
  <img src="figures/curves-d10-light.svg" alt="Line chart: score during full training at 10 demonstrations, one line per start." width="880">
</picture>

</details>

<details>
<summary>Numbers: final score by start and demonstrations</summary>

| Start | 90 demos | 30 demos | 10 demos |
|---|---:|---:|---:|
| <img src="figures/sw-random.svg" width="12" height="12" alt=""> Random start | 0.891 (6) | 0.552 (3) | 0.310 (6) |
| <img src="figures/sw-sr.svg" width="12" height="12" alt=""> Script start | 0.937 (3) | – | – |
| <img src="figures/sw-d.svg" width="12" height="12" alt=""> D · One shot | 0.879 (3) | 0.602 (3) | 0.310 (3) |
| <img src="figures/sw-e.svg" width="12" height="12" alt=""> E · Saw the demos | 0.904 (3) | 0.525 (3) | 0.376 (3) |
| <img src="figures/sw-c.svg" width="12" height="12" alt=""> C · Probes | 0.913 (4) | 0.565 (3) | 0.330 (3) |
| <img src="figures/sw-b.svg" width="12" height="12" alt=""> B · Run records | 0.917 (3) | 0.531 (3) | 0.301 (3) |
| <img src="figures/sw-a.svg" width="12" height="12" alt=""> A · Records and probes | 0.936 (3) | 0.550 (3) | 0.288 (3) |
| <img src="figures/sw-f.svg" width="12" height="12" alt=""> F · Earlier networks | 0.940 (3) | 0.578 (3) | 0.357 (3) |
| <img src="figures/sw-p.svg" width="12" height="12" alt=""> Plain control | 0.106 (3) | 0.103 (3) | 0.119 (3) |

Mean of each run's last 10 evaluations, then the mean over runs (number of runs in parentheses). Per-seed values are in [section 2 of the run records](runs/README.md#2-full-length-runs-210000-gradient-steps).

</details>

### What a written start costs

Each written network comes from one Fable session. Writers that probe send their whole conversation again every time they check a probe, so their token count grows with each probe.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/tokens-dark.svg">
  <img src="figures/tokens-light.svg" alt="Dot strips: tokens used per written network, one dot per writer, by start, on a log scale. Medians are printed at the right." width="880">
</picture>

The 78 writers shown used 817M tokens in total. A one-shot network (D) costs about 324K tokens and a probing writer (C) about 11.3M. The script start costs none. The number after each median is the number of writers.

### Notes

- **About the script start.** It reads only the demonstrations (their average and spread) and the noise schedule. It runs no simulator and no training, and no number in it was tuned to scores. It was not designed blind, though: the idea came from reading arm E's networks, and the first version, built on zeros, trained badly. Keeping the random weights was the fix found after that failure.
- **Writers that used torch or jax.** The writers' Python tool was described to them as "Python with numpy", but torch and jax could also be imported. A few writers used them to run the network forward or to measure gradient sizes at their draft weights. No training step was taken, all of it is within the rules, and each case is marked in the [run records](runs/README.md).
- **Run counts.** 307 training runs are behind the charts on this page. The run records list more, because they also keep the side results (one network trained on several seeds, networks written with another setting's information).

## MinAtar: reinforcement learning

Three small Atari-like games (Asterix, Seaquest, Breakout). The language model writes the first weights of the PPO actor; the critic starts random. Every start is then trained with PPO for 100 million steps, on 10 seeds in most cells, and scored over 1,000 episodes of the official game.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/minatar-dark.svg">
  <img src="figures/minatar-light.svg" alt="Dot strips: game score after PPO training by start, in three panels for Asterix, Seaquest and Breakout. The table below has the numbers." width="880">
</picture>

**A network written in one shot (D), with no tools and no data, then trained for 100M steps, ends at 62.0 / 71.6 / 449.7** (Asterix / Seaquest / Breakout). The same training from a random start ends at 17.4 / 4.6 / 10.6, and random-start PPO trained 5 times longer at 41.2 / 36.5 / 27.1.

How to read it:

- **Seaquest is the clearest case that the start helps training.** The one-shot network scores 3.3 before training and 71.6 after it, against 4.6 for a random start after the same training.
- **Breakout is mostly the written network itself.** The plain control already scores 512 before any training, and after PPO it is at 441.
- **One writer per start.** The 10 seeds vary the training, not the writer, so the spread between two written networks of the same kind is not measured here.
- The 500M-step comparison is against the mean over seeds. On Seaquest two of six random-start seeds reach 79 and 119 at 500M steps; the other four stay below 7.

<details>
<summary>Numbers: score before and after 100M PPO steps</summary>

| Start | Asterix: as written | Asterix: after PPO | Seaquest: as written | Seaquest: after PPO | Breakout: as written | Breakout: after PPO |
|---|---:|---:|---:|---:|---:|---:|
| <img src="figures/sw-random.svg" width="12" height="12" alt=""> Random start, 100M steps | – | **17.4** (10) | – | **4.6** (3) | – | **10.6** (10) |
| <img src="figures/sw-random.svg" width="12" height="12" alt=""> Random start, 500M steps | – | **41.2** (10) | – | **36.5** (6) | – | **27.1** (3) |
| <img src="figures/sw-p.svg" width="12" height="12" alt=""> Plain control | 72.0 | **79.0** (10) | 110.1 | **114.6** (10) | 511.7 | **441.0** (10) |
| <img src="figures/sw-d.svg" width="12" height="12" alt=""> D · One shot | 38.0 | **62.0** (10) | 3.3 | **71.6** (10) | 473.0 | **449.7** (10) |
| <img src="figures/sw-b.svg" width="12" height="12" alt=""> B · Run records | 60.0 | **96.3** (10) | 20.2 | **46.1** (10) | 471.0 | **459.0** (10) |
| <img src="figures/sw-c.svg" width="12" height="12" alt=""> C · Probes | 28.3 | **36.3** (10) | 23.2 | **118.0** (20) | 578.4 | **578.4** (10) |
| <img src="figures/sw-a.svg" width="12" height="12" alt=""> A · Records and probes | 66.6 | **87.4** (10) | 0.4 | **97.6** (10) | 733.2 | **733.1** (10) |

As written: the score of the written network before training (seed 0). After PPO: mean over seeds of the final score, number of seeds in parentheses. In the B, C and A arms the writer could also read finished random-start runs (B), run short probe trainings (C), or both (A). The MinAtar code and run files are not in this repository.

</details>

## How we got here

The decisions behind the Push-T experiment, in order, each with what changed, why, and what it led to: [ROADMAP.md](ROADMAP.md).

## What is in this repository

- [`runs/`](runs/README.md): one folder per Push-T training run. `runs/<run>/README.md` is the full record of the run (condition, settings, machine, start and end, time per phase, restarts, every score); the folder also holds `run.json`, `curves.json` (loss, gradient norm, validation loss, learning rate, all evaluations), the complete configuration, the timing log and, for a written start, the file with the written weights. Checkpoints are not stored here.
- [`figures/`](figures): the charts on this page, as SVG, each in a light and a dark version.
- `requests/` and `results/`: the probe mailbox between the laptop, where the writers run, and the GPU PC, where short probe trainings run. A request is a candidate set of starting weights as text; a result is the probe's numbers (losses, gradient norms, evaluation scores), never trained weights. Nothing in a request is executed: the PC parses it as text.
- `pc_d30/`: progress files the PC pushed while its runs were training.

<sub>Charts and numbers on this page are generated from the run records by `results/pusht/viz/build_github.py` in the project folder. Push-T data as of 2026-11-26 02:35 UTC.</sub>
