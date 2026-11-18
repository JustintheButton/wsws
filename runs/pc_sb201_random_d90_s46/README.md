# pc_sb201_random_d90_s46

State: **completed**. Record made 2026-11-18 20:27:30 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_random_d90_s46

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12518 (after 42 steps) |
| best score | 0.90113 (after 8022 steps) |
| mean of the last 10 evaluations | 0.87602 |
| lowest of the last 10 evaluations | 0.80835 |
| last evaluation | 0.89956 (after 8442 steps) |
| score from training start positions, last evaluation | 0.95404 |
| first reached 0.5 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| first reached 0.8 | 5502 steps (= epoch 131 of a 90-demonstration run) |
| first reached 0.9 | 8022 steps (= epoch 191 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.94707 / 0.004972 |
| validation loss, first / lowest / last | 0.89335 / 0.0086109 / 0.0088619 |
| action error of the sampling diagnostic, last | 1018.8 |
| largest gradient norm | 4.4605 |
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
| started | 2026-11-18 18:16:58 UTC |
| ended | 2026-11-18 19:53:31 UTC |
| wall-clock time (hours) | 1.6093 |
| of which training steps | 0.31002 |
| of which rollouts | 1.1853 |
| of which validation | 0.084671 |
| of which sampling diagnostic | 0.02914 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.4261e-05 |
| steps per second while training | 7.564 |
| seconds per rollout | 104.08 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_random_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 1.0321 1.0272 1.0317 1.0316 1.0203 1.0128 1.0157 1.0011 0.99794 0.97607 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12518 | 0.10105 |
| 252 | 5 | 0.12222 | 0.11362 |
| 462 | 10 | 0.12564 | 0.094285 |
| 672 | 15 | 0.16168 | 0.1153 |
| 882 | 20 | 0.17004 | 0.28549 |
| 1092 | 25 | 0.24388 | 0.17917 |
| 1302 | 30 | 0.25539 | 0.34992 |
| 1512 | 35 | 0.2546 | 0.35013 |
| 1722 | 40 | 0.25862 | 0.23806 |
| 1932 | 45 | 0.28566 | 0.15335 |
| 2142 | 50 | 0.29764 | 0.41673 |
| 2352 | 55 | 0.29434 | 0.31363 |
| 2562 | 60 | 0.29857 | 0.32165 |
| 2772 | 65 | 0.35424 | 0.40949 |
| 2982 | 70 | 0.3957 | 0.27183 |
| 3192 | 75 | 0.47051 | 0.50819 |
| 3402 | 80 | 0.52308 | 0.41694 |
| 3612 | 85 | 0.51005 | 0.45673 |
| 3822 | 90 | 0.61706 | 0.68257 |
| 4032 | 95 | 0.60033 | 0.70222 |
| 4242 | 100 | 0.68178 | 0.7501 |
| 4452 | 105 | 0.65581 | 0.68929 |
| 4662 | 110 | 0.70662 | 0.85369 |
| 4872 | 115 | 0.76965 | 0.6077 |
| 5082 | 120 | 0.75688 | 0.88904 |
| 5292 | 125 | 0.77397 | 0.75729 |
| 5502 | 130 | 0.81674 | 0.74764 |
| 5712 | 135 | 0.73152 | 0.88956 |
| 5922 | 140 | 0.84047 | 0.86149 |
| 6132 | 145 | 0.84636 | 0.96027 |
| 6342 | 150 | 0.85323 | 0.85918 |
| 6552 | 155 | 0.80835 | 0.96881 |
| 6762 | 160 | 0.86327 | 0.95716 |
| 6972 | 165 | 0.88219 | 0.92103 |
| 7182 | 170 | 0.88684 | 0.92992 |
| 7392 | 175 | 0.86726 | 0.96213 |
| 7602 | 180 | 0.89675 | 0.96286 |
| 7812 | 185 | 0.87691 | 0.94036 |
| 8022 | 190 | 0.90113 | 0.95802 |
| 8232 | 195 | 0.87792 | 0.98124 |
| 8442 | 200 | 0.89956 | 0.95404 |

</details>
