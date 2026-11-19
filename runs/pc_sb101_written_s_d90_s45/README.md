# pc_sb101_written_s_d90_s45

State: **completed**. Record made 2026-11-19 20:10:23 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_s_d90_s45

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): built by code/pusht/stats_start.py from the training demonstrations' mean and covariance |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | s_stats_d90.md |
| reply file sha256 | 1994fa9973be06768bef490c1d2e65c91c7f0a8a1a8f7e5bff1e6810041a7ce8 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 765 / 2484 / 2779 |
| written on top of | zero |
| largest written value | 2e+05 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.090146 (after 42 steps) |
| best score | 0.23677 (after 4032 steps) |
| mean of the last 10 evaluations | 0.17234 |
| lowest of the last 10 evaluations | 0.14975 |
| last evaluation | 0.15364 (after 4242 steps) |
| score from training start positions, last evaluation | 0.22375 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.088818 / 0.036469 |
| validation loss, first / lowest / last | 0.089591 / 0.036122 / 0.037639 |
| action error of the sampling diagnostic, last | 12889 |
| largest gradient norm | 1377.6 |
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
| started | 2026-11-19 19:25:42 UTC |
| ended | 2026-11-19 20:03:47 UTC |
| wall-clock time (hours) | 0.63467 |
| of which training steps | 0.12446 |
| of which rollouts | 0.46177 |
| of which validation | 0.034957 |
| of which sampling diagnostic | 0.01344 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.6148e-05 |
| steps per second while training | 9.4674 |
| seconds per rollout | 79.16 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_s_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 101 |
| batch size | 256 |
| evaluation every (epochs) | 5 |
| checkpoint every (epochs) | 50 |
| keep the last checkpoint | no |
| validation every (epochs) | 1 |
| sampling diagnostic every (epochs) | 5 |
| learning rate | 0.0001 |
| weight decay | 1e-06 |
| betas | 0.95 / 0.999 |
| lr schedule | cosine |
| lr warmup steps | 424 |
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
| validation every | 42 steps (1 epochs of 42 steps) |
| validation passes (spacings that differ) | 101 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 423 |
| learning rate at the last step | 0 |
| log rows (one per step) | 4242 |
| first 10 training losses | 0.093835 0.090166 0.088308 0.090253 0.093639 0.096185 0.086141 0.085701 0.098486 0.087413 |

## Overrides on the command line

```
- training.seed=45
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- training.num_epochs=101
- training.rollout_every=5
- training.lr_warmup_steps=424
- checkpoint.save_last_ckpt=False
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [s_stats_d90.md](s_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.090146 | 0.12838 |
| 252 | 5 | 0.09786 | 0.23287 |
| 462 | 10 | 0.08478 | 0.12165 |
| 672 | 15 | 0.11354 | 0.24362 |
| 882 | 20 | 0.16258 | 0.073163 |
| 1092 | 25 | 0.1482 | 0.19343 |
| 1302 | 30 | 0.14364 | 0.10163 |
| 1512 | 35 | 0.16247 | 0.28919 |
| 1722 | 40 | 0.15409 | 0.16224 |
| 1932 | 45 | 0.15707 | 0.19136 |
| 2142 | 50 | 0.17133 | 0.16471 |
| 2352 | 55 | 0.15226 | 0.20291 |
| 2562 | 60 | 0.18108 | 0.23501 |
| 2772 | 65 | 0.14975 | 0.080611 |
| 2982 | 70 | 0.15675 | 0.15053 |
| 3192 | 75 | 0.15884 | 0.14901 |
| 3402 | 80 | 0.15472 | 0.29032 |
| 3612 | 85 | 0.1917 | 0.19208 |
| 3822 | 90 | 0.18791 | 0.21202 |
| 4032 | 95 | 0.23677 | 0.1601 |
| 4242 | 100 | 0.15364 | 0.22375 |

</details>
