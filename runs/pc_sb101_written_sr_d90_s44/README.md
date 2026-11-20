# pc_sb101_written_sr_d90_s44

State: **completed**. Record made 2026-11-20 06:21:50 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_sr_d90_s44

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | sr_stats_d90.md |
| reply file sha256 | 097a567f58e2499e1a23953d4bcfe35865c52cc16bf73b64f0356328b1867bd1 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 804 / 2523 / 475135 |
| written on top of | random_init |
| largest written value | 1928.8 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10542 (after 42 steps) |
| best score | 0.92234 (after 2982 steps) |
| mean of the last 10 evaluations | 0.88956 |
| lowest of the last 10 evaluations | 0.8448 |
| last evaluation | 0.90428 (after 4242 steps) |
| score from training start positions, last evaluation | 0.95555 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.087553 / 0.0039816 |
| validation loss, first / lowest / last | 0.088137 / 0.0077419 / 0.007865 |
| action error of the sampling diagnostic, last | 787.46 |
| largest gradient norm | 1085.9 |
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
| started | 2026-11-20 04:32:59 UTC |
| ended | 2026-11-20 05:45:48 UTC |
| wall-clock time (hours) | 1.2137 |
| of which training steps | 0.20511 |
| of which rollouts | 0.92898 |
| of which validation | 0.058146 |
| of which sampling diagnostic | 0.021422 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.1692e-05 |
| steps per second while training | 5.745 |
| seconds per rollout | 159.25 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_sr_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 101 |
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
| lr warmup steps | 424 |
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
| validation passes (spacings that differ) | 101 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 423 |
| learning rate at the last step | 0 |
| log rows (one per step) | 4242 |
| first 10 training losses | 0.094373 0.09249 0.084987 0.086347 0.089656 0.089554 0.081847 0.084304 0.084072 0.083446 |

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
- training.num_epochs=101
- training.rollout_every=5
- training.lr_warmup_steps=424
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
| 42 | 0 | 0.10542 | 0.12192 |
| 252 | 5 | 0.13678 | 0.1262 |
| 462 | 10 | 0.23767 | 0.32778 |
| 672 | 15 | 0.3462 | 0.29727 |
| 882 | 20 | 0.34849 | 0.25761 |
| 1092 | 25 | 0.47016 | 0.42516 |
| 1302 | 30 | 0.69455 | 0.59906 |
| 1512 | 35 | 0.70482 | 0.87195 |
| 1722 | 40 | 0.76867 | 0.75745 |
| 1932 | 45 | 0.83584 | 0.89187 |
| 2142 | 50 | 0.83696 | 0.9662 |
| 2352 | 55 | 0.8448 | 0.97522 |
| 2562 | 60 | 0.87364 | 0.95094 |
| 2772 | 65 | 0.86581 | 0.9415 |
| 2982 | 70 | 0.92234 | 0.95614 |
| 3192 | 75 | 0.91291 | 0.98322 |
| 3402 | 80 | 0.89312 | 0.97831 |
| 3612 | 85 | 0.89476 | 0.92943 |
| 3822 | 90 | 0.87619 | 0.9868 |
| 4032 | 95 | 0.90779 | 0.98834 |
| 4242 | 100 | 0.90428 | 0.95555 |

</details>
