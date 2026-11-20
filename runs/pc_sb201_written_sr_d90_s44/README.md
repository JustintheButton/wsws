# pc_sb201_written_sr_d90_s44

State: **completed**. Record made 2026-11-20 08:22:10 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_sr_d90_s44

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | sr_stats_d90.md |
| reply file sha256 | 097a567f58e2499e1a23953d4bcfe35865c52cc16bf73b64f0356328b1867bd1 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 804 / 2523 / 475135 |
| written on top of | random_init |
| largest written value | 1928.8 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10537 (after 42 steps) |
| best score | 0.96294 (after 5502 steps) |
| mean of the last 10 evaluations | 0.91091 |
| lowest of the last 10 evaluations | 0.85413 |
| last evaluation | 0.92053 (after 8442 steps) |
| score from training start positions, last evaluation | 0.8527 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.9 | 2772 steps (= epoch 66 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.087201 / 0.0024495 |
| validation loss, first / lowest / last | 0.092703 / 0.0081087 / 0.012344 |
| action error of the sampling diagnostic, last | 260.65 |
| largest gradient norm | 894.49 |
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
| started | 2026-11-20 06:34:45 UTC |
| ended | 2026-11-20 08:05:07 UTC |
| wall-clock time (hours) | 1.5062 |
| of which training steps | 0.29679 |
| of which rollouts | 1.0961 |
| of which validation | 0.082819 |
| of which sampling diagnostic | 0.030445 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00011377 |
| steps per second while training | 7.9012 |
| seconds per rollout | 96.239 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_sr_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.094373 0.09249 0.084815 0.086043 0.089408 0.088712 0.081476 0.083741 0.083593 0.082859 |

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
- [sr_stats_d90.md](sr_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10537 | 0.12155 |
| 252 | 5 | 0.15915 | 0.12817 |
| 462 | 10 | 0.22523 | 0.2057 |
| 672 | 15 | 0.28337 | 0.34271 |
| 882 | 20 | 0.35782 | 0.20807 |
| 1092 | 25 | 0.49461 | 0.43884 |
| 1302 | 30 | 0.66745 | 0.6315 |
| 1512 | 35 | 0.78803 | 0.8894 |
| 1722 | 40 | 0.74411 | 0.8661 |
| 1932 | 45 | 0.83227 | 0.68636 |
| 2142 | 50 | 0.89057 | 0.9567 |
| 2352 | 55 | 0.83428 | 0.95431 |
| 2562 | 60 | 0.86921 | 0.96233 |
| 2772 | 65 | 0.91564 | 0.93065 |
| 2982 | 70 | 0.92038 | 0.91998 |
| 3192 | 75 | 0.89429 | 0.99813 |
| 3402 | 80 | 0.85873 | 0.95878 |
| 3612 | 85 | 0.96044 | 0.96108 |
| 3822 | 90 | 0.88669 | 0.9781 |
| 4032 | 95 | 0.92525 | 0.96748 |
| 4242 | 100 | 0.91752 | 0.96005 |
| 4452 | 105 | 0.90287 | 0.97045 |
| 4662 | 110 | 0.90116 | 0.98543 |
| 4872 | 115 | 0.93238 | 0.92184 |
| 5082 | 120 | 0.89126 | 0.98727 |
| 5292 | 125 | 0.88664 | 1 |
| 5502 | 130 | 0.96294 | 0.96932 |
| 5712 | 135 | 0.89025 | 0.98367 |
| 5922 | 140 | 0.90356 | 0.97097 |
| 6132 | 145 | 0.88971 | 0.97199 |
| 6342 | 150 | 0.92155 | 0.98425 |
| 6552 | 155 | 0.90989 | 0.97898 |
| 6762 | 160 | 0.85413 | 0.97994 |
| 6972 | 165 | 0.95115 | 0.98418 |
| 7182 | 170 | 0.87925 | 0.91425 |
| 7392 | 175 | 0.89237 | 0.98643 |
| 7602 | 180 | 0.94815 | 0.97313 |
| 7812 | 185 | 0.91768 | 0.95373 |
| 8022 | 190 | 0.91834 | 0.98966 |
| 8232 | 195 | 0.91762 | 0.99701 |
| 8442 | 200 | 0.92053 | 0.8527 |

</details>
