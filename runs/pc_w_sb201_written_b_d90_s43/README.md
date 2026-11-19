# pc_w_sb201_written_b_d90_s43

State: **completed**. Record made 2026-11-19 16:09:52 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_b_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | b_d90_s43.md |
| reply file sha256 | e0324f82f4321d5b6669213c25129eaa93d51c56ef348bbb55742838800cfc2b |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 908 / 996 / 5693245 |
| written on top of | random_init |
| largest written value | 414.78 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.13799 (after 42 steps) |
| best score | 0.97197 (after 6342 steps) |
| mean of the last 10 evaluations | 0.95267 |
| lowest of the last 10 evaluations | 0.93894 |
| last evaluation | 0.9452 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99966 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.087561 / 0.0017217 |
| validation loss, first / lowest / last | 0.082765 / 0.008152 / 0.018464 |
| action error of the sampling diagnostic, last | 194.19 |
| largest gradient norm | 1.9949 |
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
| started | 2026-11-19 14:44:50 UTC |
| ended | 2026-11-19 15:59:52 UTC |
| wall-clock time (hours) | 1.2505 |
| of which training steps | 0.25403 |
| of which rollouts | 0.90304 |
| of which validation | 0.069543 |
| of which sampling diagnostic | 0.023806 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.0711e-05 |
| steps per second while training | 9.231 |
| seconds per rollout | 79.291 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_b_d90_s43 |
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
| first 10 training losses | 0.069579 0.075987 0.094922 0.081768 0.089363 0.0957 0.10631 0.10885 0.075115 0.092012 |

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
- [b_d90_s43.md](b_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.13799 | 0.11789 |
| 252 | 5 | 0.23366 | 0.38983 |
| 462 | 10 | 0.28653 | 0.46891 |
| 672 | 15 | 0.31304 | 0.31948 |
| 882 | 20 | 0.42153 | 0.46399 |
| 1092 | 25 | 0.43537 | 0.51076 |
| 1302 | 30 | 0.54082 | 0.56832 |
| 1512 | 35 | 0.65457 | 0.61609 |
| 1722 | 40 | 0.74806 | 0.89787 |
| 1932 | 45 | 0.75591 | 0.95134 |
| 2142 | 50 | 0.85642 | 0.88751 |
| 2352 | 55 | 0.87505 | 0.7933 |
| 2562 | 60 | 0.86938 | 0.91449 |
| 2772 | 65 | 0.89561 | 0.87969 |
| 2982 | 70 | 0.91941 | 0.85941 |
| 3192 | 75 | 0.90598 | 0.9657 |
| 3402 | 80 | 0.92317 | 0.9875 |
| 3612 | 85 | 0.9401 | 0.96806 |
| 3822 | 90 | 0.94194 | 0.99039 |
| 4032 | 95 | 0.89884 | 0.99492 |
| 4242 | 100 | 0.9066 | 0.97257 |
| 4452 | 105 | 0.90914 | 0.95948 |
| 4662 | 110 | 0.92559 | 0.98501 |
| 4872 | 115 | 0.94594 | 0.97181 |
| 5082 | 120 | 0.92933 | 0.9854 |
| 5292 | 125 | 0.91981 | 0.994 |
| 5502 | 130 | 0.94994 | 0.99721 |
| 5712 | 135 | 0.92626 | 0.99462 |
| 5922 | 140 | 0.96958 | 0.99452 |
| 6132 | 145 | 0.94918 | 0.99292 |
| 6342 | 150 | 0.97197 | 1 |
| 6552 | 155 | 0.95304 | 0.99148 |
| 6762 | 160 | 0.93908 | 0.98119 |
| 6972 | 165 | 0.95467 | 0.99974 |
| 7182 | 170 | 0.96499 | 0.99991 |
| 7392 | 175 | 0.93894 | 1 |
| 7602 | 180 | 0.94675 | 0.98609 |
| 7812 | 185 | 0.95509 | 0.97827 |
| 8022 | 190 | 0.96377 | 1 |
| 8232 | 195 | 0.96515 | 0.99983 |
| 8442 | 200 | 0.9452 | 0.99966 |

</details>
