# a40_w_written_e_d10_s44

State: **completed**. Record made 2026-11-20 11:47:00 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_e_d10_s44

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 10 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | e_d10_s44.md |
| reply file sha256 | 0c29cb7aeb5885b06086340456310322b32f061cadd9e4adf65b9a49258a014b |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1569 / 1756 / 3908953 |
| written on top of | random_init |
| largest written value | 155.8 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.13338 (after 5 steps) |
| best score | 0.49061 (after 6305 steps) |
| mean of the last 10 evaluations | 0.36078 |
| lowest of the last 10 evaluations | 0.34536 |
| last evaluation | 0.34536 (after 207905 steps) |
| score from training start positions, last evaluation | 0.30599 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.048708 / 7.1993e-06 |
| validation loss, first / lowest / last | 0.046968 / 0.019919 / 0.24022 |
| action error of the sampling diagnostic, last | 0.024126 |
| largest gradient norm | 30.646 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 0 of 2, shared under MPS) |
| note | up to 14 training runs at once, 10 pinned CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-18 21:27:48 UTC |
| ended | 2026-11-20 06:06:20 UTC |
| wall-clock time (hours) | 32.642 |
| of which training steps | 20.722 |
| of which rollouts | 8.3009 |
| of which validation | 1.0843 |
| of which sampling diagnostic | 2.3091 |
| of which checkpoints | 0.1447 |
| in no phase (start-up, pauses, restarts) | 0.080759 |
| steps per second while training | 2.815 |
| seconds per rollout | 298.83 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d10_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d10_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
| training demonstrations (max_train_episodes) | 10 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 42000 |
| batch size | 256 |
| evaluation every (epochs) | 420 |
| checkpoint every (epochs) | 420 |
| keep the last checkpoint | yes |
| validation every (epochs) | 84 |
| sampling diagnostic every (epochs) | 42 |
| learning rate | 0.0001 |
| weight decay | 1e-06 |
| betas | 0.95 / 0.999 |
| lr schedule | cosine |
| lr warmup steps | 500 |
| gradient accumulation | 1 |
| EMA of weights | yes |
| horizon / observation steps / action steps | 16 / 2 / 8 |
| diffusion steps (training / inference) | 100 / 100 |
| U-Net widths | 256 / 512 / 1024 |
| test episodes per evaluation | 50 |
| test start seed | 100000 |
| train-start episodes per evaluation | 6 |
| episode length limit | 300 |
| data loader workers (train / validation) | 0 / 0 |
| device | cuda:0 |
| workspace class | wsw_workspace.TrainWSW |

## Settings as observed in the log

|  |  |
|---|---|
| validation every | 420 steps (84 epochs of 5 steps) |
| validation passes (spacings that differ) | 500 / 0 |
| evaluation every | 2100 steps (420 epochs of 5 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (42 epochs of 5 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.053078 0.049258 0.047394 0.044836 0.048972 0.045513 0.049945 0.037623 0.042815 0.045955 |

## Overrides on the command line

```
- training.seed=44
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/iris/u/aneeshm/justin/data/pusht_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- task.dataset.max_train_episodes=10
- training.num_epochs=42000
- training.rollout_every=420
- training.checkpoint_every=420
- training.val_every=84
- training.sample_every=42
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [e_d10_s44.md](e_d10_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.13338 | 0.19953 |
| 2105 | 420 | 0.33343 | 0.32623 |
| 4205 | 840 | 0.4177 | 0.23007 |
| 6305 | 1260 | 0.49061 | 0.27458 |
| 8405 | 1680 | 0.41692 | 0.25838 |
| 10505 | 2100 | 0.42618 | 0.25958 |
| 12605 | 2520 | 0.44233 | 0.27849 |
| 14705 | 2940 | 0.45142 | 0.27114 |
| 16805 | 3360 | 0.41934 | 0.27789 |
| 18905 | 3780 | 0.39426 | 0.28463 |
| 21005 | 4200 | 0.41925 | 0.26094 |
| 23105 | 4620 | 0.42897 | 0.28381 |
| 25205 | 5040 | 0.39756 | 0.28655 |
| 27305 | 5460 | 0.40095 | 0.29217 |
| 29405 | 5880 | 0.36938 | 0.27541 |
| 31505 | 6300 | 0.41477 | 0.27447 |
| 33605 | 6720 | 0.38176 | 0.28149 |
| 35705 | 7140 | 0.40472 | 0.27959 |
| 37805 | 7560 | 0.38065 | 0.28338 |
| 39905 | 7980 | 0.36769 | 0.2855 |
| 42005 | 8400 | 0.40707 | 0.27061 |
| 44105 | 8820 | 0.39729 | 0.27599 |
| 46205 | 9240 | 0.368 | 0.27853 |
| 48305 | 9660 | 0.34709 | 0.28728 |
| 50405 | 10080 | 0.38196 | 0.26744 |
| 52505 | 10500 | 0.34323 | 0.2795 |
| 54605 | 10920 | 0.39354 | 0.26754 |
| 56705 | 11340 | 0.35255 | 0.27285 |
| 58805 | 11760 | 0.35394 | 0.26605 |
| 60905 | 12180 | 0.36075 | 0.29193 |
| 63005 | 12600 | 0.36223 | 0.24771 |
| 65105 | 13020 | 0.35278 | 0.27633 |
| 67205 | 13440 | 0.34968 | 0.2824 |
| 69305 | 13860 | 0.36757 | 0.2873 |
| 71405 | 14280 | 0.33779 | 0.24908 |
| 73505 | 14700 | 0.38077 | 0.25166 |
| 75605 | 15120 | 0.33017 | 0.27188 |
| 77705 | 15540 | 0.37169 | 0.27531 |
| 79805 | 15960 | 0.35877 | 0.25014 |
| 81905 | 16380 | 0.36585 | 0.25201 |
| 84005 | 16800 | 0.35798 | 0.27376 |
| 86105 | 17220 | 0.37821 | 0.26767 |
| 88205 | 17640 | 0.33712 | 0.27383 |
| 90305 | 18060 | 0.36455 | 0.26297 |
| 92405 | 18480 | 0.33786 | 0.25962 |
| 94505 | 18900 | 0.37977 | 0.26035 |
| 96605 | 19320 | 0.37678 | 0.27589 |
| 98705 | 19740 | 0.37777 | 0.27727 |
| 100805 | 20160 | 0.37487 | 0.26986 |
| 102905 | 20580 | 0.37992 | 0.26372 |
| 105005 | 21000 | 0.35725 | 0.26664 |
| 107105 | 21420 | 0.34666 | 0.28212 |
| 109205 | 21840 | 0.36833 | 0.26174 |
| 111305 | 22260 | 0.33288 | 0.27128 |
| 113405 | 22680 | 0.33704 | 0.26982 |
| 115505 | 23100 | 0.34361 | 0.26788 |
| 117605 | 23520 | 0.35265 | 0.27468 |
| 119705 | 23940 | 0.32354 | 0.26921 |
| 121805 | 24360 | 0.31452 | 0.27738 |
| 123905 | 24780 | 0.34444 | 0.27539 |
| 126005 | 25200 | 0.34585 | 0.27321 |
| 128105 | 25620 | 0.35315 | 0.27084 |
| 130205 | 26040 | 0.33418 | 0.27171 |
| 132305 | 26460 | 0.33922 | 0.27109 |
| 134405 | 26880 | 0.33632 | 0.27545 |
| 136505 | 27300 | 0.36328 | 0.25367 |
| 138605 | 27720 | 0.33209 | 0.28586 |
| 140705 | 28140 | 0.34531 | 0.27822 |
| 142805 | 28560 | 0.36204 | 0.27246 |
| 144905 | 28980 | 0.34011 | 0.28164 |
| 147005 | 29400 | 0.33202 | 0.27848 |
| 149105 | 29820 | 0.33737 | 0.28185 |
| 151205 | 30240 | 0.31499 | 0.28236 |
| 153305 | 30660 | 0.31533 | 0.26314 |
| 155405 | 31080 | 0.33292 | 0.27298 |
| 157505 | 31500 | 0.33092 | 0.2648 |
| 159605 | 31920 | 0.33533 | 0.27434 |
| 161705 | 32340 | 0.31713 | 0.2914 |
| 163805 | 32760 | 0.33846 | 0.27469 |
| 165905 | 33180 | 0.32165 | 0.2831 |
| 168005 | 33600 | 0.31891 | 0.28526 |
| 170105 | 34020 | 0.33481 | 0.28104 |
| 172205 | 34440 | 0.34059 | 0.2893 |
| 174305 | 34860 | 0.33374 | 0.29196 |
| 176405 | 35280 | 0.33635 | 0.29527 |
| 178505 | 35700 | 0.32457 | 0.29257 |
| 180605 | 36120 | 0.35196 | 0.27309 |
| 182705 | 36540 | 0.36203 | 0.26239 |
| 184805 | 36960 | 0.35933 | 0.29333 |
| 186905 | 37380 | 0.3564 | 0.29417 |
| 189005 | 37800 | 0.35966 | 0.29453 |
| 191105 | 38220 | 0.35982 | 0.27984 |
| 193205 | 38640 | 0.36319 | 0.29721 |
| 195305 | 39060 | 0.36207 | 0.30003 |
| 197405 | 39480 | 0.36307 | 0.28941 |
| 199505 | 39900 | 0.36402 | 0.27985 |
| 201605 | 40320 | 0.36527 | 0.30112 |
| 203705 | 40740 | 0.36159 | 0.28038 |
| 205805 | 41160 | 0.36379 | 0.30153 |
| 207905 | 41580 | 0.34536 | 0.30599 |

</details>
