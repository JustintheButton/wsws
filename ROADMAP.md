# How we got here

The decisions behind the Push-T experiment, in order. Each entry says what changed, why, and what it led to. Back to the [overview](README.md).

### 11 Nov · The question and the ground rules

*Justin's call*

Can language-model-written weights make training faster across several tasks?

**Why:** Before testing anything on top, the setup has to be trusted. Rules: start from a baseline copied from a paper, and always plot the loss curve and gradient norm.

**Led to:** Every task in the plan starts by reproducing a published number.

### 12 Nov · Copy a paper's Push-T setup

*Justin's call*

Use Diffusion Policy (Chi et al. 2023) with its own code and simulator, not a hand-built one.

**Why:** Matching the paper's number is how we know the setup is correct.

**Led to:** Demo counts and training settings come from the paper, not from rough guesses.

### By 16 Nov · LeRobot is not the paper's network

*Correction*

LeRobot's state-based policy predicts actions only, so it can't reproduce the paper. A first one-shot test there showed no benefit.

**Why:** The comparison is only meaningful on the network the paper reports.

**Led to:** Switched to the authors' code, run on the PC (RTX 5070 Ti).

### 16 Nov · Baseline reproduced

*Finding*

Best score 0.949 and last-10 mean 0.913 over 3 seeds, against the paper's 0.946 and 0.904. About 3.8 hours per run.

**Why:** This is the reference every written start is compared with.

**Led to:** A gradient-norm log was added to the training loop, and restarts were made exact.

### 16 Nov · Pilot: one run per arm

*Justin's call*

Arms A to D, seed 42, at most 4,000 written numbers placed on top of the random start.

**Why:** See the trend before spending the cluster's limited time.

**Led to:** Every start reached about 0.9 within 6,300 steps (150 epochs), and the written ones got there sooner. At full length they would likely tie.

### 17 Nov · Add the plain control

*Correction*

Fable is asked only for a network that does the task, without being told training follows. It is scored as written and again after training.

**Why:** Arm D is told its network is a starting point, so it isn't the 'just generate the weights' comparison used on MinAtar.

**Led to:** Plain networks score up to 0.60 as written but drop to about 0.10 once trained.

### 17 Nov · Full experiment

*Justin's call*

90, 30 and 10 demonstrations × 3 seeds, arms A to F plus plain, 210,000 steps each.

**Why:** With 90 demos everything ends near 0.9. Less data is where a written start might change the final score.

**Led to:** Split across the cluster (A40 and A5000), the PC and two Modal workspaces.

### 17 Nov · Information must match the setting

*Correction*

A 30-demo arm can't use 90-demo run records or probes. B, C, A and F get one network per setting, written from that setting alone.

**Why:** With only 30 demos in practice, nobody would have 90-demo training runs to read.

**Led to:** Networks reused from 90 demos became a labelled side result. Record-based arms had to wait for their setting's random runs to finish.

### 17 Nov · Short-budget sweep

*Justin's call*

Complete trainings of 462 to 8,442 steps, 5 seeds, at 90 demos. Each has its own learning-rate schedule.

**Why:** Full runs tie at the end, so the speed-up only shows in shorter training.

**Led to:** This became the clearest result on the page. At 10 and 30 demos, validation runs every 420 steps to save time. Shortening the full runs was rejected because run length sets the schedule.

### 17 Nov · Which arms count as usable

*Correction*

D, E and C need no finished training run, so they are usable starts. B, A and F read finished runs, so they are diagnostics.

**Why:** A start that needs a finished training run first saves nothing.

**Led to:** The write-up groups D, E, C apart from B, A, F.

### 18 Nov · Loss-only probes (C-loss)

*Justin's call*

A probing writer whose probes return only the training loss, never a task score.

**Why:** A real robot has no simulator to score drafts, but the loss on recorded demonstrations is free.

**Led to:** C-loss starts slower than C at 2,142 steps but reaches the same level by 8,442.

### 18 Nov · A fresh writer for every seed

*Justin's call*

Every cell (start, demo count, seed) gets its own independently written network.

**Why:** Otherwise the spread over seeds hides the writer's luck, and one good draft could look like a better method.

**Led to:** Shared-network runs moved to a side result. 64 writer sessions in total.

### 18–19 Nov · Fable usage limits

*Constraint*

Weekly Fable limits stopped the writers three times. Usage was added each time.

**Why:** Probing writers re-send their whole conversation on every probe, so a single writer can use 10–20M tokens.

**Led to:** 761M tokens across 64 writers. All networks were finished by the night of 19 Nov.

### 19 Nov · Networks built on zeros don't train

*Finding*

A script start built on all-zero weights trained badly (0.17 at 4,242 steps against 0.53 for random), and so did every plain-control network.

**Why:** Every network written on top of the random start trains normally. Zeroed weights seem to trap training.

**Led to:** The fair script baseline keeps the random start and changes only the weights it needs.

### 19 Nov · No-LLM baseline: the script start

*Justin's call*

The same kind of denoiser the E writers built, computed by a script from the demonstrations' statistics and placed on the random start.

**Why:** A reviewer will ask whether a script could have done this.

**Led to:** It scores 0.82 at 2,142 steps, as good as the best LLM starts. On Push-T the head start does not need an LLM.

### 19 Nov · The script start had hindsight

*Correction*

Its formula needs only the demonstrations and the noise schedule, with no rollouts or training. But the working version came from hindsight twice.

**Why:** The idea came from reading arm E's networks. The first version, on zeros, failed in training, and keeping the random weights was the fix found after that failure. No number was tuned to scores.

**Led to:** The write-up calls it a statistics start designed after seeing arm E's networks and revised once. For the next tasks, the script baseline gets written first, before any writer network or training result.

### 19 Nov · Keep and disclose torch use

*Justin's call*

The writers' Python could import torch and jax. Three computed gradient sizes at their drafts. None took a training step.

**Why:** No rule was broken, but the tool was described as numpy only.

**Led to:** All networks kept and marked † or ‡. The write-up will say torch and jax were importable. On 22 Nov the B writer for 10 demos, seed 44, estimated gradient sizes in numpy instead; it is marked § and disclosed the same way.

### 19 Nov · Script start at full length

*Justin's call*

3 full-length runs of the script start on the A5000, seeds 42 to 44.

**Why:** Tests whether the small final-score edge of A, B and C over random survives against a start with no LLM.

**Led to:** Done on 20 Nov: 0.92, 0.94 and 0.95, mean 0.94. See the finding below.

### 20 Nov · Script-start sweep complete

*Finding*

All 5 seeds at every budget. At 4,242 steps it scores 0.90 (random 0.53); at 8,442 steps 0.92 (random 0.88).

**Why:** The longer budgets had only 2 seeds before.

**Led to:** It stays level with B and A, the best LLM starts, at every budget from 2,142 steps up.

### 20 Nov · Script start seed 44 to the A40

*Justin's call*

The A5000 must run one job at a time to stay under its 16 GB memory limit, so seed 44 would have waited until about 2 AM.

**Why:** The A40 was nearly empty. Seed 43 stays on the A5000.

**Led to:** Seed 44's records are saved well before the A40's wipe at 03:19 PT on 21 Nov.

### 20 Nov · Keep the trained networks, for free

*Justin's call*

The A40's final networks (the scored copy only, about 11 GB for 42 runs) are copied to the cluster's long-term storage before the wipe.

**Why:** They allow re-testing the trained policies and measuring how far training moved the weights. GitHub storage would have gone over Aneesh's free allowance.

**Led to:** Nothing goes to GitHub. The saved network is from the last evaluation; the final score averages the last 10.

### 20 Nov · 30 demos: no lasting edge

*Finding*

With 3 seeds each, A, B, C and E finish at 0.53 to 0.57; random finishes at 0.55. Their early leads fade by the end of training.

**Why:** With fewer demonstrations a head start had the most room to matter.

**Led to:** D at 30 demos is the last arm still running there.

### 20 Nov · Script start ties the best arm at full length

*Finding*

3 seeds finish at 0.92, 0.94 and 0.95, mean 0.94: level with arm A (0.94) and above random (0.89). Two of its seeds beat every random run.

**Why:** This tests whether the small final edge of the LLM arms survives against a start with no LLM. It does not.

**Led to:** With the hindsight caveat, the Push-T result is a fast start that a closed-form script reproduces, and a final edge of at most 0.05.

### 21 Nov · 10-demo records by plain git, never LFS

*Justin's call*

The 10-demo writers need the control runs' records (about 1.1 GB), which sit on the cluster and the PC. They reach the Mac as a temporary branch of small plain-git parts, deleted once checked.

**Why:** Justin ruled out anything with any chance of a charge, including GitHub's large-file storage on Aneesh's account. Plain git has no billing.

**Led to:** Aneesh approved a one-off transfer from the cluster; it failed at its first step. The PC is retraining the 3 random 10-demo controls to send its own copy.

### 22 Nov · 10 demos: slowing training gives no gain

*Finding*

All three B writers at 10 demos chose, independently, to slow most layers' training without changing the network's output. They finish at 0.28, 0.31 and 0.32 (mean 0.30), equal to their random controls (0.30).

**Why:** The aim was to stay at the controls' early best (about 0.39) instead of overfitting down to 0.30.

**Led to:** The drop came anyway. The layers they could not slow likely still memorise the 10 demos, the risk one writer flagged. Of the A writers, seed 44 found that a hand-written controller starts near 0.5 but training erases it; seed 43 protected its hand-built part.

### 23 Nov · 10 demos: no lasting edge either

*Finding*

A at 10 demos finishes at 0.27, 0.33 and 0.26 (mean 0.29), B at 0.30; random is 0.31. E (0.38) is the only start clearly above random at 10 demos; C is at 0.33 and D at 0.31.

**Why:** With the fewest demonstrations a head start had the most room to matter.

**Led to:** A seed 43's hand-built start reached 0.53 at its second evaluation, the best early score at 10 demos, then declined to 0.33. The pattern matches 30 demos: a fast start that training does not keep.

### 23 Nov · F at 90 demos: level with the best

*Finding*

With its own writer per seed, F finishes at 0.93, 0.94 and 0.95 (mean 0.94): level with A (0.94) and the script start (0.94), above random (0.89).

**Why:** F's writers saw every other arm's network and full training curves, so this asks whether hindsight from finished runs beats a single good idea.

**Led to:** It does not: F's margin over the no-LLM script start is about 0.003. Seeds 43 and 44 ran on the A5000; their curves joined the charts on 26 Nov, after the cluster's runner restarted. Seed 44's network is the same as A's seed 44, and gave the same score on both machines (0.951).

### 24 Nov · F at 10 demos: one seed keeps more of its start

*Finding*

F finishes at 0.35, 0.42 and 0.30 (mean 0.36), against random 0.31. Only E (0.38) is higher, and F's seed spread (0.30 to 0.42) is as large as its gap to random.

**Why:** F's writers saw every 10-demo network and full curve, including A seed 43's early 0.53 and its decline to 0.33.

**Led to:** Seed 43 rescaled A seed 43's network so training moves it 8 to 24 times more slowly. It reached 0.61, the best single evaluation at 10 demos, and finished at 0.42, against 0.33 for A's run and above all six random 10-demo runs (0.28 to 0.33). Slowing random-like starts failed for B, so one seed cannot settle it. Seed 44 cut C to about 195,000 trainable weights and finished at 0.30, below its control.

### At the end of the runs · All 72 runs trained

*Status*

The last three runs, F at 10 demos, finished on the PC by 20:32 UTC on 24 Nov, with no failures and no invalid training steps. Every planned condition now has three finished seeds.

**Why:** Justin kept A, B and F at every demo count on 17 Nov, since there could be new trends. The 10-demo writers saw the PC's control records, not the A40's.

**Led to:** Next: interpret the results (why the head start fades, and error bars on every gap), then agree a robot-task design before anything launches. Every run's full curve is now on the charts.

### Next · Tasks without a formula

*Next*

Image-based diffusion, robot behavior cloning and a PPO game agent, as in the original plan.

**Why:** On state-based Push-T a closed-form statistics start matches the LLM. The LLM's value has to show where no such formula exists.

**Led to:** Push-T becomes the clean first case, with the script baseline next to the LLM arms. On each new task the script baseline is written before any writer runs, so it carries no hindsight.

