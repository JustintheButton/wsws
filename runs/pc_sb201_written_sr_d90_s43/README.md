# pc_sb201_written_sr_d90_s43

State: **completed**. Record made 2026-11-20 08:22:10 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_sr_d90_s43

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | sr_stats_d90.md |
| reply file sha256 | 097a567f58e2499e1a23953d4bcfe35865c52cc16bf73b64f0356328b1867bd1 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 804 / 2523 / 475135 |
| written on top of | random_init |
| largest written value | 1928.8 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.092719 (after 42 steps) |
| best score | 0.94651 (after 5712 steps) |
| mean of the last 10 evaluations | 0.90474 |
| lowest of the last 10 evaluations | 0.87577 |
| last evaluation | 0.89648 (after 8442 steps) |
| score from training start positions, last evaluation | 0.9949 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.9 | 2772 steps (= epoch 66 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.088092 / 0.0025502 |
| validation loss, first / lowest / last | 0.085238 / 0.0079848 / 0.010873 |
| action error of the sampling diagnostic, last | 346.94 |
| largest gradient norm | 1405.6 |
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
| started | 2026-11-20 06:02:14 UTC |
| ended | 2026-11-20 07:35:02 UTC |
| wall-clock time (hours) | 1.5466 |
| of which training steps | 0.28885 |
| of which rollouts | 1.1504 |
| of which validation | 0.078922 |
| of which sampling diagnostic | 0.028313 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00011075 |
| steps per second while training | 8.1185 |
| seconds per rollout | 101.02 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_sr_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.075704 0.079458 0.085932 0.086236 0.085365 0.093084 0.099683 0.10168 0.084197 0.092446 |

## Overrides on the command line

```
- training.seed=43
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
- [sr_stats_d90.md](sr_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.092719 | 0.13114 |
| 252 | 5 | 0.13521 | 0.27649 |
| 462 | 10 | 0.21325 | 0.46206 |
| 672 | 15 | 0.30217 | 0.13494 |
| 882 | 20 | 0.39385 | 0.46429 |
| 1092 | 25 | 0.36565 | 0.35147 |
| 1302 | 30 | 0.50217 | 0.42088 |
| 1512 | 35 | 0.65377 | 0.70088 |
| 1722 | 40 | 0.75751 | 0.82638 |
| 1932 | 45 | 0.83288 | 0.76913 |
| 2142 | 50 | 0.81986 | 0.81018 |
| 2352 | 55 | 0.89665 | 0.85153 |
| 2562 | 60 | 0.89195 | 0.92436 |
| 2772 | 65 | 0.91861 | 0.94328 |
| 2982 | 70 | 0.90756 | 0.87391 |
| 3192 | 75 | 0.90322 | 0.93661 |
| 3402 | 80 | 0.92457 | 0.7993 |
| 3612 | 85 | 0.87731 | 0.97701 |
| 3822 | 90 | 0.8941 | 0.70575 |
| 4032 | 95 | 0.92239 | 0.95788 |
| 4242 | 100 | 0.93566 | 0.95463 |
| 4452 | 105 | 0.92064 | 0.93717 |
| 4662 | 110 | 0.94476 | 0.99803 |
| 4872 | 115 | 0.91133 | 0.9802 |
| 5082 | 120 | 0.94558 | 0.98755 |
| 5292 | 125 | 0.93494 | 0.99373 |
| 5502 | 130 | 0.89259 | 0.88243 |
| 5712 | 135 | 0.94651 | 0.99217 |
| 5922 | 140 | 0.90541 | 0.99079 |
| 6132 | 145 | 0.93007 | 0.99263 |
| 6342 | 150 | 0.9303 | 0.98599 |
| 6552 | 155 | 0.87577 | 0.99572 |
| 6762 | 160 | 0.94041 | 0.9956 |
| 6972 | 165 | 0.90266 | 1 |
| 7182 | 170 | 0.90405 | 0.97245 |
| 7392 | 175 | 0.89181 | 0.99243 |
| 7602 | 180 | 0.92605 | 0.98134 |
| 7812 | 185 | 0.89978 | 0.99737 |
| 8022 | 190 | 0.91847 | 0.98896 |
| 8232 | 195 | 0.89192 | 0.99458 |
| 8442 | 200 | 0.89648 | 0.9949 |

</details>
