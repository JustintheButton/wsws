# pc_w_sb201_written_d_d90_s44

State: **completed**. Record made 2026-11-19 01:38:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_d_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | d_d90_s44.md |
| reply file sha256 | 4f5355f5baf1805233e5f4c565d6c84760f4990035b3c058b9c8f94786b584d8 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 308 / 484 / 201748 |
| written on top of | random_init |
| largest written value | 1 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1137 (after 42 steps) |
| best score | 0.96636 (after 6132 steps) |
| mean of the last 10 evaluations | 0.91447 |
| lowest of the last 10 evaluations | 0.88952 |
| last evaluation | 0.90499 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99364 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.17053 / 0.0026607 |
| validation loss, first / lowest / last | 0.16314 / 0.0092762 / 0.016413 |
| action error of the sampling diagnostic, last | 261.96 |
| largest gradient norm | 1.7973 |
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
| started | 2026-11-18 23:17:51 UTC |
| ended | 2026-11-19 00:55:45 UTC |
| wall-clock time (hours) | 1.6319 |
| of which training steps | 0.30879 |
| of which rollouts | 1.2086 |
| of which validation | 0.084519 |
| of which sampling diagnostic | 0.029834 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.7249e-05 |
| steps per second while training | 7.5941 |
| seconds per rollout | 106.12 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_d_d90_s44 |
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
| first 10 training losses | 0.18538 0.18413 0.17506 0.1817 0.18551 0.18279 0.16526 0.17137 0.17348 0.17265 |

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
- [d_d90_s44.md](d_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1137 | 0.11068 |
| 252 | 5 | 0.1462 | 0.17655 |
| 462 | 10 | 0.2303 | 0.22001 |
| 672 | 15 | 0.30049 | 0.35348 |
| 882 | 20 | 0.29983 | 0.235 |
| 1092 | 25 | 0.25601 | 0.41717 |
| 1302 | 30 | 0.39305 | 0.40685 |
| 1512 | 35 | 0.57213 | 0.59481 |
| 1722 | 40 | 0.72071 | 0.74032 |
| 1932 | 45 | 0.71219 | 0.61698 |
| 2142 | 50 | 0.82982 | 0.81705 |
| 2352 | 55 | 0.83542 | 0.92066 |
| 2562 | 60 | 0.84549 | 0.81514 |
| 2772 | 65 | 0.88225 | 0.9612 |
| 2982 | 70 | 0.88323 | 0.97529 |
| 3192 | 75 | 0.87536 | 0.99919 |
| 3402 | 80 | 0.91445 | 0.991 |
| 3612 | 85 | 0.89556 | 0.96927 |
| 3822 | 90 | 0.87408 | 0.97232 |
| 4032 | 95 | 0.92324 | 0.99773 |
| 4242 | 100 | 0.90166 | 0.99219 |
| 4452 | 105 | 0.90025 | 0.9822 |
| 4662 | 110 | 0.94522 | 0.90768 |
| 4872 | 115 | 0.91223 | 0.96872 |
| 5082 | 120 | 0.90702 | 0.98306 |
| 5292 | 125 | 0.87476 | 0.96542 |
| 5502 | 130 | 0.90267 | 0.98608 |
| 5712 | 135 | 0.91147 | 0.91362 |
| 5922 | 140 | 0.90945 | 0.98327 |
| 6132 | 145 | 0.96636 | 0.99768 |
| 6342 | 150 | 0.92724 | 0.99968 |
| 6552 | 155 | 0.88952 | 0.97388 |
| 6762 | 160 | 0.92966 | 0.98242 |
| 6972 | 165 | 0.91409 | 0.99619 |
| 7182 | 170 | 0.91177 | 1 |
| 7392 | 175 | 0.91811 | 0.97017 |
| 7602 | 180 | 0.93357 | 0.91931 |
| 7812 | 185 | 0.92252 | 0.99495 |
| 8022 | 190 | 0.91139 | 0.99468 |
| 8232 | 195 | 0.90909 | 0.98917 |
| 8442 | 200 | 0.90499 | 0.99364 |

</details>
