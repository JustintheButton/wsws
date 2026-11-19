# pc_sb101_written_s_d90_s42

State: **completed**. Record made 2026-11-19 20:10:23 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_s_d90_s42

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): built by code/pusht/stats_start.py from the training demonstrations' mean and covariance |
| training demonstrations | 90 |
| training seed | 42 |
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
| score at the first evaluation | 0.11331 (after 42 steps) |
| best score | 0.19965 (after 3612 steps) |
| mean of the last 10 evaluations | 0.1769 |
| lowest of the last 10 evaluations | 0.16037 |
| last evaluation | 0.19035 (after 4242 steps) |
| score from training start positions, last evaluation | 0.16052 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.089379 / 0.037445 |
| validation loss, first / lowest / last | 0.091116 / 0.03601 / 0.0369 |
| action error of the sampling diagnostic, last | 11134 |
| largest gradient norm | 1705 |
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
| started | 2026-11-19 18:40:38 UTC |
| ended | 2026-11-19 19:19:16 UTC |
| wall-clock time (hours) | 0.64387 |
| of which training steps | 0.11621 |
| of which rollouts | 0.48353 |
| of which validation | 0.032119 |
| of which sampling diagnostic | 0.011966 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.5777e-05 |
| steps per second while training | 10.139 |
| seconds per rollout | 82.891 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_s_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.086686 0.085026 0.095723 0.09158 0.090393 0.075197 0.089184 0.095588 0.098765 0.084649 |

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
| 42 | 0 | 0.11331 | 0.11792 |
| 252 | 5 | 0.1211 | 0.14143 |
| 462 | 10 | 0.098042 | 0.11173 |
| 672 | 15 | 0.13445 | 0.076213 |
| 882 | 20 | 0.12957 | 0.084816 |
| 1092 | 25 | 0.1663 | 0.18725 |
| 1302 | 30 | 0.15747 | 0.18262 |
| 1512 | 35 | 0.13671 | 0.19676 |
| 1722 | 40 | 0.17976 | 0.15472 |
| 1932 | 45 | 0.16967 | 0.093028 |
| 2142 | 50 | 0.15308 | 0.1707 |
| 2352 | 55 | 0.17391 | 0.24326 |
| 2562 | 60 | 0.16261 | 0.22357 |
| 2772 | 65 | 0.1934 | 0.13837 |
| 2982 | 70 | 0.16733 | 0.2547 |
| 3192 | 75 | 0.17577 | 0.22499 |
| 3402 | 80 | 0.16727 | 0.17174 |
| 3612 | 85 | 0.19965 | 0.25441 |
| 3822 | 90 | 0.17838 | 0.12565 |
| 4032 | 95 | 0.16037 | 0.1601 |
| 4242 | 100 | 0.19035 | 0.16052 |

</details>
