# pc_sb201_written_s_d90_s45

State: **completed**. Record made 2026-11-19 23:10:49 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_s_d90_s45

## What was run

|  |  |
|---|---|
| condition | statistics start on zeros (baseline, no language model): built by code/pusht/stats_start.py from the training demonstrations' mean and covariance, every other weight 0 |
| training demonstrations | 90 |
| training seed | 45 |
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
| score at the first evaluation | 0.089802 (after 42 steps) |
| best score | 0.22734 (after 5922 steps) |
| mean of the last 10 evaluations | 0.20282 |
| lowest of the last 10 evaluations | 0.16991 |
| last evaluation | 0.16991 (after 8442 steps) |
| score from training start positions, last evaluation | 0.26631 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.088811 / 0.030222 |
| validation loss, first / lowest / last | 0.089853 / 0.028513 / 0.029167 |
| action error of the sampling diagnostic, last | 11098 |
| largest gradient norm | 2126.7 |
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
| started | 2026-11-19 21:13:50 UTC |
| ended | 2026-11-19 23:00:55 UTC |
| wall-clock time (hours) | 1.7846 |
| of which training steps | 0.31623 |
| of which rollouts | 1.3479 |
| of which validation | 0.087879 |
| of which sampling diagnostic | 0.032473 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010397 |
| steps per second while training | 7.4156 |
| seconds per rollout | 118.35 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_s_d90_s45 |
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
| first 10 training losses | 0.093835 0.090166 0.088304 0.090241 0.093623 0.096171 0.086152 0.085691 0.098494 0.087389 |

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
- [s_stats_d90.md](s_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.089802 | 0.12853 |
| 252 | 5 | 0.098307 | 0.23293 |
| 462 | 10 | 0.085256 | 0.12004 |
| 672 | 15 | 0.10959 | 0.22189 |
| 882 | 20 | 0.15237 | 0.073737 |
| 1092 | 25 | 0.16327 | 0.18015 |
| 1302 | 30 | 0.14253 | 0.10138 |
| 1512 | 35 | 0.17507 | 0.31238 |
| 1722 | 40 | 0.15452 | 0.22988 |
| 1932 | 45 | 0.16788 | 0.20171 |
| 2142 | 50 | 0.18512 | 0.17954 |
| 2352 | 55 | 0.14716 | 0.21056 |
| 2562 | 60 | 0.17213 | 0.27047 |
| 2772 | 65 | 0.15251 | 0.07806 |
| 2982 | 70 | 0.17389 | 0.15311 |
| 3192 | 75 | 0.15812 | 0.13614 |
| 3402 | 80 | 0.17776 | 0.25285 |
| 3612 | 85 | 0.17302 | 0.16982 |
| 3822 | 90 | 0.18145 | 0.17627 |
| 4032 | 95 | 0.21793 | 0.17799 |
| 4242 | 100 | 0.15978 | 0.23838 |
| 4452 | 105 | 0.16666 | 0.24588 |
| 4662 | 110 | 0.18622 | 0.17621 |
| 4872 | 115 | 0.1822 | 0.29237 |
| 5082 | 120 | 0.21068 | 0.48344 |
| 5292 | 125 | 0.19211 | 0.15051 |
| 5502 | 130 | 0.19967 | 0.17481 |
| 5712 | 135 | 0.20832 | 0.27683 |
| 5922 | 140 | 0.22734 | 0.20001 |
| 6132 | 145 | 0.17075 | 0.35495 |
| 6342 | 150 | 0.15949 | 0.21518 |
| 6552 | 155 | 0.21288 | 0.26066 |
| 6762 | 160 | 0.20557 | 0.23172 |
| 6972 | 165 | 0.21591 | 0.14267 |
| 7182 | 170 | 0.18237 | 0.29338 |
| 7392 | 175 | 0.22339 | 0.20053 |
| 7602 | 180 | 0.19704 | 0.27674 |
| 7812 | 185 | 0.2259 | 0.18712 |
| 8022 | 190 | 0.2155 | 0.28182 |
| 8232 | 195 | 0.17974 | 0.08288 |
| 8442 | 200 | 0.16991 | 0.26631 |

</details>
