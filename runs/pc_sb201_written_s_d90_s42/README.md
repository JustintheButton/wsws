# pc_sb201_written_s_d90_s42

State: **completed**. Record made 2026-11-19 22:10:40 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_s_d90_s42

## What was run

|  |  |
|---|---|
| condition | statistics start on zeros (baseline, no language model): built by code/pusht/stats_start.py from the training demonstrations' mean and covariance, every other weight 0 |
| training demonstrations | 90 |
| training seed | 42 |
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
| score at the first evaluation | 0.1126 (after 42 steps) |
| best score | 0.23775 (after 5712 steps) |
| mean of the last 10 evaluations | 0.19018 |
| lowest of the last 10 evaluations | 0.15519 |
| last evaluation | 0.17101 (after 8442 steps) |
| score from training start positions, last evaluation | 0.33161 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.089355 / 0.029326 |
| validation loss, first / lowest / last | 0.091191 / 0.028574 / 0.030144 |
| action error of the sampling diagnostic, last | 11846 |
| largest gradient norm | 1691 |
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
| started | 2026-11-19 19:58:14 UTC |
| ended | 2026-11-19 21:13:34 UTC |
| wall-clock time (hours) | 1.2555 |
| of which training steps | 0.23112 |
| of which rollouts | 0.93745 |
| of which validation | 0.063636 |
| of which sampling diagnostic | 0.023212 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.1232e-05 |
| steps per second while training | 10.146 |
| seconds per rollout | 82.312 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_s_d90_s42 |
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
| first 10 training losses | 0.086686 0.085026 0.095716 0.091565 0.090379 0.075178 0.089175 0.095563 0.098761 0.084623 |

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
- [s_stats_d90.md](s_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1126 | 0.11767 |
| 252 | 5 | 0.12175 | 0.13689 |
| 462 | 10 | 0.096764 | 0.11335 |
| 672 | 15 | 0.12177 | 0.080409 |
| 882 | 20 | 0.12979 | 0.080566 |
| 1092 | 25 | 0.15983 | 0.18162 |
| 1302 | 30 | 0.13433 | 0.20684 |
| 1512 | 35 | 0.14151 | 0.17939 |
| 1722 | 40 | 0.17328 | 0.15585 |
| 1932 | 45 | 0.17805 | 0.091333 |
| 2142 | 50 | 0.16177 | 0.21257 |
| 2352 | 55 | 0.18557 | 0.24886 |
| 2562 | 60 | 0.15673 | 0.1934 |
| 2772 | 65 | 0.20167 | 0.15492 |
| 2982 | 70 | 0.16268 | 0.2699 |
| 3192 | 75 | 0.17823 | 0.24163 |
| 3402 | 80 | 0.17246 | 0.17581 |
| 3612 | 85 | 0.17835 | 0.25585 |
| 3822 | 90 | 0.15711 | 0.13357 |
| 4032 | 95 | 0.18264 | 0.19804 |
| 4242 | 100 | 0.22016 | 0.28765 |
| 4452 | 105 | 0.18047 | 0.16159 |
| 4662 | 110 | 0.22188 | 0.27203 |
| 4872 | 115 | 0.20009 | 0.26507 |
| 5082 | 120 | 0.17856 | 0.19665 |
| 5292 | 125 | 0.14517 | 0.1628 |
| 5502 | 130 | 0.19265 | 0.40595 |
| 5712 | 135 | 0.23775 | 0.32677 |
| 5922 | 140 | 0.17844 | 0.24107 |
| 6132 | 145 | 0.20099 | 0.18707 |
| 6342 | 150 | 0.1958 | 0.14741 |
| 6552 | 155 | 0.2011 | 0.28882 |
| 6762 | 160 | 0.20465 | 0.16834 |
| 6972 | 165 | 0.18824 | 0.31445 |
| 7182 | 170 | 0.18999 | 0.21641 |
| 7392 | 175 | 0.21897 | 0.2476 |
| 7602 | 180 | 0.22433 | 0.3062 |
| 7812 | 185 | 0.15519 | 0.30416 |
| 8022 | 190 | 0.17305 | 0.27944 |
| 8232 | 195 | 0.17526 | 0.3078 |
| 8442 | 200 | 0.17101 | 0.33161 |

</details>
