# pc_w_sb101_written_c_d90_s46

State: **completed**. Record made 2026-11-19 02:38:16 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_c_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | c_d90_s46.md |
| reply file sha256 | 5f144fdccf87b841d2f757dc33ee16b5ca5a8dc732e8956198e714a49fa1cbd6 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 587 / 587 / 859027 |
| written on top of | random_init |
| largest written value | 13 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11125 (after 42 steps) |
| best score | 0.9314 (after 3612 steps) |
| mean of the last 10 evaluations | 0.89135 |
| lowest of the last 10 evaluations | 0.80174 |
| last evaluation | 0.92887 (after 4242 steps) |
| score from training start positions, last evaluation | 0.98731 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.069213 / 0.0038292 |
| validation loss, first / lowest / last | 0.065373 / 0.0083439 / 0.0093629 |
| action error of the sampling diagnostic, last | 592.48 |
| largest gradient norm | 6.2745 |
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
| started | 2026-11-19 01:03:59 UTC |
| ended | 2026-11-19 02:15:19 UTC |
| wall-clock time (hours) | 1.1887 |
| of which training steps | 0.20403 |
| of which rollouts | 0.90703 |
| of which validation | 0.05682 |
| of which sampling diagnostic | 0.020788 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.1531e-05 |
| steps per second while training | 5.7754 |
| seconds per rollout | 155.49 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_c_d90_s46 |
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
| first 10 training losses | 0.059658 0.080961 0.068663 0.061237 0.077364 0.078286 0.067531 0.064666 0.082076 0.075224 |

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
- [c_d90_s46.md](c_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11125 | 0.14344 |
| 252 | 5 | 0.16463 | 0.24278 |
| 462 | 10 | 0.22739 | 0.30384 |
| 672 | 15 | 0.24599 | 0.44117 |
| 882 | 20 | 0.27942 | 0.33276 |
| 1092 | 25 | 0.33368 | 0.51518 |
| 1302 | 30 | 0.33414 | 0.33129 |
| 1512 | 35 | 0.50609 | 0.63651 |
| 1722 | 40 | 0.63957 | 0.65876 |
| 1932 | 45 | 0.73456 | 0.64891 |
| 2142 | 50 | 0.83442 | 0.79085 |
| 2352 | 55 | 0.80174 | 0.87139 |
| 2562 | 60 | 0.86504 | 0.93896 |
| 2772 | 65 | 0.88003 | 0.92314 |
| 2982 | 70 | 0.89924 | 0.98466 |
| 3192 | 75 | 0.91801 | 0.97935 |
| 3402 | 80 | 0.89312 | 0.93927 |
| 3612 | 85 | 0.9314 | 0.98543 |
| 3822 | 90 | 0.87687 | 0.96475 |
| 4032 | 95 | 0.91914 | 0.95175 |
| 4242 | 100 | 0.92887 | 0.98731 |

</details>
