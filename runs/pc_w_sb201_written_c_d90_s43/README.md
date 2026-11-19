# pc_w_sb201_written_c_d90_s43

State: **completed**. Record made 2026-11-19 07:38:56 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_c_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | c_d90_s43.md |
| reply file sha256 | f0679adbc377b5e4dcb86c58f8720f339f810b05cc72efa6c74216f0f02d4d7b |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 65 / 65 / 57006358 |
| written on top of | random_init |
| largest written value | 1.0625 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1311 (after 42 steps) |
| best score | 0.91481 (after 4662 steps) |
| mean of the last 10 evaluations | 0.85481 |
| lowest of the last 10 evaluations | 0.82294 |
| last evaluation | 0.84601 (after 8442 steps) |
| score from training start positions, last evaluation | 0.98517 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.88601 / 0.0031247 |
| validation loss, first / lowest / last | 0.88445 / 0.0088436 / 0.012012 |
| action error of the sampling diagnostic, last | 561.8 |
| largest gradient norm | 2.0688 |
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
| started | 2026-11-19 05:42:21 UTC |
| ended | 2026-11-19 07:10:52 UTC |
| wall-clock time (hours) | 1.4753 |
| of which training steps | 0.26932 |
| of which rollouts | 1.1038 |
| of which validation | 0.074732 |
| of which sampling diagnostic | 0.027399 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010407 |
| steps per second while training | 8.7072 |
| seconds per rollout | 96.918 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_c_d90_s43 |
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
| first 10 training losses | 0.88289 0.88706 0.8917 0.88861 0.88943 0.88175 0.87912 0.88101 0.87941 0.88813 |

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
- [c_d90_s43.md](c_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1311 | 0.15139 |
| 252 | 5 | 0.11755 | 0.13688 |
| 462 | 10 | 0.12192 | 0.15697 |
| 672 | 15 | 0.12906 | 0.16646 |
| 882 | 20 | 0.23575 | 0.26921 |
| 1092 | 25 | 0.23413 | 0.31081 |
| 1302 | 30 | 0.29218 | 0.32051 |
| 1512 | 35 | 0.34477 | 0.42955 |
| 1722 | 40 | 0.54715 | 0.40167 |
| 1932 | 45 | 0.54503 | 0.52272 |
| 2142 | 50 | 0.66524 | 0.4175 |
| 2352 | 55 | 0.74931 | 0.74199 |
| 2562 | 60 | 0.74232 | 0.73586 |
| 2772 | 65 | 0.7693 | 0.73636 |
| 2982 | 70 | 0.84615 | 0.73804 |
| 3192 | 75 | 0.87871 | 0.95265 |
| 3402 | 80 | 0.82745 | 0.8409 |
| 3612 | 85 | 0.86026 | 0.91472 |
| 3822 | 90 | 0.86238 | 0.96123 |
| 4032 | 95 | 0.86394 | 0.98753 |
| 4242 | 100 | 0.91022 | 0.98624 |
| 4452 | 105 | 0.88721 | 0.9364 |
| 4662 | 110 | 0.91481 | 0.94564 |
| 4872 | 115 | 0.88785 | 0.97262 |
| 5082 | 120 | 0.89925 | 0.93043 |
| 5292 | 125 | 0.86108 | 0.97597 |
| 5502 | 130 | 0.87289 | 0.97285 |
| 5712 | 135 | 0.86919 | 0.9767 |
| 5922 | 140 | 0.88149 | 0.99281 |
| 6132 | 145 | 0.86461 | 0.99756 |
| 6342 | 150 | 0.89619 | 0.97225 |
| 6552 | 155 | 0.85596 | 0.98813 |
| 6762 | 160 | 0.83398 | 0.99322 |
| 6972 | 165 | 0.86736 | 0.95843 |
| 7182 | 170 | 0.89843 | 0.98549 |
| 7392 | 175 | 0.85696 | 0.98352 |
| 7602 | 180 | 0.86459 | 0.98307 |
| 7812 | 185 | 0.85288 | 0.97637 |
| 8022 | 190 | 0.84903 | 0.98984 |
| 8232 | 195 | 0.82294 | 0.98476 |
| 8442 | 200 | 0.84601 | 0.98517 |

</details>
