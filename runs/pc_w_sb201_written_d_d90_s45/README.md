# pc_w_sb201_written_d_d90_s45

State: **completed**. Record made 2026-11-19 01:38:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_d_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | d_d90_s45.md |
| reply file sha256 | 7e518e1bc410be10007728d7008a397b08143939aa2e9103e05ae0f1df442605 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 292 / 490 / 203072 |
| written on top of | random_init |
| largest written value | 4 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10411 (after 42 steps) |
| best score | 0.96484 (after 5082 steps) |
| mean of the last 10 evaluations | 0.91516 |
| lowest of the last 10 evaluations | 0.8814 |
| last evaluation | 0.93681 (after 8442 steps) |
| score from training start positions, last evaluation | 0.82271 |
| first reached 0.5 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.8 | 2772 steps (= epoch 66 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.21487 / 0.0024012 |
| validation loss, first / lowest / last | 0.20434 / 0.0086805 / 0.0161 |
| action error of the sampling diagnostic, last | 327.15 |
| largest gradient norm | 6.1642 |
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
| started | 2026-11-18 23:21:51 UTC |
| ended | 2026-11-19 01:03:21 UTC |
| wall-clock time (hours) | 1.6917 |
| of which training steps | 0.30324 |
| of which rollouts | 1.2702 |
| of which validation | 0.085303 |
| of which sampling diagnostic | 0.032877 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.5109e-05 |
| steps per second while training | 7.7332 |
| seconds per rollout | 111.53 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_d_d90_s45 |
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
| first 10 training losses | 0.23219 0.22643 0.2137 0.22659 0.2334 0.23631 0.21151 0.21919 0.23741 0.21321 |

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
- [d_d90_s45.md](d_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10411 | 0.12871 |
| 252 | 5 | 0.11556 | 0.17228 |
| 462 | 10 | 0.3247 | 0.31367 |
| 672 | 15 | 0.3276 | 0.32593 |
| 882 | 20 | 0.32528 | 0.43752 |
| 1092 | 25 | 0.29099 | 0.44724 |
| 1302 | 30 | 0.26176 | 0.33241 |
| 1512 | 35 | 0.33778 | 0.31421 |
| 1722 | 40 | 0.29784 | 0.44036 |
| 1932 | 45 | 0.34702 | 0.36616 |
| 2142 | 50 | 0.47354 | 0.59137 |
| 2352 | 55 | 0.70406 | 0.87755 |
| 2562 | 60 | 0.75465 | 0.83134 |
| 2772 | 65 | 0.86282 | 0.83331 |
| 2982 | 70 | 0.91359 | 0.83651 |
| 3192 | 75 | 0.88836 | 0.96785 |
| 3402 | 80 | 0.94792 | 0.97939 |
| 3612 | 85 | 0.89519 | 0.94943 |
| 3822 | 90 | 0.92883 | 0.97065 |
| 4032 | 95 | 0.92285 | 0.98803 |
| 4242 | 100 | 0.89489 | 0.95603 |
| 4452 | 105 | 0.90941 | 0.98362 |
| 4662 | 110 | 0.95174 | 0.98444 |
| 4872 | 115 | 0.90453 | 0.9947 |
| 5082 | 120 | 0.96484 | 0.99052 |
| 5292 | 125 | 0.93445 | 0.97989 |
| 5502 | 130 | 0.92898 | 0.9879 |
| 5712 | 135 | 0.92934 | 0.70413 |
| 5922 | 140 | 0.94501 | 0.93993 |
| 6132 | 145 | 0.93322 | 0.9906 |
| 6342 | 150 | 0.93005 | 0.8362 |
| 6552 | 155 | 0.89887 | 0.999 |
| 6762 | 160 | 0.88453 | 0.84194 |
| 6972 | 165 | 0.8814 | 0.99184 |
| 7182 | 170 | 0.93031 | 0.99202 |
| 7392 | 175 | 0.93768 | 0.99245 |
| 7602 | 180 | 0.92725 | 0.98668 |
| 7812 | 185 | 0.91195 | 0.83522 |
| 8022 | 190 | 0.92105 | 0.98938 |
| 8232 | 195 | 0.92173 | 0.99998 |
| 8442 | 200 | 0.93681 | 0.82271 |

</details>
