# a40_random_d10_s42

State: **completed**. Record made 2026-11-19 09:08:35 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d10_s42

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11835 (after 5 steps) |
| best score | 0.42149 (after 16805 steps) |
| mean of the last 10 evaluations | 0.30082 |
| lowest of the last 10 evaluations | 0.28601 |
| last evaluation | 0.28866 (after 207905 steps) |
| score from training start positions, last evaluation | 0.25503 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0519 / 1.32e-05 |
| validation loss, first / lowest / last | 1.0441 / 0.024954 / 0.15927 |
| action error of the sampling diagnostic, last | 0.015164 |
| largest gradient norm | 4.3685 |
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
| started | 2026-11-17 12:38:08 UTC |
| ended | 2026-11-19 04:15:48 UTC |
| wall-clock time (hours) | 39.628 |
| of which training steps | 25.487 |
| of which rollouts | 9.7798 |
| of which validation | 1.3221 |
| of which sampling diagnostic | 2.8261 |
| of which checkpoints | 0.13752 |
| in no phase (start-up, pauses, restarts) | 0.075227 |
| steps per second while training | 2.2887 |
| seconds per rollout | 352.07 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d10_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 1.0511 1.0479 1.0506 1.0579 1.052 1.0437 1.029 1.0183 1.0218 1.0236 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.11835 | 0.22745 |
| 2105 | 420 | 0.2286 | 0.21056 |
| 4205 | 840 | 0.31214 | 0.26284 |
| 6305 | 1260 | 0.34503 | 0.31117 |
| 8405 | 1680 | 0.36591 | 0.33842 |
| 10505 | 2100 | 0.37348 | 0.42552 |
| 12605 | 2520 | 0.38635 | 0.31085 |
| 14705 | 2940 | 0.40117 | 0.30034 |
| 16805 | 3360 | 0.42149 | 0.32395 |
| 18905 | 3780 | 0.40381 | 0.34037 |
| 21005 | 4200 | 0.42066 | 0.33785 |
| 23105 | 4620 | 0.3926 | 0.33535 |
| 25205 | 5040 | 0.36944 | 0.31745 |
| 27305 | 5460 | 0.38512 | 0.29671 |
| 29405 | 5880 | 0.36243 | 0.30615 |
| 31505 | 6300 | 0.37006 | 0.33611 |
| 33605 | 6720 | 0.38256 | 0.30853 |
| 35705 | 7140 | 0.33693 | 0.33322 |
| 37805 | 7560 | 0.35584 | 0.34403 |
| 39905 | 7980 | 0.35885 | 0.31262 |
| 42005 | 8400 | 0.33927 | 0.32224 |
| 44105 | 8820 | 0.36373 | 0.30591 |
| 46205 | 9240 | 0.35879 | 0.3277 |
| 48305 | 9660 | 0.31282 | 0.3349 |
| 50405 | 10080 | 0.32632 | 0.31703 |
| 52505 | 10500 | 0.31842 | 0.30329 |
| 54605 | 10920 | 0.33971 | 0.30666 |
| 56705 | 11340 | 0.33421 | 0.28121 |
| 58805 | 11760 | 0.31156 | 0.32829 |
| 60905 | 12180 | 0.33342 | 0.30707 |
| 63005 | 12600 | 0.31977 | 0.30952 |
| 65105 | 13020 | 0.32007 | 0.32198 |
| 67205 | 13440 | 0.31828 | 0.30968 |
| 69305 | 13860 | 0.31491 | 0.30885 |
| 71405 | 14280 | 0.33119 | 0.32646 |
| 73505 | 14700 | 0.3049 | 0.3265 |
| 75605 | 15120 | 0.31522 | 0.29163 |
| 77705 | 15540 | 0.33121 | 0.29534 |
| 79805 | 15960 | 0.32517 | 0.29284 |
| 81905 | 16380 | 0.33288 | 0.2976 |
| 84005 | 16800 | 0.34311 | 0.30604 |
| 86105 | 17220 | 0.33263 | 0.30335 |
| 88205 | 17640 | 0.3144 | 0.30434 |
| 90305 | 18060 | 0.31406 | 0.30634 |
| 92405 | 18480 | 0.30797 | 0.29112 |
| 94505 | 18900 | 0.31437 | 0.30078 |
| 96605 | 19320 | 0.31208 | 0.29826 |
| 98705 | 19740 | 0.3091 | 0.30446 |
| 100805 | 20160 | 0.32758 | 0.29801 |
| 102905 | 20580 | 0.31826 | 0.30416 |
| 105005 | 21000 | 0.30998 | 0.29877 |
| 107105 | 21420 | 0.31544 | 0.30791 |
| 109205 | 21840 | 0.32624 | 0.29853 |
| 111305 | 22260 | 0.32908 | 0.29357 |
| 113405 | 22680 | 0.31671 | 0.30209 |
| 115505 | 23100 | 0.30612 | 0.30209 |
| 117605 | 23520 | 0.31276 | 0.30536 |
| 119705 | 23940 | 0.3149 | 0.30519 |
| 121805 | 24360 | 0.31353 | 0.30051 |
| 123905 | 24780 | 0.31205 | 0.30268 |
| 126005 | 25200 | 0.31407 | 0.30332 |
| 128105 | 25620 | 0.30891 | 0.28979 |
| 130205 | 26040 | 0.32632 | 0.30356 |
| 132305 | 26460 | 0.31387 | 0.30225 |
| 134405 | 26880 | 0.31364 | 0.30325 |
| 136505 | 27300 | 0.32302 | 0.30261 |
| 138605 | 27720 | 0.33616 | 0.30204 |
| 140705 | 28140 | 0.32447 | 0.30086 |
| 142805 | 28560 | 0.32092 | 0.30186 |
| 144905 | 28980 | 0.32408 | 0.30386 |
| 147005 | 29400 | 0.33252 | 0.30394 |
| 149105 | 29820 | 0.32674 | 0.30417 |
| 151205 | 30240 | 0.33201 | 0.29966 |
| 153305 | 30660 | 0.32638 | 0.30242 |
| 155405 | 31080 | 0.32706 | 0.30193 |
| 157505 | 31500 | 0.32708 | 0.3028 |
| 159605 | 31920 | 0.33667 | 0.2972 |
| 161705 | 32340 | 0.33878 | 0.29962 |
| 163805 | 32760 | 0.32539 | 0.29917 |
| 165905 | 33180 | 0.3267 | 0.30079 |
| 168005 | 33600 | 0.32228 | 0.29963 |
| 170105 | 34020 | 0.30793 | 0.29543 |
| 172205 | 34440 | 0.30858 | 0.29732 |
| 174305 | 34860 | 0.33451 | 0.29864 |
| 176405 | 35280 | 0.30623 | 0.2941 |
| 178505 | 35700 | 0.31813 | 0.28961 |
| 180605 | 36120 | 0.30781 | 0.3002 |
| 182705 | 36540 | 0.30766 | 0.29858 |
| 184805 | 36960 | 0.30893 | 0.29634 |
| 186905 | 37380 | 0.30636 | 0.28871 |
| 189005 | 37800 | 0.30931 | 0.29848 |
| 191105 | 38220 | 0.30737 | 0.2426 |
| 193205 | 38640 | 0.31003 | 0.29288 |
| 195305 | 39060 | 0.30934 | 0.28781 |
| 197405 | 39480 | 0.30829 | 0.25532 |
| 199505 | 39900 | 0.30766 | 0.29851 |
| 201605 | 40320 | 0.28601 | 0.25275 |
| 203705 | 40740 | 0.29153 | 0.24324 |
| 205805 | 41160 | 0.29003 | 0.29851 |
| 207905 | 41580 | 0.28866 | 0.25503 |

</details>
