# pc_w_sb201_written_b_d90_s45

State: **completed**. Record made 2026-11-19 17:10:00 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_b_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | b_d90_s45.md |
| reply file sha256 | 03201b959b50a83d307a4a23251f35150bb866043f1c83956b23a8ac87c1f2a3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 739 / 1123 / 1374934 |
| written on top of | random_init |
| largest written value | 400 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.17141 (after 42 steps) |
| best score | 0.97249 (after 5712 steps) |
| mean of the last 10 evaluations | 0.91639 |
| lowest of the last 10 evaluations | 0.88743 |
| last evaluation | 0.93691 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99926 |
| first reached 0.5 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.8 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.9 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.082522 / 0.0021603 |
| validation loss, first / lowest / last | 0.077715 / 0.0077561 / 0.01368 |
| action error of the sampling diagnostic, last | 295.75 |
| largest gradient norm | 2.4619 |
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
| started | 2026-11-19 14:59:21 UTC |
| ended | 2026-11-19 16:14:17 UTC |
| wall-clock time (hours) | 1.2489 |
| of which training steps | 0.24821 |
| of which rollouts | 0.90426 |
| of which validation | 0.069681 |
| of which sampling diagnostic | 0.026642 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.3415e-05 |
| steps per second while training | 9.4477 |
| seconds per rollout | 79.398 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_b_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 0.090627 0.088806 0.073575 0.089935 0.10095 0.10458 0.092315 0.081387 0.09568 0.075681 |

## Overrides on the command line

```
- training.seed=45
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
- [b_d90_s45.md](b_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.17141 | 0.25983 |
| 252 | 5 | 0.21523 | 0.25608 |
| 462 | 10 | 0.28463 | 0.33181 |
| 672 | 15 | 0.29466 | 0.19588 |
| 882 | 20 | 0.43048 | 0.43495 |
| 1092 | 25 | 0.57281 | 0.62934 |
| 1302 | 30 | 0.76097 | 0.70218 |
| 1512 | 35 | 0.76236 | 0.92343 |
| 1722 | 40 | 0.90102 | 0.94996 |
| 1932 | 45 | 0.89512 | 0.9662 |
| 2142 | 50 | 0.91104 | 0.97303 |
| 2352 | 55 | 0.88854 | 0.96167 |
| 2562 | 60 | 0.90752 | 0.98523 |
| 2772 | 65 | 0.9095 | 0.96423 |
| 2982 | 70 | 0.9455 | 0.99151 |
| 3192 | 75 | 0.91958 | 0.81905 |
| 3402 | 80 | 0.93015 | 0.99307 |
| 3612 | 85 | 0.92482 | 0.97065 |
| 3822 | 90 | 0.94625 | 0.97918 |
| 4032 | 95 | 0.92606 | 0.98008 |
| 4242 | 100 | 0.89872 | 0.9871 |
| 4452 | 105 | 0.94668 | 0.88102 |
| 4662 | 110 | 0.94824 | 0.98576 |
| 4872 | 115 | 0.92268 | 0.99726 |
| 5082 | 120 | 0.95663 | 0.98506 |
| 5292 | 125 | 0.93594 | 0.98627 |
| 5502 | 130 | 0.94395 | 0.9965 |
| 5712 | 135 | 0.97249 | 0.98426 |
| 5922 | 140 | 0.93091 | 0.98126 |
| 6132 | 145 | 0.89627 | 0.9853 |
| 6342 | 150 | 0.93451 | 0.96589 |
| 6552 | 155 | 0.91141 | 0.97451 |
| 6762 | 160 | 0.93685 | 0.95418 |
| 6972 | 165 | 0.88743 | 0.92749 |
| 7182 | 170 | 0.89735 | 0.99875 |
| 7392 | 175 | 0.92676 | 0.99527 |
| 7602 | 180 | 0.89986 | 0.97502 |
| 7812 | 185 | 0.94351 | 0.97304 |
| 8022 | 190 | 0.92341 | 0.99412 |
| 8232 | 195 | 0.9004 | 0.99743 |
| 8442 | 200 | 0.93691 | 0.99926 |

</details>
