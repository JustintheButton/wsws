# pc_sb201_written_s_d90_s46

State: **completed**. Record made 2026-11-20 00:20:58 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_s_d90_s46

## What was run

|  |  |
|---|---|
| condition | statistics start on zeros (baseline, no language model): built by code/pusht/stats_start.py from the training demonstrations' mean and covariance, every other weight 0 |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | s_stats_d90.md |
| reply file sha256 | 1994fa9973be06768bef490c1d2e65c91c7f0a8a1a8f7e5bff1e6810041a7ce8 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 765 / 2484 / 2779 |
| written on top of | zero |
| largest written value | 2e+05 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10412 (after 42 steps) |
| best score | 0.24264 (after 4662 steps) |
| mean of the last 10 evaluations | 0.18057 |
| lowest of the last 10 evaluations | 0.14543 |
| last evaluation | 0.15748 (after 8442 steps) |
| score from training start positions, last evaluation | 0.28946 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.088318 / 0.028926 |
| validation loss, first / lowest / last | 0.08981 / 0.028212 / 0.029508 |
| action error of the sampling diagnostic, last | 10492 |
| largest gradient norm | 2117.1 |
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
| started | 2026-11-19 21:19:51 UTC |
| ended | 2026-11-19 23:11:08 UTC |
| wall-clock time (hours) | 1.8549 |
| of which training steps | 0.33706 |
| of which rollouts | 1.3914 |
| of which validation | 0.092768 |
| of which sampling diagnostic | 0.033606 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010151 |
| steps per second while training | 6.9573 |
| seconds per rollout | 122.17 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_s_d90_s46 |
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
| first 10 training losses | 0.086558 0.085608 0.089299 0.076386 0.087136 0.089183 0.086901 0.085993 0.086969 0.089342 |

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
- [s_stats_d90.md](s_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10412 | 0.1637 |
| 252 | 5 | 0.10326 | 0.12475 |
| 462 | 10 | 0.10907 | 0.12894 |
| 672 | 15 | 0.13593 | 0.16438 |
| 882 | 20 | 0.11765 | 0.11325 |
| 1092 | 25 | 0.10054 | 0.17404 |
| 1302 | 30 | 0.15489 | 0.19649 |
| 1512 | 35 | 0.13571 | 0.216 |
| 1722 | 40 | 0.16669 | 0.18076 |
| 1932 | 45 | 0.1687 | 0.30378 |
| 2142 | 50 | 0.16499 | 0.13261 |
| 2352 | 55 | 0.18691 | 0.11467 |
| 2562 | 60 | 0.20196 | 0.23577 |
| 2772 | 65 | 0.20803 | 0.076216 |
| 2982 | 70 | 0.15027 | 0.16095 |
| 3192 | 75 | 0.1949 | 0.15681 |
| 3402 | 80 | 0.18392 | 0.14254 |
| 3612 | 85 | 0.18238 | 0.2365 |
| 3822 | 90 | 0.13143 | 0.26095 |
| 4032 | 95 | 0.22146 | 0.131 |
| 4242 | 100 | 0.1757 | 0.32462 |
| 4452 | 105 | 0.17729 | 0.28946 |
| 4662 | 110 | 0.24264 | 0.24851 |
| 4872 | 115 | 0.1808 | 0.18228 |
| 5082 | 120 | 0.15722 | 0.14131 |
| 5292 | 125 | 0.2099 | 0.20581 |
| 5502 | 130 | 0.20354 | 0.15639 |
| 5712 | 135 | 0.15054 | 0.21607 |
| 5922 | 140 | 0.18219 | 0.31925 |
| 6132 | 145 | 0.19942 | 0.18114 |
| 6342 | 150 | 0.15201 | 0.15505 |
| 6552 | 155 | 0.18766 | 0.36183 |
| 6762 | 160 | 0.22443 | 0.18842 |
| 6972 | 165 | 0.15195 | 0.11538 |
| 7182 | 170 | 0.17146 | 0.17747 |
| 7392 | 175 | 0.18007 | 0.30548 |
| 7602 | 180 | 0.21255 | 0.22937 |
| 7812 | 185 | 0.2012 | 0.26118 |
| 8022 | 190 | 0.14543 | 0.22791 |
| 8232 | 195 | 0.1735 | 0.1089 |
| 8442 | 200 | 0.15748 | 0.28946 |

</details>
