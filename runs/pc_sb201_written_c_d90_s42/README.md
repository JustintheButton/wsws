# pc_sb201_written_c_d90_s42

State: **completed**. Record made 2026-11-18 18:27:15 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_c_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | c_probe.md |
| reply file sha256 | 2972199435be51f923dffb2b66e306ae6362391a2da7b9598bc27fd624191974 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 478 / 486 / 1305553 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12433 (after 42 steps) |
| best score | 0.9304 (after 3192 steps) |
| mean of the last 10 evaluations | 0.89259 |
| lowest of the last 10 evaluations | 0.85771 |
| last evaluation | 0.89634 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99098 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.091499 / 0.0022652 |
| validation loss, first / lowest / last | 0.086745 / 0.0083642 / 0.015501 |
| action error of the sampling diagnostic, last | 266.65 |
| largest gradient norm | 22.011 |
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
| started | 2026-11-18 16:34:21 UTC |
| ended | 2026-11-18 17:49:31 UTC |
| wall-clock time (hours) | 1.2527 |
| of which training steps | 0.25984 |
| of which rollouts | 0.89348 |
| of which validation | 0.071538 |
| of which sampling diagnostic | 0.027725 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.2812e-05 |
| steps per second while training | 9.0248 |
| seconds per rollout | 78.452 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_c_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.095377 0.070246 0.11669 0.11995 0.09695 0.076134 0.097877 0.097189 0.1232 0.087426 |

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
- [c_probe.md](c_probe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12433 | 0.14478 |
| 252 | 5 | 0.1687 | 0.1668 |
| 462 | 10 | 0.24754 | 0.26254 |
| 672 | 15 | 0.29426 | 0.25936 |
| 882 | 20 | 0.29825 | 0.40708 |
| 1092 | 25 | 0.34424 | 0.28719 |
| 1302 | 30 | 0.51462 | 0.53723 |
| 1512 | 35 | 0.60039 | 0.69917 |
| 1722 | 40 | 0.75862 | 0.58516 |
| 1932 | 45 | 0.77445 | 0.8719 |
| 2142 | 50 | 0.84087 | 0.86476 |
| 2352 | 55 | 0.84641 | 0.82734 |
| 2562 | 60 | 0.85503 | 0.89794 |
| 2772 | 65 | 0.8503 | 0.93035 |
| 2982 | 70 | 0.88671 | 0.93905 |
| 3192 | 75 | 0.9304 | 0.96635 |
| 3402 | 80 | 0.89866 | 0.98683 |
| 3612 | 85 | 0.91968 | 0.91097 |
| 3822 | 90 | 0.91873 | 0.9179 |
| 4032 | 95 | 0.8758 | 0.95388 |
| 4242 | 100 | 0.89856 | 0.91521 |
| 4452 | 105 | 0.91441 | 0.97224 |
| 4662 | 110 | 0.88541 | 0.90179 |
| 4872 | 115 | 0.91406 | 0.97917 |
| 5082 | 120 | 0.87789 | 0.99939 |
| 5292 | 125 | 0.89669 | 0.99273 |
| 5502 | 130 | 0.88578 | 0.98357 |
| 5712 | 135 | 0.92558 | 0.99861 |
| 5922 | 140 | 0.88625 | 0.98518 |
| 6132 | 145 | 0.89498 | 0.99108 |
| 6342 | 150 | 0.88295 | 0.99609 |
| 6552 | 155 | 0.90133 | 0.9969 |
| 6762 | 160 | 0.85771 | 1 |
| 6972 | 165 | 0.89636 | 0.99015 |
| 7182 | 170 | 0.89276 | 0.97594 |
| 7392 | 175 | 0.8982 | 0.97696 |
| 7602 | 180 | 0.90402 | 0.99434 |
| 7812 | 185 | 0.88975 | 0.99555 |
| 8022 | 190 | 0.88833 | 0.99948 |
| 8232 | 195 | 0.9011 | 0.97908 |
| 8442 | 200 | 0.89634 | 0.99098 |

</details>
