# pc_w_sb101_written_a_d90_s44

State: **completed**. Record made 2026-11-19 10:59:10 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_a_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | a_d90_s44.md |
| reply file sha256 | 139ccb446bd0b60a7780ebfcaefa87da19b827646f460776f7dc35a802677cf0 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1126 / 1326 / 1531389 |
| written on top of | random_init |
| largest written value | 414.78 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.41685 (after 42 steps) |
| best score | 0.92473 (after 3402 steps) |
| mean of the last 10 evaluations | 0.87697 |
| lowest of the last 10 evaluations | 0.78654 |
| last evaluation | 0.89766 (after 4242 steps) |
| score from training start positions, last evaluation | 0.95318 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.078305 / 0.0037964 |
| validation loss, first / lowest / last | 0.071107 / 0.0079198 / 0.0085785 |
| action error of the sampling diagnostic, last | 860.03 |
| largest gradient norm | 17.511 |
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
| started | 2026-11-19 07:08:27 UTC |
| ended | 2026-11-19 07:53:21 UTC |
| wall-clock time (hours) | 0.74812 |
| of which training steps | 0.15311 |
| of which rollouts | 0.53527 |
| of which validation | 0.043407 |
| of which sampling diagnostic | 0.016286 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.1246e-05 |
| steps per second while training | 7.6962 |
| seconds per rollout | 91.761 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_a_d90_s44 |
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
| first 10 training losses | 0.098766 0.10184 0.08285 0.085667 0.091544 0.089853 0.073073 0.083743 0.093876 0.0715 |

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
- [a_d90_s44.md](a_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.41685 | 0.4756 |
| 252 | 5 | 0.23725 | 0.35642 |
| 462 | 10 | 0.31891 | 0.31564 |
| 672 | 15 | 0.31355 | 0.45972 |
| 882 | 20 | 0.36633 | 0.21973 |
| 1092 | 25 | 0.35283 | 0.41545 |
| 1302 | 30 | 0.44678 | 0.4417 |
| 1512 | 35 | 0.60067 | 0.68337 |
| 1722 | 40 | 0.65645 | 0.61104 |
| 1932 | 45 | 0.70568 | 0.69271 |
| 2142 | 50 | 0.83793 | 0.87965 |
| 2352 | 55 | 0.78654 | 0.92489 |
| 2562 | 60 | 0.82196 | 0.93045 |
| 2772 | 65 | 0.8699 | 0.95025 |
| 2982 | 70 | 0.87656 | 0.80643 |
| 3192 | 75 | 0.89479 | 0.94723 |
| 3402 | 80 | 0.92473 | 0.95614 |
| 3612 | 85 | 0.90095 | 0.90722 |
| 3822 | 90 | 0.90342 | 0.96795 |
| 4032 | 95 | 0.89318 | 0.96559 |
| 4242 | 100 | 0.89766 | 0.95318 |

</details>
