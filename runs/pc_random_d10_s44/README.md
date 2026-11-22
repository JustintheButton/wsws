# pc_random_d10_s44

State: **completed**. Record made 2026-11-22 09:02:40 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_random_d10_s44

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
| score at the first evaluation | 0.12329 (after 5 steps) |
| best score | 0.43695 (after 16805 steps) |
| mean of the last 10 evaluations | 0.32147 |
| lowest of the last 10 evaluations | 0.28948 |
| last evaluation | 0.31707 (after 207905 steps) |
| score from training start positions, last evaluation | 0.2064 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0304 / 1.2449e-05 |
| validation loss, first / lowest / last | 1.02 / 0.024713 / 0.15184 |
| action error of the sampling diagnostic, last | 1.0494 |
| largest gradient norm | 4.0682 |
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
| started | 2026-11-21 19:20:49 UTC |
| ended | 2026-11-22 08:25:39 UTC |
| wall-clock time (hours) | 13.081 |
| of which training steps | 9.1257 |
| of which rollouts | 2.5802 |
| of which validation | 0.41725 |
| of which sampling diagnostic | 0.89731 |
| of which checkpoints | 0.03846 |
| in no phase (start-up, pauses, restarts) | 0.021826 |
| steps per second while training | 6.3922 |
| seconds per rollout | 92.886 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_random_d10_s44 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_random_d10_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| 5 | 0 | 0.12329 | 0.17691 |
| 2105 | 420 | 0.16627 | 0.1721 |
| 4205 | 840 | 0.32966 | 0.24826 |
| 6305 | 1260 | 0.33466 | 0.24904 |
| 8405 | 1680 | 0.3379 | 0.22928 |
| 10505 | 2100 | 0.37882 | 0.23913 |
| 12605 | 2520 | 0.39575 | 0.25028 |
| 14705 | 2940 | 0.36904 | 0.25343 |
| 16805 | 3360 | 0.43695 | 0.22942 |
| 18905 | 3780 | 0.34331 | 0.25074 |
| 21005 | 4200 | 0.38057 | 0.25342 |
| 23105 | 4620 | 0.38084 | 0.25639 |
| 25205 | 5040 | 0.37764 | 0.25582 |
| 27305 | 5460 | 0.38688 | 0.23823 |
| 29405 | 5880 | 0.36175 | 0.24722 |
| 31505 | 6300 | 0.42197 | 0.24366 |
| 33605 | 6720 | 0.40163 | 0.34675 |
| 35705 | 7140 | 0.35316 | 0.24813 |
| 37805 | 7560 | 0.40036 | 0.34512 |
| 39905 | 7980 | 0.38924 | 0.23748 |
| 42005 | 8400 | 0.37818 | 0.24183 |
| 44105 | 8820 | 0.36218 | 0.23424 |
| 46205 | 9240 | 0.34391 | 0.24209 |
| 48305 | 9660 | 0.37963 | 0.23712 |
| 50405 | 10080 | 0.39475 | 0.23703 |
| 52505 | 10500 | 0.37665 | 0.26935 |
| 54605 | 10920 | 0.37549 | 0.23985 |
| 56705 | 11340 | 0.34697 | 0.23417 |
| 58805 | 11760 | 0.3849 | 0.24594 |
| 60905 | 12180 | 0.37789 | 0.23429 |
| 63005 | 12600 | 0.34525 | 0.23695 |
| 65105 | 13020 | 0.36108 | 0.24864 |
| 67205 | 13440 | 0.35134 | 0.23817 |
| 69305 | 13860 | 0.35692 | 0.24838 |
| 71405 | 14280 | 0.3136 | 0.22504 |
| 73505 | 14700 | 0.39025 | 0.20141 |
| 75605 | 15120 | 0.3641 | 0.2412 |
| 77705 | 15540 | 0.35739 | 0.2345 |
| 79805 | 15960 | 0.35718 | 0.24966 |
| 81905 | 16380 | 0.34794 | 0.21832 |
| 84005 | 16800 | 0.34275 | 0.23649 |
| 86105 | 17220 | 0.34803 | 0.2308 |
| 88205 | 17640 | 0.32992 | 0.20714 |
| 90305 | 18060 | 0.33152 | 0.20485 |
| 92405 | 18480 | 0.33197 | 0.19539 |
| 94505 | 18900 | 0.36493 | 0.20116 |
| 96605 | 19320 | 0.31926 | 0.20659 |
| 98705 | 19740 | 0.33811 | 0.22637 |
| 100805 | 20160 | 0.32965 | 0.19882 |
| 102905 | 20580 | 0.33565 | 0.22286 |
| 105005 | 21000 | 0.32002 | 0.19143 |
| 107105 | 21420 | 0.32599 | 0.23764 |
| 109205 | 21840 | 0.34108 | 0.23801 |
| 111305 | 22260 | 0.33798 | 0.20131 |
| 113405 | 22680 | 0.32663 | 0.23075 |
| 115505 | 23100 | 0.34202 | 0.24607 |
| 117605 | 23520 | 0.33821 | 0.23379 |
| 119705 | 23940 | 0.3524 | 0.24235 |
| 121805 | 24360 | 0.33519 | 0.23183 |
| 123905 | 24780 | 0.35659 | 0.22345 |
| 126005 | 25200 | 0.31029 | 0.24439 |
| 128105 | 25620 | 0.3308 | 0.23647 |
| 130205 | 26040 | 0.32394 | 0.2121 |
| 132305 | 26460 | 0.32411 | 0.23621 |
| 134405 | 26880 | 0.33777 | 0.23059 |
| 136505 | 27300 | 0.32639 | 0.22652 |
| 138605 | 27720 | 0.31214 | 0.24374 |
| 140705 | 28140 | 0.32585 | 0.2427 |
| 142805 | 28560 | 0.32458 | 0.24328 |
| 144905 | 28980 | 0.32749 | 0.24321 |
| 147005 | 29400 | 0.32448 | 0.24247 |
| 149105 | 29820 | 0.3542 | 0.23674 |
| 151205 | 30240 | 0.3168 | 0.22672 |
| 153305 | 30660 | 0.31964 | 0.22716 |
| 155405 | 31080 | 0.31445 | 0.24938 |
| 157505 | 31500 | 0.30922 | 0.22731 |
| 159605 | 31920 | 0.31712 | 0.2193 |
| 161705 | 32340 | 0.30946 | 0.23752 |
| 163805 | 32760 | 0.30717 | 0.22037 |
| 165905 | 33180 | 0.31085 | 0.24325 |
| 168005 | 33600 | 0.30812 | 0.23293 |
| 170105 | 34020 | 0.34419 | 0.24397 |
| 172205 | 34440 | 0.31873 | 0.19353 |
| 174305 | 34860 | 0.3159 | 0.193 |
| 176405 | 35280 | 0.31675 | 0.19488 |
| 178505 | 35700 | 0.32047 | 0.19396 |
| 180605 | 36120 | 0.33144 | 0.19198 |
| 182705 | 36540 | 0.32148 | 0.19401 |
| 184805 | 36960 | 0.33038 | 0.19424 |
| 186905 | 37380 | 0.30661 | 0.18904 |
| 189005 | 37800 | 0.32663 | 0.19118 |
| 191105 | 38220 | 0.32146 | 0.1914 |
| 193205 | 38640 | 0.31449 | 0.18958 |
| 195305 | 39060 | 0.32782 | 0.19025 |
| 197405 | 39480 | 0.32969 | 0.18785 |
| 199505 | 39900 | 0.33044 | 0.20271 |
| 201605 | 40320 | 0.32884 | 0.18847 |
| 203705 | 40740 | 0.28948 | 0.19073 |
| 205805 | 41160 | 0.32877 | 0.18862 |
| 207905 | 41580 | 0.31707 | 0.2064 |

</details>
