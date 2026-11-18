# pc_w_sb101_written_d_d90_s43

State: **completed**. Record made 2026-11-18 22:27:45 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_d_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | d_d90_s43.md |
| reply file sha256 | a065f56b7d912b70d4e6a9d7572ca181b9efeab319dd10624d7560c672de3e91 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 381 / 469 / 319752 |
| written on top of | random_init |
| largest written value | 2.205 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.19602 (after 42 steps) |
| best score | 0.85396 (after 3822 steps) |
| mean of the last 10 evaluations | 0.73889 |
| lowest of the last 10 evaluations | 0.50266 |
| last evaluation | 0.8446 (after 4242 steps) |
| score from training start positions, last evaluation | 0.82013 |
| first reached 0.5 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.8 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.2235 / 0.0056291 |
| validation loss, first / lowest / last | 0.21962 / 0.007931 / 0.0083549 |
| action error of the sampling diagnostic, last | 1441.2 |
| largest gradient norm | 6.1246 |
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
| started | 2026-11-18 21:16:12 UTC |
| ended | 2026-11-18 22:20:11 UTC |
| wall-clock time (hours) | 1.0665 |
| of which training steps | 0.18365 |
| of which rollouts | 0.81296 |
| of which validation | 0.051184 |
| of which sampling diagnostic | 0.018684 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.8148e-05 |
| steps per second while training | 6.4163 |
| seconds per rollout | 139.36 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_d_d90_s43 |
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
| first 10 training losses | 0.22193 0.22347 0.22592 0.22167 0.22553 0.22823 0.22416 0.22781 0.22241 0.22715 |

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
- [d_d90_s43.md](d_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.19602 | 0.16678 |
| 252 | 5 | 0.12189 | 0.28914 |
| 462 | 10 | 0.19495 | 0.29915 |
| 672 | 15 | 0.27269 | 0.32768 |
| 882 | 20 | 0.32165 | 0.32827 |
| 1092 | 25 | 0.28731 | 0.39145 |
| 1302 | 30 | 0.2492 | 0.30223 |
| 1512 | 35 | 0.288 | 0.35119 |
| 1722 | 40 | 0.32481 | 0.25402 |
| 1932 | 45 | 0.32172 | 0.25823 |
| 2142 | 50 | 0.34558 | 0.39643 |
| 2352 | 55 | 0.56251 | 0.45405 |
| 2562 | 60 | 0.50266 | 0.81125 |
| 2772 | 65 | 0.6572 | 0.62595 |
| 2982 | 70 | 0.70481 | 0.74329 |
| 3192 | 75 | 0.8038 | 0.86262 |
| 3402 | 80 | 0.80386 | 0.79222 |
| 3612 | 85 | 0.82459 | 0.70398 |
| 3822 | 90 | 0.85396 | 0.84393 |
| 4032 | 95 | 0.8309 | 0.71063 |
| 4242 | 100 | 0.8446 | 0.82013 |

</details>
