# pc_w_sb101_written_cl_d90_s43

State: **completed**. Record made 2026-11-19 12:59:26 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_cl_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | cl_d90_s43.md |
| reply file sha256 | 189b254171f9d0e7a927b7ea79f5d8a1f75f029a23e091923dc931af77be1447 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 694 / 694 / 2554042 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11416 (after 42 steps) |
| best score | 0.94515 (after 4032 steps) |
| mean of the last 10 evaluations | 0.89314 |
| lowest of the last 10 evaluations | 0.86527 |
| last evaluation | 0.88689 (after 4242 steps) |
| score from training start positions, last evaluation | 0.99848 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.074693 / 0.0040233 |
| validation loss, first / lowest / last | 0.070959 / 0.0084395 / 0.010148 |
| action error of the sampling diagnostic, last | 637.52 |
| largest gradient norm | 8.1042 |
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
| started | 2026-11-19 07:53:31 UTC |
| ended | 2026-11-19 12:06:09 UTC |
| wall-clock time (hours) | 4.2107 |
| of which training steps | 0.22508 |
| of which rollouts | 3.9005 |
| of which validation | 0.063134 |
| of which sampling diagnostic | 0.021904 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.3935e-05 |
| steps per second while training | 5.2352 |
| seconds per rollout | 668.66 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_cl_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.051607 0.059169 0.082442 0.070766 0.075044 0.080563 0.08688 0.087195 0.06702 0.078455 |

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
- [cl_d90_s43.md](cl_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11416 | 0.20286 |
| 252 | 5 | 0.16533 | 0.17647 |
| 462 | 10 | 0.23952 | 0.38316 |
| 672 | 15 | 0.28481 | 0.34514 |
| 882 | 20 | 0.34339 | 0.39314 |
| 1092 | 25 | 0.39401 | 0.45958 |
| 1302 | 30 | 0.48386 | 0.48814 |
| 1512 | 35 | 0.58381 | 0.75564 |
| 1722 | 40 | 0.73752 | 0.92478 |
| 1932 | 45 | 0.77637 | 0.75015 |
| 2142 | 50 | 0.85463 | 0.90206 |
| 2352 | 55 | 0.86527 | 0.85072 |
| 2562 | 60 | 0.86766 | 0.96281 |
| 2772 | 65 | 0.87739 | 0.96785 |
| 2982 | 70 | 0.89849 | 0.93798 |
| 3192 | 75 | 0.90707 | 0.97731 |
| 3402 | 80 | 0.89708 | 0.97106 |
| 3612 | 85 | 0.87152 | 0.97894 |
| 3822 | 90 | 0.91491 | 0.97563 |
| 4032 | 95 | 0.94515 | 0.94693 |
| 4242 | 100 | 0.88689 | 0.99848 |

</details>
