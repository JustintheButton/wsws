# pc_sb201_random_d90_s44

State: **completed**. Record made 2026-11-18 19:27:23 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_random_d90_s44

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 44 |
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
| score at the first evaluation | 0.12466 (after 42 steps) |
| best score | 0.87034 (after 8232 steps) |
| mean of the last 10 evaluations | 0.83742 |
| lowest of the last 10 evaluations | 0.80564 |
| last evaluation | 0.83992 (after 8442 steps) |
| score from training start positions, last evaluation | 0.90112 |
| first reached 0.5 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| first reached 0.8 | 5712 steps (= epoch 136 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.94867 / 0.0048363 |
| validation loss, first / lowest / last | 0.89664 / 0.0090008 / 0.0094511 |
| action error of the sampling diagnostic, last | 916.09 |
| largest gradient norm | 4.143 |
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
| started | 2026-11-18 17:49:56 UTC |
| ended | 2026-11-18 19:04:58 UTC |
| wall-clock time (hours) | 1.2507 |
| of which training steps | 0.27026 |
| of which rollouts | 0.87914 |
| of which validation | 0.074689 |
| of which sampling diagnostic | 0.026481 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.0094e-05 |
| steps per second while training | 8.6768 |
| seconds per rollout | 77.193 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_random_d90_s44 |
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
| first 10 training losses | 1.0232 1.0324 1.032 1.0346 1.0264 1.0227 1.0171 1.0062 0.99764 0.98723 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12466 | 0.11798 |
| 252 | 5 | 0.10421 | 0.17223 |
| 462 | 10 | 0.13089 | 0.19305 |
| 672 | 15 | 0.13566 | 0.22258 |
| 882 | 20 | 0.16375 | 0.19937 |
| 1092 | 25 | 0.25296 | 0.26885 |
| 1302 | 30 | 0.26223 | 0.36375 |
| 1512 | 35 | 0.23484 | 0.44224 |
| 1722 | 40 | 0.22799 | 0.40712 |
| 1932 | 45 | 0.23313 | 0.25141 |
| 2142 | 50 | 0.36047 | 0.39862 |
| 2352 | 55 | 0.27259 | 0.27727 |
| 2562 | 60 | 0.3357 | 0.35287 |
| 2772 | 65 | 0.43143 | 0.44096 |
| 2982 | 70 | 0.35192 | 0.43261 |
| 3192 | 75 | 0.41491 | 0.40808 |
| 3402 | 80 | 0.45149 | 0.5984 |
| 3612 | 85 | 0.56498 | 0.6287 |
| 3822 | 90 | 0.541 | 0.55969 |
| 4032 | 95 | 0.58755 | 0.58405 |
| 4242 | 100 | 0.70021 | 0.72435 |
| 4452 | 105 | 0.67311 | 0.8363 |
| 4662 | 110 | 0.74206 | 0.73736 |
| 4872 | 115 | 0.7532 | 0.89625 |
| 5082 | 120 | 0.79966 | 0.85267 |
| 5292 | 125 | 0.78173 | 0.90624 |
| 5502 | 130 | 0.76512 | 0.69159 |
| 5712 | 135 | 0.82168 | 0.94209 |
| 5922 | 140 | 0.82666 | 0.87675 |
| 6132 | 145 | 0.81168 | 0.91785 |
| 6342 | 150 | 0.83722 | 0.98343 |
| 6552 | 155 | 0.82425 | 0.94868 |
| 6762 | 160 | 0.81896 | 0.97192 |
| 6972 | 165 | 0.86032 | 0.98741 |
| 7182 | 170 | 0.80564 | 0.93613 |
| 7392 | 175 | 0.81352 | 0.92173 |
| 7602 | 180 | 0.85283 | 0.89491 |
| 7812 | 185 | 0.83056 | 0.98048 |
| 8022 | 190 | 0.8579 | 0.95012 |
| 8232 | 195 | 0.87034 | 0.98341 |
| 8442 | 200 | 0.83992 | 0.90112 |

</details>
