# pc_w_sb201_written_c_d90_s46

State: **completed**. Record made 2026-11-19 03:38:24 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_c_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | c_d90_s46.md |
| reply file sha256 | 5f144fdccf87b841d2f757dc33ee16b5ca5a8dc732e8956198e714a49fa1cbd6 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 587 / 587 / 859027 |
| written on top of | random_init |
| largest written value | 13 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11308 (after 42 steps) |
| best score | 0.94424 (after 6972 steps) |
| mean of the last 10 evaluations | 0.91157 |
| lowest of the last 10 evaluations | 0.88651 |
| last evaluation | 0.89048 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99209 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.069473 / 0.0021531 |
| validation loss, first / lowest / last | 0.066127 / 0.0088551 / 0.015488 |
| action error of the sampling diagnostic, last | 347.81 |
| largest gradient norm | 6.3483 |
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
| started | 2026-11-19 01:19:31 UTC |
| ended | 2026-11-19 03:36:59 UTC |
| wall-clock time (hours) | 2.2911 |
| of which training steps | 0.41109 |
| of which rollouts | 1.7196 |
| of which validation | 0.11626 |
| of which sampling diagnostic | 0.044052 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010338 |
| steps per second while training | 5.7044 |
| seconds per rollout | 150.99 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_c_d90_s46 |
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
| first 10 training losses | 0.059658 0.080961 0.068678 0.061269 0.077423 0.078267 0.067708 0.064738 0.082091 0.075359 |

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
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [c_d90_s46.md](c_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11308 | 0.14134 |
| 252 | 5 | 0.15618 | 0.25425 |
| 462 | 10 | 0.28537 | 0.32798 |
| 672 | 15 | 0.24523 | 0.4063 |
| 882 | 20 | 0.28935 | 0.23271 |
| 1092 | 25 | 0.28895 | 0.54244 |
| 1302 | 30 | 0.34342 | 0.29723 |
| 1512 | 35 | 0.52772 | 0.64942 |
| 1722 | 40 | 0.61835 | 0.57765 |
| 1932 | 45 | 0.7401 | 0.7295 |
| 2142 | 50 | 0.78182 | 0.7619 |
| 2352 | 55 | 0.7851 | 0.89357 |
| 2562 | 60 | 0.86764 | 0.93508 |
| 2772 | 65 | 0.8375 | 0.95869 |
| 2982 | 70 | 0.91116 | 0.9146 |
| 3192 | 75 | 0.86539 | 0.96816 |
| 3402 | 80 | 0.86898 | 0.97144 |
| 3612 | 85 | 0.88872 | 0.96325 |
| 3822 | 90 | 0.85145 | 0.95332 |
| 4032 | 95 | 0.89239 | 0.98352 |
| 4242 | 100 | 0.90856 | 0.97226 |
| 4452 | 105 | 0.87902 | 0.97822 |
| 4662 | 110 | 0.8987 | 0.97093 |
| 4872 | 115 | 0.90458 | 0.97084 |
| 5082 | 120 | 0.86808 | 0.98685 |
| 5292 | 125 | 0.87917 | 0.99441 |
| 5502 | 130 | 0.94412 | 0.99105 |
| 5712 | 135 | 0.92174 | 0.99618 |
| 5922 | 140 | 0.91165 | 0.97546 |
| 6132 | 145 | 0.86537 | 0.98829 |
| 6342 | 150 | 0.9106 | 0.95581 |
| 6552 | 155 | 0.90729 | 0.99008 |
| 6762 | 160 | 0.90268 | 0.99267 |
| 6972 | 165 | 0.94424 | 0.99597 |
| 7182 | 170 | 0.92819 | 0.98971 |
| 7392 | 175 | 0.88651 | 0.99856 |
| 7602 | 180 | 0.90595 | 0.99592 |
| 7812 | 185 | 0.89608 | 0.99493 |
| 8022 | 190 | 0.92356 | 0.97437 |
| 8232 | 195 | 0.93073 | 0.98822 |
| 8442 | 200 | 0.89048 | 0.99209 |

</details>
