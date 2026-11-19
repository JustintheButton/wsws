# pc_sb101_written_s_d90_s43

State: **completed**. Record made 2026-11-19 20:10:23 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_s_d90_s43

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): built by code/pusht/stats_start.py from the training demonstrations' mean and covariance |
| training demonstrations | 90 |
| training seed | 43 |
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
| score at the first evaluation | 0.096019 (after 42 steps) |
| best score | 0.21122 (after 3402 steps) |
| mean of the last 10 evaluations | 0.17246 |
| lowest of the last 10 evaluations | 0.12678 |
| last evaluation | 0.15646 (after 4242 steps) |
| score from training start positions, last evaluation | 0.18941 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.08834 / 0.037096 |
| validation loss, first / lowest / last | 0.088656 / 0.03637 / 0.037324 |
| action error of the sampling diagnostic, last | 13082 |
| largest gradient norm | 1319.8 |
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
| started | 2026-11-19 18:47:09 UTC |
| ended | 2026-11-19 19:25:31 UTC |
| wall-clock time (hours) | 0.63938 |
| of which training steps | 0.13507 |
| of which rollouts | 0.45512 |
| of which validation | 0.036586 |
| of which sampling diagnostic | 0.012559 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.4781e-05 |
| steps per second while training | 8.7238 |
| seconds per rollout | 78.021 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_s_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.075703 0.079457 0.085362 0.085171 0.084644 0.092315 0.099292 0.10012 0.083532 0.091386 |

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
| 42 | 0 | 0.096019 | 0.1275 |
| 252 | 5 | 0.10444 | 0.10657 |
| 462 | 10 | 0.12525 | 0.19031 |
| 672 | 15 | 0.11361 | 0.14239 |
| 882 | 20 | 0.11476 | 0.14345 |
| 1092 | 25 | 0.1509 | 0.16468 |
| 1302 | 30 | 0.16189 | 0.22084 |
| 1512 | 35 | 0.16456 | 0.23722 |
| 1722 | 40 | 0.18218 | 0.16466 |
| 1932 | 45 | 0.18205 | 0.30639 |
| 2142 | 50 | 0.19204 | 0.26816 |
| 2352 | 55 | 0.17306 | 0.16182 |
| 2562 | 60 | 0.16694 | 0.22609 |
| 2772 | 65 | 0.1757 | 0.19545 |
| 2982 | 70 | 0.19512 | 0.24119 |
| 3192 | 75 | 0.13713 | 0.2479 |
| 3402 | 80 | 0.21122 | 0.14085 |
| 3612 | 85 | 0.12678 | 0.27979 |
| 3822 | 90 | 0.18325 | 0.15618 |
| 4032 | 95 | 0.19893 | 0.18066 |
| 4242 | 100 | 0.15646 | 0.18941 |

</details>
