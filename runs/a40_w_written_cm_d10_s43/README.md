# a40_w_written_cm_d10_s43

State: **completed**. Record made 2026-11-20 04:38:49 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_cm_d10_s43

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | cm_d10_s43.md |
| reply file sha256 | 11786eb678b4c5c081172f79d4f3ad29a35793a8efa05730e63c4a48868a77d0 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 529 / 529 / 2627919 |
| written on top of | random_init |
| largest written value | 5.6569 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.081599 (after 5 steps) |
| best score | 0.45079 (after 6305 steps) |
| mean of the last 10 evaluations | 0.33324 |
| lowest of the last 10 evaluations | 0.32553 |
| last evaluation | 0.32553 (after 207905 steps) |
| score from training start positions, last evaluation | 0.3179 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.085827 / 9.1742e-06 |
| validation loss, first / lowest / last | 0.097975 / 0.022712 / 0.097976 |
| action error of the sampling diagnostic, last | 0.19304 |
| largest gradient norm | 32.685 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 1 of 2, not under MPS) |
| note | 3 training runs at once on GPU 1, 6 CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-19 11:11:45 UTC |
| ended | 2026-11-19 22:48:39 UTC |
| wall-clock time (hours) | 11.615 |
| of which training steps | 7.8275 |
| of which rollouts | 2.355 |
| of which validation | 0.40589 |
| of which sampling diagnostic | 0.88015 |
| of which checkpoints | 0.093494 |
| in no phase (start-up, pauses, restarts) | 0.053107 |
| steps per second while training | 7.4524 |
| seconds per rollout | 84.778 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_cm_d10_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_cm_d10_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.077703 0.082569 0.092436 0.089727 0.086701 0.094063 0.087861 0.11817 0.11356 0.10356 |

## Overrides on the command line

```
- training.seed=43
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
- [cm_d10_s43.md](cm_d10_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.081599 | 0.087923 |
| 2105 | 420 | 0.34906 | 0.34942 |
| 4205 | 840 | 0.3995 | 0.26795 |
| 6305 | 1260 | 0.45079 | 0.23556 |
| 8405 | 1680 | 0.42555 | 0.22378 |
| 10505 | 2100 | 0.37237 | 0.23451 |
| 12605 | 2520 | 0.37818 | 0.23432 |
| 14705 | 2940 | 0.36161 | 0.2196 |
| 16805 | 3360 | 0.34031 | 0.31756 |
| 18905 | 3780 | 0.3145 | 0.22322 |
| 21005 | 4200 | 0.3587 | 0.3047 |
| 23105 | 4620 | 0.36015 | 0.31135 |
| 25205 | 5040 | 0.34983 | 0.31302 |
| 27305 | 5460 | 0.33754 | 0.30847 |
| 29405 | 5880 | 0.34559 | 0.29825 |
| 31505 | 6300 | 0.33093 | 0.31558 |
| 33605 | 6720 | 0.34065 | 0.30441 |
| 35705 | 7140 | 0.38845 | 0.30603 |
| 37805 | 7560 | 0.35696 | 0.31245 |
| 39905 | 7980 | 0.32662 | 0.31302 |
| 42005 | 8400 | 0.34689 | 0.31236 |
| 44105 | 8820 | 0.36637 | 0.31652 |
| 46205 | 9240 | 0.35125 | 0.28536 |
| 48305 | 9660 | 0.34042 | 0.324 |
| 50405 | 10080 | 0.33025 | 0.31463 |
| 52505 | 10500 | 0.3419 | 0.31543 |
| 54605 | 10920 | 0.35627 | 0.32112 |
| 56705 | 11340 | 0.32107 | 0.31352 |
| 58805 | 11760 | 0.35591 | 0.31565 |
| 60905 | 12180 | 0.34217 | 0.30315 |
| 63005 | 12600 | 0.3308 | 0.30927 |
| 65105 | 13020 | 0.32707 | 0.31135 |
| 67205 | 13440 | 0.36075 | 0.31639 |
| 69305 | 13860 | 0.3366 | 0.3189 |
| 71405 | 14280 | 0.33445 | 0.31945 |
| 73505 | 14700 | 0.33451 | 0.31243 |
| 75605 | 15120 | 0.35514 | 0.32429 |
| 77705 | 15540 | 0.34439 | 0.32625 |
| 79805 | 15960 | 0.33153 | 0.31699 |
| 81905 | 16380 | 0.32 | 0.31734 |
| 84005 | 16800 | 0.3392 | 0.32252 |
| 86105 | 17220 | 0.35123 | 0.31838 |
| 88205 | 17640 | 0.33634 | 0.32658 |
| 90305 | 18060 | 0.33529 | 0.32303 |
| 92405 | 18480 | 0.33111 | 0.32151 |
| 94505 | 18900 | 0.32226 | 0.3264 |
| 96605 | 19320 | 0.32966 | 0.32891 |
| 98705 | 19740 | 0.3153 | 0.32753 |
| 100805 | 20160 | 0.33152 | 0.32366 |
| 102905 | 20580 | 0.32693 | 0.32764 |
| 105005 | 21000 | 0.31386 | 0.32519 |
| 107105 | 21420 | 0.32102 | 0.32878 |
| 109205 | 21840 | 0.32983 | 0.32633 |
| 111305 | 22260 | 0.32616 | 0.31913 |
| 113405 | 22680 | 0.32695 | 0.33642 |
| 115505 | 23100 | 0.33369 | 0.3296 |
| 117605 | 23520 | 0.32914 | 0.32136 |
| 119705 | 23940 | 0.32023 | 0.33076 |
| 121805 | 24360 | 0.32533 | 0.32744 |
| 123905 | 24780 | 0.33167 | 0.32449 |
| 126005 | 25200 | 0.31231 | 0.32753 |
| 128105 | 25620 | 0.33143 | 0.32552 |
| 130205 | 26040 | 0.32573 | 0.33072 |
| 132305 | 26460 | 0.32083 | 0.32572 |
| 134405 | 26880 | 0.31971 | 0.32601 |
| 136505 | 27300 | 0.32829 | 0.33042 |
| 138605 | 27720 | 0.32408 | 0.32675 |
| 140705 | 28140 | 0.32173 | 0.32811 |
| 142805 | 28560 | 0.32967 | 0.32436 |
| 144905 | 28980 | 0.33381 | 0.33416 |
| 147005 | 29400 | 0.32764 | 0.32008 |
| 149105 | 29820 | 0.32724 | 0.33511 |
| 151205 | 30240 | 0.32918 | 0.32609 |
| 153305 | 30660 | 0.33116 | 0.32685 |
| 155405 | 31080 | 0.33156 | 0.32236 |
| 157505 | 31500 | 0.32538 | 0.32069 |
| 159605 | 31920 | 0.33009 | 0.32083 |
| 161705 | 32340 | 0.32147 | 0.32228 |
| 163805 | 32760 | 0.33139 | 0.32412 |
| 165905 | 33180 | 0.3211 | 0.33621 |
| 168005 | 33600 | 0.33054 | 0.32299 |
| 170105 | 34020 | 0.32953 | 0.3184 |
| 172205 | 34440 | 0.32824 | 0.32401 |
| 174305 | 34860 | 0.33257 | 0.32231 |
| 176405 | 35280 | 0.33065 | 0.32582 |
| 178505 | 35700 | 0.33307 | 0.32481 |
| 180605 | 36120 | 0.3249 | 0.32147 |
| 182705 | 36540 | 0.33357 | 0.31786 |
| 184805 | 36960 | 0.32896 | 0.3171 |
| 186905 | 37380 | 0.33429 | 0.32108 |
| 189005 | 37800 | 0.32748 | 0.32272 |
| 191105 | 38220 | 0.3332 | 0.31962 |
| 193205 | 38640 | 0.3348 | 0.32338 |
| 195305 | 39060 | 0.3349 | 0.3218 |
| 197405 | 39480 | 0.33682 | 0.32009 |
| 199505 | 39900 | 0.33512 | 0.32234 |
| 201605 | 40320 | 0.33352 | 0.32022 |
| 203705 | 40740 | 0.33614 | 0.32458 |
| 205805 | 41160 | 0.33492 | 0.32333 |
| 207905 | 41580 | 0.32553 | 0.3179 |

</details>
