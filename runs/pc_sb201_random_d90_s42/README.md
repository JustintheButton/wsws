# pc_sb201_random_d90_s42

State: **completed**. Record made 2026-11-18 17:27:09 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_random_d90_s42

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 42 |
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
| score at the first evaluation | 0.11545 (after 42 steps) |
| best score | 0.93972 (after 8442 steps) |
| mean of the last 10 evaluations | 0.91011 |
| lowest of the last 10 evaluations | 0.86557 |
| last evaluation | 0.93972 (after 8442 steps) |
| score from training start positions, last evaluation | 0.94449 |
| first reached 0.5 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| first reached 0.8 | 5082 steps (= epoch 121 of a 90-demonstration run) |
| first reached 0.9 | 6132 steps (= epoch 146 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.95429 / 0.0049191 |
| validation loss, first / lowest / last | 0.89718 / 0.0086142 / 0.0091272 |
| action error of the sampling diagnostic, last | 954.48 |
| largest gradient norm | 4.2148 |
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
| started | 2026-11-18 15:18:45 UTC |
| ended | 2026-11-18 16:33:54 UTC |
| wall-clock time (hours) | 1.2524 |
| of which training steps | 0.27469 |
| of which rollouts | 0.87807 |
| of which validation | 0.075154 |
| of which sampling diagnostic | 0.024422 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.0747e-05 |
| steps per second while training | 8.5369 |
| seconds per rollout | 77.099 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_random_d90_s42 |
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
| first 10 training losses | 1.0517 1.0478 1.0508 1.058 1.0519 1.0439 1.036 1.0295 1.0229 1.0084 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11545 | 0.12006 |
| 252 | 5 | 0.12377 | 0.16966 |
| 462 | 10 | 0.13591 | 0.11992 |
| 672 | 15 | 0.14968 | 0.1358 |
| 882 | 20 | 0.23676 | 0.28047 |
| 1092 | 25 | 0.26612 | 0.36506 |
| 1302 | 30 | 0.18008 | 0.33054 |
| 1512 | 35 | 0.25504 | 0.2616 |
| 1722 | 40 | 0.24404 | 0.41073 |
| 1932 | 45 | 0.30667 | 0.24144 |
| 2142 | 50 | 0.28276 | 0.28817 |
| 2352 | 55 | 0.23206 | 0.24157 |
| 2562 | 60 | 0.31549 | 0.17198 |
| 2772 | 65 | 0.31041 | 0.52033 |
| 2982 | 70 | 0.41293 | 0.38284 |
| 3192 | 75 | 0.51873 | 0.53703 |
| 3402 | 80 | 0.48327 | 0.67674 |
| 3612 | 85 | 0.57092 | 0.55711 |
| 3822 | 90 | 0.57262 | 0.71708 |
| 4032 | 95 | 0.73209 | 0.73873 |
| 4242 | 100 | 0.7159 | 0.77264 |
| 4452 | 105 | 0.77317 | 0.6998 |
| 4662 | 110 | 0.72915 | 0.77536 |
| 4872 | 115 | 0.78991 | 0.74393 |
| 5082 | 120 | 0.81405 | 0.90337 |
| 5292 | 125 | 0.82335 | 0.91953 |
| 5502 | 130 | 0.79674 | 0.95099 |
| 5712 | 135 | 0.86813 | 0.94832 |
| 5922 | 140 | 0.82271 | 0.93752 |
| 6132 | 145 | 0.90482 | 0.95508 |
| 6342 | 150 | 0.87787 | 0.87905 |
| 6552 | 155 | 0.86557 | 0.98838 |
| 6762 | 160 | 0.90539 | 0.90506 |
| 6972 | 165 | 0.92337 | 0.98505 |
| 7182 | 170 | 0.91462 | 0.98074 |
| 7392 | 175 | 0.88566 | 0.95232 |
| 7602 | 180 | 0.91985 | 0.96258 |
| 7812 | 185 | 0.90347 | 0.92622 |
| 8022 | 190 | 0.92321 | 0.9929 |
| 8232 | 195 | 0.92021 | 0.98553 |
| 8442 | 200 | 0.93972 | 0.94449 |

</details>
