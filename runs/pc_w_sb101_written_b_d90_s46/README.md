# pc_w_sb101_written_b_d90_s46

State: **completed**. Record made 2026-11-19 14:59:41 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_b_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | b_d90_s46.md |
| reply file sha256 | edcf926c9cfcd0481b1566ab6ae83ec3b939a4bdce9786069a4595b0893622c3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1833 / 2145 / 4629358 |
| written on top of | random_init |
| largest written value | 30 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.17013 (after 42 steps) |
| best score | 0.93959 (after 4242 steps) |
| mean of the last 10 evaluations | 0.87316 |
| lowest of the last 10 evaluations | 0.81646 |
| last evaluation | 0.93959 (after 4242 steps) |
| score from training start positions, last evaluation | 0.95084 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.9 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.074554 / 0.0032429 |
| validation loss, first / lowest / last | 0.066185 / 0.0069405 / 0.0072996 |
| action error of the sampling diagnostic, last | 488.17 |
| largest gradient norm | 5.9657 |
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
| started | 2026-11-19 14:20:48 UTC |
| ended | 2026-11-19 14:58:56 UTC |
| wall-clock time (hours) | 0.6356 |
| of which training steps | 0.1297 |
| of which rollouts | 0.4565 |
| of which validation | 0.036329 |
| of which sampling diagnostic | 0.013027 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.6514e-05 |
| steps per second while training | 9.085 |
| seconds per rollout | 78.257 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_b_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.06511 0.080544 0.077665 0.065177 0.083282 0.08811 0.075199 0.069589 0.085553 0.081978 |

## Overrides on the command line

```
- training.seed=46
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
- [b_d90_s46.md](b_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.17013 | 0.25855 |
| 252 | 5 | 0.21713 | 0.44988 |
| 462 | 10 | 0.30408 | 0.39386 |
| 672 | 15 | 0.33673 | 0.45161 |
| 882 | 20 | 0.24463 | 0.23992 |
| 1092 | 25 | 0.32886 | 0.4737 |
| 1302 | 30 | 0.37108 | 0.35812 |
| 1512 | 35 | 0.5852 | 0.63437 |
| 1722 | 40 | 0.70619 | 0.69594 |
| 1932 | 45 | 0.75313 | 0.75279 |
| 2142 | 50 | 0.79995 | 0.76803 |
| 2352 | 55 | 0.83362 | 0.86503 |
| 2562 | 60 | 0.81646 | 0.9542 |
| 2772 | 65 | 0.83574 | 0.96186 |
| 2982 | 70 | 0.87127 | 0.92923 |
| 3192 | 75 | 0.90216 | 0.96152 |
| 3402 | 80 | 0.90798 | 0.99262 |
| 3612 | 85 | 0.87881 | 0.98375 |
| 3822 | 90 | 0.872 | 0.95188 |
| 4032 | 95 | 0.874 | 0.95234 |
| 4242 | 100 | 0.93959 | 0.95084 |

</details>
