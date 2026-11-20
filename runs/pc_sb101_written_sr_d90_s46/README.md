# pc_sb101_written_sr_d90_s46

State: **completed**. Record made 2026-11-20 07:22:00 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_sr_d90_s46

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 46 |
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
| score at the first evaluation | 0.10771 (after 42 steps) |
| best score | 0.94553 (after 3612 steps) |
| mean of the last 10 evaluations | 0.92186 |
| lowest of the last 10 evaluations | 0.86146 |
| last evaluation | 0.8888 (after 4242 steps) |
| score from training start positions, last evaluation | 0.98903 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.9 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.088256 / 0.0040587 |
| validation loss, first / lowest / last | 0.087253 / 0.0077305 / 0.0079531 |
| action error of the sampling diagnostic, last | 598.27 |
| largest gradient norm | 1508.7 |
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
| started | 2026-11-20 05:35:34 UTC |
| ended | 2026-11-20 06:34:02 UTC |
| wall-clock time (hours) | 0.97442 |
| of which training steps | 0.18294 |
| of which rollouts | 0.7204 |
| of which validation | 0.051222 |
| of which sampling diagnostic | 0.019807 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 6.0435e-05 |
| steps per second while training | 6.4412 |
| seconds per rollout | 123.5 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_sr_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.086557 0.085608 0.090024 0.076996 0.088377 0.090147 0.088285 0.086555 0.088476 0.091065 |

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
| 42 | 0 | 0.10771 | 0.18624 |
| 252 | 5 | 0.1212 | 0.1838 |
| 462 | 10 | 0.21248 | 0.23044 |
| 672 | 15 | 0.27531 | 0.27228 |
| 882 | 20 | 0.28823 | 0.35811 |
| 1092 | 25 | 0.3273 | 0.40805 |
| 1302 | 30 | 0.55026 | 0.45758 |
| 1512 | 35 | 0.70368 | 0.72507 |
| 1722 | 40 | 0.77626 | 0.73466 |
| 1932 | 45 | 0.81853 | 0.70288 |
| 2142 | 50 | 0.83449 | 0.9099 |
| 2352 | 55 | 0.86146 | 0.88933 |
| 2562 | 60 | 0.94038 | 0.93333 |
| 2772 | 65 | 0.93393 | 0.94744 |
| 2982 | 70 | 0.93317 | 0.99583 |
| 3192 | 75 | 0.91653 | 0.95392 |
| 3402 | 80 | 0.93642 | 0.9731 |
| 3612 | 85 | 0.94553 | 0.98581 |
| 3822 | 90 | 0.93419 | 0.98177 |
| 4032 | 95 | 0.92818 | 0.95956 |
| 4242 | 100 | 0.8888 | 0.98903 |

</details>
