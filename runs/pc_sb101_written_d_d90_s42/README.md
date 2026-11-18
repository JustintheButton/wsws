# pc_sb101_written_d_d90_s42

State: **completed**. Record made 2026-11-18 10:26:17 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_d_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | d_oneshot.md |
| reply file sha256 | a408f3ca90252a1574d5545b4a105c932a1d3227bc99ca8d67c7690378af2cef |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 324 / 324 / 181268 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10172 (after 42 steps) |
| best score | 0.90832 (after 3612 steps) |
| mean of the last 10 evaluations | 0.78933 |
| lowest of the last 10 evaluations | 0.55191 |
| last evaluation | 0.89944 (after 4242 steps) |
| score from training start positions, last evaluation | 0.97462 |
| first reached 0.5 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.8 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| first reached 0.9 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.23347 / 0.0048072 |
| validation loss, first / lowest / last | 0.21612 / 0.0078519 / 0.0081517 |
| action error of the sampling diagnostic, last | 978.68 |
| largest gradient norm | 8.7981 |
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
| started | 2026-11-18 08:44:47 UTC |
| ended | 2026-11-18 09:42:28 UTC |
| wall-clock time (hours) | 0.96131 |
| of which training steps | 0.18704 |
| of which rollouts | 0.69801 |
| of which validation | 0.05387 |
| of which sampling diagnostic | 0.022335 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.96e-05 |
| steps per second while training | 6.2998 |
| seconds per rollout | 119.66 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_d_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.2425 0.22278 0.26098 0.25954 0.25023 0.21642 0.25101 0.24847 0.2659 0.24487 |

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
- [d_oneshot.md](d_oneshot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10172 | 0.10873 |
| 252 | 5 | 0.13277 | 0.19234 |
| 462 | 10 | 0.25924 | 0.1919 |
| 672 | 15 | 0.32302 | 0.42155 |
| 882 | 20 | 0.38701 | 0.34131 |
| 1092 | 25 | 0.35984 | 0.2583 |
| 1302 | 30 | 0.28261 | 0.40329 |
| 1512 | 35 | 0.28948 | 0.3692 |
| 1722 | 40 | 0.28843 | 0.27426 |
| 1932 | 45 | 0.37498 | 0.32868 |
| 2142 | 50 | 0.42388 | 0.40665 |
| 2352 | 55 | 0.55191 | 0.64575 |
| 2562 | 60 | 0.63418 | 0.71848 |
| 2772 | 65 | 0.63863 | 0.77592 |
| 2982 | 70 | 0.794 | 0.96645 |
| 3192 | 75 | 0.86189 | 0.9558 |
| 3402 | 80 | 0.82413 | 0.92031 |
| 3612 | 85 | 0.90832 | 0.95855 |
| 3822 | 90 | 0.89409 | 0.96724 |
| 4032 | 95 | 0.88673 | 0.9744 |
| 4242 | 100 | 0.89944 | 0.97462 |

</details>
