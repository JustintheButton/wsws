# pc_sb201_written_sr_d90_s42

State: **completed**. Record made 2026-11-20 08:22:10 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_sr_d90_s42

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 42 |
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
| score at the first evaluation | 0.11082 (after 42 steps) |
| best score | 0.95124 (after 5922 steps) |
| mean of the last 10 evaluations | 0.92338 |
| lowest of the last 10 evaluations | 0.90737 |
| last evaluation | 0.94137 (after 8442 steps) |
| score from training start positions, last evaluation | 0.98915 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.089061 / 0.0026459 |
| validation loss, first / lowest / last | 0.087223 / 0.0080679 / 0.01109 |
| action error of the sampling diagnostic, last | 399.47 |
| largest gradient norm | 1436.7 |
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
| started | 2026-11-20 05:46:04 UTC |
| ended | 2026-11-20 07:25:11 UTC |
| wall-clock time (hours) | 1.652 |
| of which training steps | 0.30836 |
| of which rollouts | 1.2284 |
| of which validation | 0.08512 |
| of which sampling diagnostic | 0.03005 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00011755 |
| steps per second while training | 7.6048 |
| seconds per rollout | 107.86 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_sr_d90_s42 |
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
| first 10 training losses | 0.086686 0.085029 0.096207 0.091899 0.091504 0.07603 0.089802 0.096371 0.0998 0.085723 |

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
- [sr_stats_d90.md](sr_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11082 | 0.11431 |
| 252 | 5 | 0.14652 | 0.19078 |
| 462 | 10 | 0.19709 | 0.42657 |
| 672 | 15 | 0.31108 | 0.36238 |
| 882 | 20 | 0.30507 | 0.32013 |
| 1092 | 25 | 0.38982 | 0.34433 |
| 1302 | 30 | 0.4444 | 0.79409 |
| 1512 | 35 | 0.61259 | 0.72636 |
| 1722 | 40 | 0.70819 | 0.59432 |
| 1932 | 45 | 0.75365 | 0.91156 |
| 2142 | 50 | 0.8142 | 0.8083 |
| 2352 | 55 | 0.84972 | 0.83012 |
| 2562 | 60 | 0.84246 | 0.89331 |
| 2772 | 65 | 0.86514 | 0.92293 |
| 2982 | 70 | 0.92612 | 0.87754 |
| 3192 | 75 | 0.93321 | 0.97043 |
| 3402 | 80 | 0.90532 | 0.83008 |
| 3612 | 85 | 0.86931 | 0.91263 |
| 3822 | 90 | 0.94008 | 0.98382 |
| 4032 | 95 | 0.88541 | 0.8761 |
| 4242 | 100 | 0.88352 | 0.8258 |
| 4452 | 105 | 0.89902 | 0.8663 |
| 4662 | 110 | 0.9317 | 0.93092 |
| 4872 | 115 | 0.93138 | 0.98449 |
| 5082 | 120 | 0.89504 | 0.99234 |
| 5292 | 125 | 0.92041 | 0.98395 |
| 5502 | 130 | 0.92726 | 0.99834 |
| 5712 | 135 | 0.91604 | 0.98853 |
| 5922 | 140 | 0.95124 | 0.98887 |
| 6132 | 145 | 0.91179 | 0.9138 |
| 6342 | 150 | 0.93443 | 0.99734 |
| 6552 | 155 | 0.90971 | 0.86613 |
| 6762 | 160 | 0.90737 | 0.84903 |
| 6972 | 165 | 0.92024 | 0.96859 |
| 7182 | 170 | 0.92684 | 0.97897 |
| 7392 | 175 | 0.91615 | 0.84423 |
| 7602 | 180 | 0.93199 | 0.83044 |
| 7812 | 185 | 0.92789 | 0.99295 |
| 8022 | 190 | 0.92744 | 0.84245 |
| 8232 | 195 | 0.92475 | 0.98715 |
| 8442 | 200 | 0.94137 | 0.98915 |

</details>
