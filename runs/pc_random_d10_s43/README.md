# pc_random_d10_s43

State: **completed**. Record made 2026-11-22 09:02:38 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_random_d10_s43

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 10 |
| training seed | 43 |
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
| score at the first evaluation | 0.11251 (after 5 steps) |
| best score | 0.39191 (after 35705 steps) |
| mean of the last 10 evaluations | 0.31189 |
| lowest of the last 10 evaluations | 0.29431 |
| last evaluation | 0.30994 (after 207905 steps) |
| score from training start positions, last evaluation | 0.23215 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0006 / 1.4574e-05 |
| validation loss, first / lowest / last | 0.99168 / 0.024459 / 0.16203 |
| action error of the sampling diagnostic, last | 6.0325 |
| largest gradient norm | 5.3547 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | PC RTX 5070 Ti |
| host name | DESKTOP-OJLBDBK |
| GPU | NVIDIA GeForce RTX 5070 Ti, 16303 MiB, 610.88 |
| note | up to 3 runs shared the GPU; no MPS; paused while Valorant is open |
| torch / python | 2.7.1+cu128 / 3.9.25 |
| started | 2026-11-21 19:20:20 UTC |
| ended | 2026-11-22 08:25:42 UTC |
| wall-clock time (hours) | 13.09 |
| of which training steps | 9.1823 |
| of which rollouts | 2.486 |
| of which validation | 0.43325 |
| of which sampling diagnostic | 0.92543 |
| of which checkpoints | 0.041014 |
| in no phase (start-up, pauses, restarts) | 0.021558 |
| steps per second while training | 6.3528 |
| seconds per rollout | 89.497 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_random_d10_s43 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_random_d10_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.99838 1.0054 1.0039 0.9955 0.99987 0.98511 0.98133 0.9947 0.9685 0.97828 |

## Overrides on the command line

```
- training.seed=43
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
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
| 5 | 0 | 0.11251 | 0.15875 |
| 2105 | 420 | 0.23168 | 0.1767 |
| 4205 | 840 | 0.33083 | 0.22336 |
| 6305 | 1260 | 0.38645 | 0.24838 |
| 8405 | 1680 | 0.38578 | 0.24161 |
| 10505 | 2100 | 0.37291 | 0.24989 |
| 12605 | 2520 | 0.39129 | 0.26226 |
| 14705 | 2940 | 0.34282 | 0.37597 |
| 16805 | 3360 | 0.35236 | 0.34172 |
| 18905 | 3780 | 0.35546 | 0.29554 |
| 21005 | 4200 | 0.36033 | 0.35463 |
| 23105 | 4620 | 0.33108 | 0.2384 |
| 25205 | 5040 | 0.34898 | 0.25984 |
| 27305 | 5460 | 0.33324 | 0.24819 |
| 29405 | 5880 | 0.36052 | 0.26081 |
| 31505 | 6300 | 0.37204 | 0.24283 |
| 33605 | 6720 | 0.34315 | 0.25427 |
| 35705 | 7140 | 0.39191 | 0.25298 |
| 37805 | 7560 | 0.36746 | 0.25443 |
| 39905 | 7980 | 0.37431 | 0.24977 |
| 42005 | 8400 | 0.35084 | 0.25584 |
| 44105 | 8820 | 0.36943 | 0.38505 |
| 46205 | 9240 | 0.35875 | 0.25114 |
| 48305 | 9660 | 0.33449 | 0.25496 |
| 50405 | 10080 | 0.34136 | 0.24868 |
| 52505 | 10500 | 0.33619 | 0.25179 |
| 54605 | 10920 | 0.33276 | 0.24705 |
| 56705 | 11340 | 0.3497 | 0.25181 |
| 58805 | 11760 | 0.34394 | 0.24584 |
| 60905 | 12180 | 0.30797 | 0.25022 |
| 63005 | 12600 | 0.34052 | 0.25087 |
| 65105 | 13020 | 0.33057 | 0.24901 |
| 67205 | 13440 | 0.34896 | 0.25536 |
| 69305 | 13860 | 0.31051 | 0.38785 |
| 71405 | 14280 | 0.31033 | 0.24922 |
| 73505 | 14700 | 0.30909 | 0.25619 |
| 75605 | 15120 | 0.31639 | 0.38661 |
| 77705 | 15540 | 0.29579 | 0.24913 |
| 79805 | 15960 | 0.30441 | 0.25402 |
| 81905 | 16380 | 0.34483 | 0.29193 |
| 84005 | 16800 | 0.33342 | 0.24658 |
| 86105 | 17220 | 0.30259 | 0.38691 |
| 88205 | 17640 | 0.33403 | 0.25416 |
| 90305 | 18060 | 0.30366 | 0.38266 |
| 92405 | 18480 | 0.33179 | 0.37946 |
| 94505 | 18900 | 0.33048 | 0.25257 |
| 96605 | 19320 | 0.30459 | 0.25828 |
| 98705 | 19740 | 0.31705 | 0.24959 |
| 100805 | 20160 | 0.31076 | 0.24562 |
| 102905 | 20580 | 0.32763 | 0.25338 |
| 105005 | 21000 | 0.3407 | 0.25498 |
| 107105 | 21420 | 0.30858 | 0.37763 |
| 109205 | 21840 | 0.30717 | 0.31888 |
| 111305 | 22260 | 0.30753 | 0.38422 |
| 113405 | 22680 | 0.32751 | 0.38364 |
| 115505 | 23100 | 0.29306 | 0.25813 |
| 117605 | 23520 | 0.31374 | 0.25262 |
| 119705 | 23940 | 0.30867 | 0.37892 |
| 121805 | 24360 | 0.30839 | 0.38233 |
| 123905 | 24780 | 0.31288 | 0.24901 |
| 126005 | 25200 | 0.31718 | 0.24103 |
| 128105 | 25620 | 0.35085 | 0.22668 |
| 130205 | 26040 | 0.33285 | 0.38868 |
| 132305 | 26460 | 0.32885 | 0.25447 |
| 134405 | 26880 | 0.3135 | 0.35524 |
| 136505 | 27300 | 0.31522 | 0.25443 |
| 138605 | 27720 | 0.31 | 0.37205 |
| 140705 | 28140 | 0.33643 | 0.25447 |
| 142805 | 28560 | 0.31525 | 0.25427 |
| 144905 | 28980 | 0.3144 | 0.23031 |
| 147005 | 29400 | 0.33042 | 0.33857 |
| 149105 | 29820 | 0.32106 | 0.34497 |
| 151205 | 30240 | 0.29732 | 0.24372 |
| 153305 | 30660 | 0.33431 | 0.36682 |
| 155405 | 31080 | 0.35649 | 0.24839 |
| 157505 | 31500 | 0.31718 | 0.21652 |
| 159605 | 31920 | 0.34606 | 0.34839 |
| 161705 | 32340 | 0.32333 | 0.33683 |
| 163805 | 32760 | 0.32036 | 0.21091 |
| 165905 | 33180 | 0.34813 | 0.21167 |
| 168005 | 33600 | 0.33025 | 0.2116 |
| 170105 | 34020 | 0.32894 | 0.3246 |
| 172205 | 34440 | 0.32717 | 0.29978 |
| 174305 | 34860 | 0.33221 | 0.33682 |
| 176405 | 35280 | 0.3202 | 0.34043 |
| 178505 | 35700 | 0.33649 | 0.2058 |
| 180605 | 36120 | 0.33413 | 0.21033 |
| 182705 | 36540 | 0.32959 | 0.32934 |
| 184805 | 36960 | 0.33496 | 0.20501 |
| 186905 | 37380 | 0.33418 | 0.20743 |
| 189005 | 37800 | 0.33373 | 0.2084 |
| 191105 | 38220 | 0.31271 | 0.31609 |
| 193205 | 38640 | 0.31331 | 0.20997 |
| 195305 | 39060 | 0.33503 | 0.25863 |
| 197405 | 39480 | 0.32127 | 0.2526 |
| 199505 | 39900 | 0.2949 | 0.25701 |
| 201605 | 40320 | 0.30374 | 0.25795 |
| 203705 | 40740 | 0.29994 | 0.25595 |
| 205805 | 41160 | 0.29431 | 0.25183 |
| 207905 | 41580 | 0.30994 | 0.23215 |

</details>
