# pc_sb201_written_s_d90_s43

State: **completed**. Record made 2026-11-19 22:10:41 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_s_d90_s43

## What was run

|  |  |
|---|---|
| condition | statistics start on zeros (baseline, no language model): built by code/pusht/stats_start.py from the training demonstrations' mean and covariance, every other weight 0 |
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
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.096208 (after 42 steps) |
| best score | 0.21823 (after 3402 steps) |
| mean of the last 10 evaluations | 0.20025 |
| lowest of the last 10 evaluations | 0.17385 |
| last evaluation | 0.21239 (after 8442 steps) |
| score from training start positions, last evaluation | 0.27954 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.088304 / 0.029064 |
| validation loss, first / lowest / last | 0.088848 / 0.028824 / 0.029579 |
| action error of the sampling diagnostic, last | 11272 |
| largest gradient norm | 1688.2 |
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
| started | 2026-11-19 20:04:15 UTC |
| ended | 2026-11-19 21:19:23 UTC |
| wall-clock time (hours) | 1.2523 |
| of which training steps | 0.24032 |
| of which rollouts | 0.92357 |
| of which validation | 0.065091 |
| of which sampling diagnostic | 0.02323 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.314e-05 |
| steps per second while training | 9.7577 |
| seconds per rollout | 81.094 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_s_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 201 |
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
| validation every | 42 steps (1 epochs of 42 steps) |
| validation passes (spacings that differ) | 201 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 8442 |
| first 10 training losses | 0.075703 0.079457 0.08536 0.085165 0.084632 0.092313 0.099281 0.1001 0.083512 0.091392 |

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
- training.num_epochs=201
- training.rollout_every=5
- training.lr_warmup_steps=500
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
| 42 | 0 | 0.096208 | 0.12915 |
| 252 | 5 | 0.1041 | 0.10735 |
| 462 | 10 | 0.11275 | 0.18338 |
| 672 | 15 | 0.11283 | 0.14019 |
| 882 | 20 | 0.10874 | 0.14189 |
| 1092 | 25 | 0.16648 | 0.15923 |
| 1302 | 30 | 0.18936 | 0.14128 |
| 1512 | 35 | 0.16974 | 0.22573 |
| 1722 | 40 | 0.14674 | 0.19164 |
| 1932 | 45 | 0.18286 | 0.27661 |
| 2142 | 50 | 0.17771 | 0.27718 |
| 2352 | 55 | 0.18371 | 0.10968 |
| 2562 | 60 | 0.14388 | 0.20753 |
| 2772 | 65 | 0.19211 | 0.33014 |
| 2982 | 70 | 0.20312 | 0.17622 |
| 3192 | 75 | 0.12814 | 0.30991 |
| 3402 | 80 | 0.21823 | 0.11883 |
| 3612 | 85 | 0.14719 | 0.23914 |
| 3822 | 90 | 0.16638 | 0.12034 |
| 4032 | 95 | 0.20242 | 0.20946 |
| 4242 | 100 | 0.1589 | 0.24978 |
| 4452 | 105 | 0.17411 | 0.29391 |
| 4662 | 110 | 0.21001 | 0.22262 |
| 4872 | 115 | 0.21151 | 0.25465 |
| 5082 | 120 | 0.18642 | 0.1283 |
| 5292 | 125 | 0.18638 | 0.26765 |
| 5502 | 130 | 0.21352 | 0.33422 |
| 5712 | 135 | 0.19294 | 0.15276 |
| 5922 | 140 | 0.21294 | 0.18768 |
| 6132 | 145 | 0.20434 | 0.2449 |
| 6342 | 150 | 0.20934 | 0.27327 |
| 6552 | 155 | 0.21554 | 0.27312 |
| 6762 | 160 | 0.19922 | 0.25044 |
| 6972 | 165 | 0.20925 | 0.18091 |
| 7182 | 170 | 0.21457 | 0.26406 |
| 7392 | 175 | 0.17385 | 0.17705 |
| 7602 | 180 | 0.19534 | 0.17798 |
| 7812 | 185 | 0.18379 | 0.25649 |
| 8022 | 190 | 0.19302 | 0.23879 |
| 8232 | 195 | 0.20557 | 0.238 |
| 8442 | 200 | 0.21239 | 0.27954 |

</details>
