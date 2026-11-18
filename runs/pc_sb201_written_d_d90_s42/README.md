# pc_sb201_written_d_d90_s42

State: **completed**. Record made 2026-11-18 17:27:09 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_d_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | d_oneshot.md |
| reply file sha256 | a408f3ca90252a1574d5545b4a105c932a1d3227bc99ca8d67c7690378af2cef |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 324 / 324 / 181268 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10195 (after 42 steps) |
| best score | 0.92597 (after 6342 steps) |
| mean of the last 10 evaluations | 0.89093 |
| lowest of the last 10 evaluations | 0.85941 |
| last evaluation | 0.88938 (after 8442 steps) |
| score from training start positions, last evaluation | 0.85076 |
| first reached 0.5 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.8 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| first reached 0.9 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.23482 / 0.0024547 |
| validation loss, first / lowest / last | 0.22045 / 0.0085929 / 0.015628 |
| action error of the sampling diagnostic, last | 272.01 |
| largest gradient norm | 7.7322 |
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
| started | 2026-11-18 15:44:48 UTC |
| ended | 2026-11-18 16:59:54 UTC |
| wall-clock time (hours) | 1.2518 |
| of which training steps | 0.26254 |
| of which rollouts | 0.88269 |
| of which validation | 0.075326 |
| of which sampling diagnostic | 0.031121 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.1269e-05 |
| steps per second while training | 8.9319 |
| seconds per rollout | 77.504 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_d_d90_s42 |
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
| first 10 training losses | 0.2425 0.22278 0.26099 0.25958 0.25031 0.21654 0.25118 0.24871 0.26619 0.24524 |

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
- [d_oneshot.md](d_oneshot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10195 | 0.10992 |
| 252 | 5 | 0.12061 | 0.18225 |
| 462 | 10 | 0.20739 | 0.25657 |
| 672 | 15 | 0.32996 | 0.37881 |
| 882 | 20 | 0.37469 | 0.49388 |
| 1092 | 25 | 0.3164 | 0.28075 |
| 1302 | 30 | 0.27149 | 0.36091 |
| 1512 | 35 | 0.32986 | 0.40088 |
| 1722 | 40 | 0.29018 | 0.2871 |
| 1932 | 45 | 0.36162 | 0.30851 |
| 2142 | 50 | 0.41436 | 0.47281 |
| 2352 | 55 | 0.56561 | 0.77949 |
| 2562 | 60 | 0.70087 | 0.71654 |
| 2772 | 65 | 0.64931 | 0.83634 |
| 2982 | 70 | 0.84531 | 0.84819 |
| 3192 | 75 | 0.84828 | 0.92196 |
| 3402 | 80 | 0.85302 | 0.9661 |
| 3612 | 85 | 0.90498 | 0.84153 |
| 3822 | 90 | 0.89228 | 0.96368 |
| 4032 | 95 | 0.88923 | 0.97959 |
| 4242 | 100 | 0.90099 | 0.94963 |
| 4452 | 105 | 0.89643 | 0.90365 |
| 4662 | 110 | 0.90743 | 0.83113 |
| 4872 | 115 | 0.88417 | 0.87817 |
| 5082 | 120 | 0.89357 | 0.85797 |
| 5292 | 125 | 0.9231 | 0.84878 |
| 5502 | 130 | 0.90719 | 0.96868 |
| 5712 | 135 | 0.90938 | 0.95659 |
| 5922 | 140 | 0.90306 | 0.99463 |
| 6132 | 145 | 0.90694 | 0.86513 |
| 6342 | 150 | 0.92597 | 0.89344 |
| 6552 | 155 | 0.85941 | 0.9733 |
| 6762 | 160 | 0.87686 | 0.83114 |
| 6972 | 165 | 0.88545 | 0.91472 |
| 7182 | 170 | 0.91528 | 0.8973 |
| 7392 | 175 | 0.88591 | 0.96422 |
| 7602 | 180 | 0.90838 | 0.853 |
| 7812 | 185 | 0.88607 | 0.98122 |
| 8022 | 190 | 0.91281 | 0.83305 |
| 8232 | 195 | 0.88973 | 0.95078 |
| 8442 | 200 | 0.88938 | 0.85076 |

</details>
