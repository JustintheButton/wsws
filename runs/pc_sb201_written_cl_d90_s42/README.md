# pc_sb201_written_cl_d90_s42

State: **completed**. Record made 2026-11-18 23:37:53 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_cl_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | c_lossprobe.md |
| reply file sha256 | 14ea34faa1ffd435afb2571f5675bf8a7f7d627cb6c85e924878f5551df089c3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 313 / 313 / 197282 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11226 (after 42 steps) |
| best score | 0.95353 (after 6132 steps) |
| mean of the last 10 evaluations | 0.91958 |
| lowest of the last 10 evaluations | 0.90447 |
| last evaluation | 0.95256 (after 8442 steps) |
| score from training start positions, last evaluation | 0.98324 |
| first reached 0.5 | 2772 steps (= epoch 66 of a 90-demonstration run) |
| first reached 0.8 | 4032 steps (= epoch 96 of a 90-demonstration run) |
| first reached 0.9 | 4452 steps (= epoch 106 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.287 / 0.0028566 |
| validation loss, first / lowest / last | 0.23009 / 0.0082871 / 0.012552 |
| action error of the sampling diagnostic, last | 462.31 |
| largest gradient norm | 10.135 |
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
| started | 2026-11-18 20:39:40 UTC |
| ended | 2026-11-18 22:37:34 UTC |
| wall-clock time (hours) | 1.965 |
| of which training steps | 0.3672 |
| of which rollouts | 1.4554 |
| of which validation | 0.10308 |
| of which sampling diagnostic | 0.039295 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010071 |
| steps per second while training | 6.3862 |
| seconds per rollout | 127.79 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_cl_d90_s42 |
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
| first 10 training losses | 0.35025 0.33407 0.36904 0.36382 0.35851 0.3263 0.35236 0.34162 0.35246 0.33575 |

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
- [c_lossprobe.md](c_lossprobe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11226 | 0.10753 |
| 252 | 5 | 0.15547 | 0.12323 |
| 462 | 10 | 0.26272 | 0.30038 |
| 672 | 15 | 0.27931 | 0.26076 |
| 882 | 20 | 0.28568 | 0.22496 |
| 1092 | 25 | 0.33036 | 0.37314 |
| 1302 | 30 | 0.3286 | 0.24711 |
| 1512 | 35 | 0.27651 | 0.51576 |
| 1722 | 40 | 0.28146 | 0.27046 |
| 1932 | 45 | 0.35239 | 0.41004 |
| 2142 | 50 | 0.31537 | 0.46019 |
| 2352 | 55 | 0.37751 | 0.39191 |
| 2562 | 60 | 0.39381 | 0.46718 |
| 2772 | 65 | 0.52792 | 0.60992 |
| 2982 | 70 | 0.55624 | 0.40867 |
| 3192 | 75 | 0.59445 | 0.68742 |
| 3402 | 80 | 0.63387 | 0.73674 |
| 3612 | 85 | 0.7254 | 0.67521 |
| 3822 | 90 | 0.74077 | 0.88564 |
| 4032 | 95 | 0.82011 | 0.95287 |
| 4242 | 100 | 0.81998 | 0.73746 |
| 4452 | 105 | 0.90069 | 0.8276 |
| 4662 | 110 | 0.87013 | 0.89585 |
| 4872 | 115 | 0.87829 | 0.96073 |
| 5082 | 120 | 0.89725 | 0.98162 |
| 5292 | 125 | 0.93142 | 0.93063 |
| 5502 | 130 | 0.9052 | 0.96939 |
| 5712 | 135 | 0.89033 | 0.98262 |
| 5922 | 140 | 0.92354 | 0.98662 |
| 6132 | 145 | 0.95353 | 0.96718 |
| 6342 | 150 | 0.93171 | 0.99973 |
| 6552 | 155 | 0.92253 | 0.9967 |
| 6762 | 160 | 0.92573 | 0.97936 |
| 6972 | 165 | 0.92125 | 0.98845 |
| 7182 | 170 | 0.90591 | 0.99274 |
| 7392 | 175 | 0.91655 | 0.9877 |
| 7602 | 180 | 0.92732 | 0.98663 |
| 7812 | 185 | 0.91153 | 0.9833 |
| 8022 | 190 | 0.90447 | 0.99326 |
| 8232 | 195 | 0.90796 | 0.99567 |
| 8442 | 200 | 0.95256 | 0.98324 |

</details>
