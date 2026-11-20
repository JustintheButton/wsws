# ws17_w_written_am_d30_s42

State: **completed**. Record made 2026-11-20 19:05:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_am_d30_s42

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | am_d30_s42.md |
| reply file sha256 | d5d6655abe1941b4d30df5d904827866c6f7a2584cf5fee65d5d751c59369256 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1376 / 1813 / 8262096 |
| written on top of | random_init |
| largest written value | 1.92e+05 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.54805 (after 14 steps) |
| best score | 0.68351 (after 6314 steps) |
| mean of the last 10 evaluations | 0.53091 |
| lowest of the last 10 evaluations | 0.50388 |
| last evaluation | 0.54812 (after 207914 steps) |
| score from training start positions, last evaluation | 0.90845 |
| first reached 0.5 | 14 steps (= epoch 0.33333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.093519 / 5.7107e-05 |
| validation loss, first / lowest / last | 0.092538 / 0.01442 / 0.087927 |
| action error of the sampling diagnostic, last | 2.2701 |
| largest gradient norm | 35.465 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | ws17 RTX A5000 |
| host name | iris-ws-17.stanford.edu |
| GPU | NVIDIA RTX A5000 24 GB (shared with another user job) |
| note | none |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-20 05:54:06 UTC |
| ended | 2026-11-20 16:20:40 UTC |
| wall-clock time (hours) | 10.443 |
| of which training steps | 6.8967 |
| of which rollouts | 2.2938 |
| of which validation | 0.35464 |
| of which sampling diagnostic | 0.85709 |
| of which checkpoints | 0.034441 |
| in no phase (start-up, pauses, restarts) | 0.0060175 |
| steps per second while training | 8.4581 |
| seconds per rollout | 82.577 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_am_d30_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_am_d30_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
| training demonstrations (max_train_episodes) | 30 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 15000 |
| batch size | 256 |
| evaluation every (epochs) | 150 |
| checkpoint every (epochs) | 150 |
| keep the last checkpoint | yes |
| validation every (epochs) | 30 |
| sampling diagnostic every (epochs) | 15 |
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
| validation every | 420 steps (30 epochs of 14 steps) |
| validation passes (spacings that differ) | 500 / 0 |
| evaluation every | 2100 steps (150 epochs of 14 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (15 epochs of 14 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.097448 0.079871 0.1167 0.11586 0.086066 0.066497 0.098379 0.10261 0.10066 0.074634 |

## Overrides on the command line

```
- training.seed=42
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/iris/u/aneeshm/justin/data/pusht_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- task.dataset.max_train_episodes=30
- training.num_epochs=15000
- training.rollout_every=150
- training.checkpoint_every=150
- training.val_every=30
- training.sample_every=15
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [am_d30_s42.md](am_d30_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.54805 | 0.54819 |
| 2114 | 150 | 0.60676 | 0.81009 |
| 4214 | 300 | 0.59502 | 0.77119 |
| 6314 | 450 | 0.68351 | 0.85497 |
| 8414 | 600 | 0.66816 | 0.99333 |
| 10514 | 750 | 0.61147 | 0.99865 |
| 12614 | 900 | 0.6645 | 0.96708 |
| 14714 | 1050 | 0.63113 | 0.98442 |
| 16814 | 1200 | 0.56116 | 0.97469 |
| 18914 | 1350 | 0.5389 | 0.99589 |
| 21014 | 1500 | 0.60618 | 0.99396 |
| 23114 | 1650 | 0.57606 | 0.91352 |
| 25214 | 1800 | 0.60868 | 0.99572 |
| 27314 | 1950 | 0.57274 | 0.91296 |
| 29414 | 2100 | 0.59496 | 0.9122 |
| 31514 | 2250 | 0.51415 | 0.9063 |
| 33614 | 2400 | 0.53804 | 0.76132 |
| 35714 | 2550 | 0.56378 | 0.80058 |
| 37814 | 2700 | 0.63238 | 0.90292 |
| 39914 | 2850 | 0.56885 | 0.89852 |
| 42014 | 3000 | 0.49441 | 0.88925 |
| 44114 | 3150 | 0.55736 | 0.90099 |
| 46214 | 3300 | 0.56418 | 0.82267 |
| 48314 | 3450 | 0.58445 | 0.89275 |
| 50414 | 3600 | 0.57252 | 0.88289 |
| 52514 | 3750 | 0.53974 | 0.94567 |
| 54614 | 3900 | 0.55618 | 0.90014 |
| 56714 | 4050 | 0.54934 | 0.83578 |
| 58814 | 4200 | 0.58021 | 0.85858 |
| 60914 | 4350 | 0.52478 | 0.89407 |
| 63014 | 4500 | 0.55255 | 0.90978 |
| 65114 | 4650 | 0.53871 | 0.87627 |
| 67214 | 4800 | 0.53647 | 0.88481 |
| 69314 | 4950 | 0.51908 | 0.79028 |
| 71414 | 5100 | 0.50253 | 0.90451 |
| 73514 | 5250 | 0.56914 | 0.97996 |
| 75614 | 5400 | 0.5402 | 0.81154 |
| 77714 | 5550 | 0.57851 | 0.91051 |
| 79814 | 5700 | 0.52827 | 0.90872 |
| 81914 | 5850 | 0.51294 | 0.90436 |
| 84014 | 6000 | 0.58095 | 0.80306 |
| 86114 | 6150 | 0.59096 | 0.90199 |
| 88214 | 6300 | 0.50794 | 0.77188 |
| 90314 | 6450 | 0.57655 | 0.77954 |
| 92414 | 6600 | 0.5217 | 0.95884 |
| 94514 | 6750 | 0.54954 | 0.77366 |
| 96614 | 6900 | 0.51416 | 0.84814 |
| 98714 | 7050 | 0.55835 | 0.93923 |
| 100814 | 7200 | 0.5575 | 0.90442 |
| 102914 | 7350 | 0.54791 | 0.79591 |
| 105014 | 7500 | 0.53447 | 0.91189 |
| 107114 | 7650 | 0.53669 | 0.88942 |
| 109214 | 7800 | 0.59645 | 0.73148 |
| 111314 | 7950 | 0.53259 | 0.89072 |
| 113414 | 8100 | 0.51464 | 0.75366 |
| 115514 | 8250 | 0.48376 | 0.88525 |
| 117614 | 8400 | 0.56531 | 0.94969 |
| 119714 | 8550 | 0.53178 | 0.90547 |
| 121814 | 8700 | 0.50137 | 0.8594 |
| 123914 | 8850 | 0.49831 | 0.86586 |
| 126014 | 9000 | 0.53854 | 0.88112 |
| 128114 | 9150 | 0.5461 | 0.90406 |
| 130214 | 9300 | 0.55223 | 0.8823 |
| 132314 | 9450 | 0.5825 | 0.91526 |
| 134414 | 9600 | 0.5109 | 0.79774 |
| 136514 | 9750 | 0.51601 | 0.88947 |
| 138614 | 9900 | 0.585 | 0.77332 |
| 140714 | 10050 | 0.52814 | 0.90614 |
| 142814 | 10200 | 0.5258 | 0.91287 |
| 144914 | 10350 | 0.51025 | 0.91306 |
| 147014 | 10500 | 0.52976 | 0.79465 |
| 149114 | 10650 | 0.51604 | 0.71609 |
| 151214 | 10800 | 0.53613 | 0.86671 |
| 153314 | 10950 | 0.55094 | 0.79628 |
| 155414 | 11100 | 0.50627 | 0.79868 |
| 157514 | 11250 | 0.53141 | 0.90069 |
| 159614 | 11400 | 0.56662 | 0.89155 |
| 161714 | 11550 | 0.56415 | 0.91168 |
| 163814 | 11700 | 0.54065 | 0.89197 |
| 165914 | 11850 | 0.52861 | 0.77758 |
| 168014 | 12000 | 0.52941 | 0.79494 |
| 170114 | 12150 | 0.53122 | 0.90987 |
| 172214 | 12300 | 0.51541 | 0.90792 |
| 174314 | 12450 | 0.54108 | 0.91878 |
| 176414 | 12600 | 0.53719 | 0.90847 |
| 178514 | 12750 | 0.5244 | 0.80593 |
| 180614 | 12900 | 0.53474 | 0.91462 |
| 182714 | 13050 | 0.52576 | 0.91345 |
| 184814 | 13200 | 0.54903 | 0.91422 |
| 186914 | 13350 | 0.52432 | 0.91317 |
| 189014 | 13500 | 0.53273 | 0.80479 |
| 191114 | 13650 | 0.50388 | 0.80844 |
| 193214 | 13800 | 0.53249 | 0.91358 |
| 195314 | 13950 | 0.51638 | 0.90827 |
| 197414 | 14100 | 0.53008 | 0.91447 |
| 199514 | 14250 | 0.51725 | 0.81395 |
| 201614 | 14400 | 0.55477 | 0.84059 |
| 203714 | 14550 | 0.53605 | 0.90026 |
| 205814 | 14700 | 0.53732 | 0.78398 |
| 207914 | 14850 | 0.54812 | 0.90845 |

</details>
