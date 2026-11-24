# pc_w_written_fm_d10_s42

State: **completed**. Record made 2026-11-24 20:33:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_fm_d10_s42

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | fm_d10_s42.md |
| reply file sha256 | 2a55e5558d86e52161b02bc5cb6dc64ef35c6dd4f502f7155bd8fb37cab225ed |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1053 / 1053 / 1529471 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11791 (after 5 steps) |
| best score | 0.48051 (after 6305 steps) |
| mean of the last 10 evaluations | 0.34539 |
| lowest of the last 10 evaluations | 0.33819 |
| last evaluation | 0.33819 (after 207905 steps) |
| score from training start positions, last evaluation | 0.333 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.03875 / 8.6103e-06 |
| validation loss, first / lowest / last | 0.037856 / 0.021888 / 0.095017 |
| action error of the sampling diagnostic, last | 0.021445 |
| largest gradient norm | 9.1044 |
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
| ended | 2026-11-24 20:31:57 UTC |
| wall-clock time (hours) | 13.031 |
| of which training steps | 8.8746 |
| of which rollouts | 2.8133 |
| of which validation | 0.40831 |
| of which sampling diagnostic | 0.87531 |
| of which checkpoints | 0.038149 |
| in no phase (start-up, pauses, restarts) | 0.021639 |
| steps per second while training | 6.573 |
| seconds per rollout | 101.28 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d10_s42 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.036801 0.03375 0.040664 0.043724 0.038808 0.037568 0.041477 0.0401 0.034976 0.0373 |

## Overrides on the command line

```
- training.seed=42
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
- [fm_d10_s42.md](fm_d10_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.11791 | 0.15224 |
| 2105 | 420 | 0.39381 | 0.23575 |
| 4205 | 840 | 0.39566 | 0.35534 |
| 6305 | 1260 | 0.48051 | 0.25843 |
| 8405 | 1680 | 0.40251 | 0.30727 |
| 10505 | 2100 | 0.39262 | 0.25407 |
| 12605 | 2520 | 0.40617 | 0.35216 |
| 14705 | 2940 | 0.40259 | 0.24909 |
| 16805 | 3360 | 0.33552 | 0.28482 |
| 18905 | 3780 | 0.41765 | 0.31736 |
| 21005 | 4200 | 0.37411 | 0.40681 |
| 23105 | 4620 | 0.35006 | 0.31675 |
| 25205 | 5040 | 0.36112 | 0.33163 |
| 27305 | 5460 | 0.38302 | 0.31294 |
| 29405 | 5880 | 0.38228 | 0.38036 |
| 31505 | 6300 | 0.36959 | 0.35393 |
| 33605 | 6720 | 0.40093 | 0.39427 |
| 35705 | 7140 | 0.36834 | 0.3428 |
| 37805 | 7560 | 0.35634 | 0.34825 |
| 39905 | 7980 | 0.35875 | 0.38584 |
| 42005 | 8400 | 0.39159 | 0.34541 |
| 44105 | 8820 | 0.35838 | 0.34322 |
| 46205 | 9240 | 0.40166 | 0.33818 |
| 48305 | 9660 | 0.36091 | 0.34439 |
| 50405 | 10080 | 0.3655 | 0.3196 |
| 52505 | 10500 | 0.36627 | 0.33056 |
| 54605 | 10920 | 0.34013 | 0.35479 |
| 56705 | 11340 | 0.36117 | 0.31718 |
| 58805 | 11760 | 0.36252 | 0.346 |
| 60905 | 12180 | 0.37045 | 0.33666 |
| 63005 | 12600 | 0.371 | 0.35944 |
| 65105 | 13020 | 0.39847 | 0.33335 |
| 67205 | 13440 | 0.35996 | 0.33506 |
| 69305 | 13860 | 0.39286 | 0.34701 |
| 71405 | 14280 | 0.37091 | 0.34055 |
| 73505 | 14700 | 0.3677 | 0.3348 |
| 75605 | 15120 | 0.3499 | 0.34373 |
| 77705 | 15540 | 0.36803 | 0.3515 |
| 79805 | 15960 | 0.35171 | 0.34942 |
| 81905 | 16380 | 0.39199 | 0.34699 |
| 84005 | 16800 | 0.371 | 0.34099 |
| 86105 | 17220 | 0.37391 | 0.36187 |
| 88205 | 17640 | 0.38774 | 0.33878 |
| 90305 | 18060 | 0.37561 | 0.35037 |
| 92405 | 18480 | 0.36402 | 0.34027 |
| 94505 | 18900 | 0.34952 | 0.34358 |
| 96605 | 19320 | 0.34651 | 0.33705 |
| 98705 | 19740 | 0.37292 | 0.33448 |
| 100805 | 20160 | 0.39485 | 0.3341 |
| 102905 | 20580 | 0.37126 | 0.32818 |
| 105005 | 21000 | 0.3809 | 0.34366 |
| 107105 | 21420 | 0.37921 | 0.34219 |
| 109205 | 21840 | 0.34166 | 0.33514 |
| 111305 | 22260 | 0.36014 | 0.3426 |
| 113405 | 22680 | 0.32902 | 0.32001 |
| 115505 | 23100 | 0.34234 | 0.345 |
| 117605 | 23520 | 0.35566 | 0.33042 |
| 119705 | 23940 | 0.35622 | 0.32625 |
| 121805 | 24360 | 0.34949 | 0.32258 |
| 123905 | 24780 | 0.34959 | 0.32998 |
| 126005 | 25200 | 0.36662 | 0.32212 |
| 128105 | 25620 | 0.33912 | 0.32168 |
| 130205 | 26040 | 0.36047 | 0.32904 |
| 132305 | 26460 | 0.35495 | 0.32449 |
| 134405 | 26880 | 0.33549 | 0.32859 |
| 136505 | 27300 | 0.3404 | 0.33131 |
| 138605 | 27720 | 0.35096 | 0.32547 |
| 140705 | 28140 | 0.35306 | 0.33068 |
| 142805 | 28560 | 0.35682 | 0.32947 |
| 144905 | 28980 | 0.36372 | 0.33537 |
| 147005 | 29400 | 0.34025 | 0.33389 |
| 149105 | 29820 | 0.34155 | 0.33018 |
| 151205 | 30240 | 0.3397 | 0.33285 |
| 153305 | 30660 | 0.34474 | 0.33665 |
| 155405 | 31080 | 0.35709 | 0.33453 |
| 157505 | 31500 | 0.33722 | 0.33908 |
| 159605 | 31920 | 0.35595 | 0.33434 |
| 161705 | 32340 | 0.3344 | 0.33673 |
| 163805 | 32760 | 0.33853 | 0.33457 |
| 165905 | 33180 | 0.33369 | 0.33464 |
| 168005 | 33600 | 0.34279 | 0.33375 |
| 170105 | 34020 | 0.34865 | 0.33438 |
| 172205 | 34440 | 0.35059 | 0.33602 |
| 174305 | 34860 | 0.35378 | 0.33797 |
| 176405 | 35280 | 0.36257 | 0.33698 |
| 178505 | 35700 | 0.35245 | 0.33291 |
| 180605 | 36120 | 0.34987 | 0.33209 |
| 182705 | 36540 | 0.34082 | 0.33293 |
| 184805 | 36960 | 0.34527 | 0.3296 |
| 186905 | 37380 | 0.35501 | 0.32986 |
| 189005 | 37800 | 0.35594 | 0.32998 |
| 191105 | 38220 | 0.33951 | 0.33516 |
| 193205 | 38640 | 0.35806 | 0.33433 |
| 195305 | 39060 | 0.33916 | 0.33435 |
| 197405 | 39480 | 0.34842 | 0.33387 |
| 199505 | 39900 | 0.33839 | 0.33604 |
| 201605 | 40320 | 0.3401 | 0.33688 |
| 203705 | 40740 | 0.35459 | 0.33535 |
| 205805 | 41160 | 0.34154 | 0.33519 |
| 207905 | 41580 | 0.33819 | 0.333 |

</details>
