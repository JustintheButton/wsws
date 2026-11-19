# a40_random_d10_s44

State: **completed**. Record made 2026-11-19 09:08:44 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d10_s44

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 10 |
| training seed | 44 |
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
| score at the first evaluation | 0.12328 (after 5 steps) |
| best score | 0.44224 (after 46205 steps) |
| mean of the last 10 evaluations | 0.32803 |
| lowest of the last 10 evaluations | 0.315 |
| last evaluation | 0.33178 (after 207905 steps) |
| score from training start positions, last evaluation | 0.21078 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0304 / 1.3149e-05 |
| validation loss, first / lowest / last | 1.02 / 0.025005 / 0.15107 |
| action error of the sampling diagnostic, last | 0.74653 |
| largest gradient norm | 4.1585 |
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
| started | 2026-11-17 12:38:09 UTC |
| ended | 2026-11-19 04:17:02 UTC |
| wall-clock time (hours) | 39.648 |
| of which training steps | 25.508 |
| of which rollouts | 9.7417 |
| of which validation | 1.339 |
| of which sampling diagnostic | 2.8397 |
| of which checkpoints | 0.14401 |
| in no phase (start-up, pauses, restarts) | 0.07593 |
| steps per second while training | 2.2869 |
| seconds per rollout | 350.7 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d10_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d10_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 1.0236 1.0317 1.0319 1.0348 1.0298 1.0266 1.0036 1.002 1.0029 1.0077 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.12328 | 0.17695 |
| 2105 | 420 | 0.1686 | 0.19218 |
| 4205 | 840 | 0.29823 | 0.38586 |
| 6305 | 1260 | 0.34736 | 0.34383 |
| 8405 | 1680 | 0.33433 | 0.32943 |
| 10505 | 2100 | 0.36641 | 0.25211 |
| 12605 | 2520 | 0.36474 | 0.32351 |
| 14705 | 2940 | 0.3489 | 0.25885 |
| 16805 | 3360 | 0.38156 | 0.38317 |
| 18905 | 3780 | 0.3714 | 0.25254 |
| 21005 | 4200 | 0.3939 | 0.2504 |
| 23105 | 4620 | 0.35312 | 0.25337 |
| 25205 | 5040 | 0.36234 | 0.25052 |
| 27305 | 5460 | 0.42047 | 0.24978 |
| 29405 | 5880 | 0.37344 | 0.25558 |
| 31505 | 6300 | 0.38176 | 0.24695 |
| 33605 | 6720 | 0.35371 | 0.25193 |
| 35705 | 7140 | 0.38406 | 0.24776 |
| 37805 | 7560 | 0.38897 | 0.25271 |
| 39905 | 7980 | 0.38753 | 0.24932 |
| 42005 | 8400 | 0.40804 | 0.25776 |
| 44105 | 8820 | 0.3729 | 0.25182 |
| 46205 | 9240 | 0.44224 | 0.24783 |
| 48305 | 9660 | 0.40833 | 0.25267 |
| 50405 | 10080 | 0.39026 | 0.25123 |
| 52505 | 10500 | 0.38837 | 0.25065 |
| 54605 | 10920 | 0.37627 | 0.24544 |
| 56705 | 11340 | 0.40699 | 0.25584 |
| 58805 | 11760 | 0.39831 | 0.25321 |
| 60905 | 12180 | 0.36419 | 0.25212 |
| 63005 | 12600 | 0.40383 | 0.26127 |
| 65105 | 13020 | 0.33827 | 0.25896 |
| 67205 | 13440 | 0.37562 | 0.25039 |
| 69305 | 13860 | 0.3449 | 0.25049 |
| 71405 | 14280 | 0.35341 | 0.25137 |
| 73505 | 14700 | 0.33613 | 0.25238 |
| 75605 | 15120 | 0.37874 | 0.24945 |
| 77705 | 15540 | 0.32659 | 0.24983 |
| 79805 | 15960 | 0.36614 | 0.25079 |
| 81905 | 16380 | 0.35929 | 0.26084 |
| 84005 | 16800 | 0.34228 | 0.25576 |
| 86105 | 17220 | 0.34142 | 0.24459 |
| 88205 | 17640 | 0.34412 | 0.26016 |
| 90305 | 18060 | 0.32079 | 0.24876 |
| 92405 | 18480 | 0.3259 | 0.2532 |
| 94505 | 18900 | 0.35791 | 0.24981 |
| 96605 | 19320 | 0.34698 | 0.25183 |
| 98705 | 19740 | 0.32028 | 0.25356 |
| 100805 | 20160 | 0.32892 | 0.25787 |
| 102905 | 20580 | 0.30146 | 0.24931 |
| 105005 | 21000 | 0.33048 | 0.25561 |
| 107105 | 21420 | 0.32526 | 0.25224 |
| 109205 | 21840 | 0.33783 | 0.25251 |
| 111305 | 22260 | 0.32062 | 0.25561 |
| 113405 | 22680 | 0.31219 | 0.25265 |
| 115505 | 23100 | 0.31798 | 0.24678 |
| 117605 | 23520 | 0.32489 | 0.24969 |
| 119705 | 23940 | 0.31128 | 0.24754 |
| 121805 | 24360 | 0.31821 | 0.24737 |
| 123905 | 24780 | 0.30914 | 0.24597 |
| 126005 | 25200 | 0.32538 | 0.25214 |
| 128105 | 25620 | 0.30009 | 0.24905 |
| 130205 | 26040 | 0.33521 | 0.25032 |
| 132305 | 26460 | 0.32513 | 0.24991 |
| 134405 | 26880 | 0.31186 | 0.25207 |
| 136505 | 27300 | 0.33488 | 0.25674 |
| 138605 | 27720 | 0.33094 | 0.24869 |
| 140705 | 28140 | 0.31217 | 0.25238 |
| 142805 | 28560 | 0.30542 | 0.25141 |
| 144905 | 28980 | 0.30512 | 0.25028 |
| 147005 | 29400 | 0.31496 | 0.25252 |
| 149105 | 29820 | 0.30406 | 0.25294 |
| 151205 | 30240 | 0.32476 | 0.25353 |
| 153305 | 30660 | 0.30367 | 0.24843 |
| 155405 | 31080 | 0.30295 | 0.24951 |
| 157505 | 31500 | 0.30999 | 0.25059 |
| 159605 | 31920 | 0.31043 | 0.25263 |
| 161705 | 32340 | 0.30453 | 0.25317 |
| 163805 | 32760 | 0.31093 | 0.24846 |
| 165905 | 33180 | 0.31585 | 0.2513 |
| 168005 | 33600 | 0.30702 | 0.25503 |
| 170105 | 34020 | 0.32717 | 0.25244 |
| 172205 | 34440 | 0.31536 | 0.24991 |
| 174305 | 34860 | 0.32226 | 0.25314 |
| 176405 | 35280 | 0.33552 | 0.25357 |
| 178505 | 35700 | 0.34001 | 0.25182 |
| 180605 | 36120 | 0.31665 | 0.21425 |
| 182705 | 36540 | 0.32829 | 0.24683 |
| 184805 | 36960 | 0.33878 | 0.21466 |
| 186905 | 37380 | 0.33321 | 0.2367 |
| 189005 | 37800 | 0.32133 | 0.20812 |
| 191105 | 38220 | 0.33891 | 0.21011 |
| 193205 | 38640 | 0.32401 | 0.20876 |
| 195305 | 39060 | 0.32454 | 0.20449 |
| 197405 | 39480 | 0.315 | 0.20557 |
| 199505 | 39900 | 0.33129 | 0.20612 |
| 201605 | 40320 | 0.32985 | 0.20656 |
| 203705 | 40740 | 0.33564 | 0.20897 |
| 205805 | 41160 | 0.32799 | 0.20707 |
| 207905 | 41580 | 0.33178 | 0.21078 |

</details>
