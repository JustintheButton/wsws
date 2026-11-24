# pc_w_written_fm_d10_s43

State: **completed**. Record made 2026-11-24 20:33:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_fm_d10_s43

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | fm_d10_s43.md |
| reply file sha256 | 2a537774b77328891f8e9e1c91dc04bc0b82e744a103aa30e29ab6401b3b406d |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1473 / 1611 / 81251316 |
| written on top of | random_init |
| largest written value | 6.5971e+13 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.25938 (after 5 steps) |
| best score | 0.60987 (after 44105 steps) |
| mean of the last 10 evaluations | 0.42266 |
| lowest of the last 10 evaluations | 0.39555 |
| last evaluation | 0.42317 (after 207905 steps) |
| score from training start positions, last evaluation | 0.25799 |
| first reached 0.5 | 6305 steps (= epoch 150.12 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.083027 / 8.8475e-05 |
| validation loss, first / lowest / last | 0.10229 / 0.040546 / 0.19151 |
| action error of the sampling diagnostic, last | 105.35 |
| largest gradient norm | 42.79 |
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
| started | 2026-11-24 07:30:04 UTC |
| ended | 2026-11-24 20:31:59 UTC |
| wall-clock time (hours) | 13.032 |
| of which training steps | 8.8634 |
| of which rollouts | 2.8074 |
| of which validation | 0.41406 |
| of which sampling diagnostic | 0.88585 |
| of which checkpoints | 0.039629 |
| in no phase (start-up, pauses, restarts) | 0.021412 |
| steps per second while training | 6.5814 |
| seconds per rollout | 101.07 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d10_s43 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d10_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.078909 0.08175 0.08662 0.085525 0.082329 0.094414 0.080635 0.12366 0.12163 0.10526 |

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
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [fm_d10_s43.md](fm_d10_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.25938 | 0.23285 |
| 2105 | 420 | 0.32604 | 0.25638 |
| 4205 | 840 | 0.43013 | 0.29878 |
| 6305 | 1260 | 0.51452 | 0.25192 |
| 8405 | 1680 | 0.51072 | 0.27591 |
| 10505 | 2100 | 0.5742 | 0.39213 |
| 12605 | 2520 | 0.59719 | 0.3522 |
| 14705 | 2940 | 0.57599 | 0.41146 |
| 16805 | 3360 | 0.58177 | 0.49531 |
| 18905 | 3780 | 0.53105 | 0.41371 |
| 21005 | 4200 | 0.56223 | 0.41446 |
| 23105 | 4620 | 0.51863 | 0.39789 |
| 25205 | 5040 | 0.5074 | 0.41608 |
| 27305 | 5460 | 0.55003 | 0.31215 |
| 29405 | 5880 | 0.53355 | 0.3913 |
| 31505 | 6300 | 0.58245 | 0.39672 |
| 33605 | 6720 | 0.53296 | 0.30518 |
| 35705 | 7140 | 0.5388 | 0.41202 |
| 37805 | 7560 | 0.50676 | 0.49491 |
| 39905 | 7980 | 0.51595 | 0.33255 |
| 42005 | 8400 | 0.50242 | 0.46761 |
| 44105 | 8820 | 0.60987 | 0.47084 |
| 46205 | 9240 | 0.55081 | 0.3758 |
| 48305 | 9660 | 0.5428 | 0.45688 |
| 50405 | 10080 | 0.56706 | 0.38349 |
| 52505 | 10500 | 0.54719 | 0.39943 |
| 54605 | 10920 | 0.52213 | 0.35741 |
| 56705 | 11340 | 0.55423 | 0.46396 |
| 58805 | 11760 | 0.52128 | 0.42991 |
| 60905 | 12180 | 0.50901 | 0.43374 |
| 63005 | 12600 | 0.53153 | 0.44421 |
| 65105 | 13020 | 0.52283 | 0.46492 |
| 67205 | 13440 | 0.53823 | 0.43336 |
| 69305 | 13860 | 0.54001 | 0.44189 |
| 71405 | 14280 | 0.51684 | 0.42014 |
| 73505 | 14700 | 0.51921 | 0.40582 |
| 75605 | 15120 | 0.51133 | 0.42814 |
| 77705 | 15540 | 0.52295 | 0.47027 |
| 79805 | 15960 | 0.49202 | 0.41139 |
| 81905 | 16380 | 0.49345 | 0.42772 |
| 84005 | 16800 | 0.47648 | 0.42277 |
| 86105 | 17220 | 0.50816 | 0.44319 |
| 88205 | 17640 | 0.4925 | 0.36937 |
| 90305 | 18060 | 0.51068 | 0.45084 |
| 92405 | 18480 | 0.52258 | 0.36725 |
| 94505 | 18900 | 0.49739 | 0.32301 |
| 96605 | 19320 | 0.54469 | 0.42874 |
| 98705 | 19740 | 0.50018 | 0.39621 |
| 100805 | 20160 | 0.49028 | 0.43628 |
| 102905 | 20580 | 0.51379 | 0.42048 |
| 105005 | 21000 | 0.4837 | 0.3422 |
| 107105 | 21420 | 0.4879 | 0.42582 |
| 109205 | 21840 | 0.51339 | 0.3128 |
| 111305 | 22260 | 0.47108 | 0.41119 |
| 113405 | 22680 | 0.509 | 0.32998 |
| 115505 | 23100 | 0.44512 | 0.30688 |
| 117605 | 23520 | 0.47572 | 0.23359 |
| 119705 | 23940 | 0.48587 | 0.30619 |
| 121805 | 24360 | 0.46988 | 0.41848 |
| 123905 | 24780 | 0.47903 | 0.30542 |
| 126005 | 25200 | 0.50067 | 0.39064 |
| 128105 | 25620 | 0.45529 | 0.29057 |
| 130205 | 26040 | 0.46774 | 0.38774 |
| 132305 | 26460 | 0.43917 | 0.38996 |
| 134405 | 26880 | 0.45454 | 0.30386 |
| 136505 | 27300 | 0.4515 | 0.3021 |
| 138605 | 27720 | 0.43576 | 0.30371 |
| 140705 | 28140 | 0.46645 | 0.29058 |
| 142805 | 28560 | 0.45042 | 0.28511 |
| 144905 | 28980 | 0.43899 | 0.3002 |
| 147005 | 29400 | 0.43008 | 0.27906 |
| 149105 | 29820 | 0.43247 | 0.28538 |
| 151205 | 30240 | 0.44258 | 0.2894 |
| 153305 | 30660 | 0.44138 | 0.27991 |
| 155405 | 31080 | 0.45481 | 0.28189 |
| 157505 | 31500 | 0.44125 | 0.34502 |
| 159605 | 31920 | 0.44186 | 0.31267 |
| 161705 | 32340 | 0.47046 | 0.33745 |
| 163805 | 32760 | 0.44476 | 0.26385 |
| 165905 | 33180 | 0.44001 | 0.3403 |
| 168005 | 33600 | 0.46038 | 0.33859 |
| 170105 | 34020 | 0.43962 | 0.34183 |
| 172205 | 34440 | 0.4409 | 0.29297 |
| 174305 | 34860 | 0.44523 | 0.33342 |
| 176405 | 35280 | 0.44049 | 0.33217 |
| 178505 | 35700 | 0.45458 | 0.26608 |
| 180605 | 36120 | 0.42035 | 0.26653 |
| 182705 | 36540 | 0.41448 | 0.32184 |
| 184805 | 36960 | 0.44354 | 0.25581 |
| 186905 | 37380 | 0.42861 | 0.31312 |
| 189005 | 37800 | 0.43299 | 0.26379 |
| 191105 | 38220 | 0.43177 | 0.31326 |
| 193205 | 38640 | 0.44396 | 0.24718 |
| 195305 | 39060 | 0.43083 | 0.17666 |
| 197405 | 39480 | 0.41179 | 0.31951 |
| 199505 | 39900 | 0.42251 | 0.18572 |
| 201605 | 40320 | 0.41701 | 0.25726 |
| 203705 | 40740 | 0.39555 | 0.31083 |
| 205805 | 41160 | 0.41704 | 0.25488 |
| 207905 | 41580 | 0.42317 | 0.25799 |

</details>
