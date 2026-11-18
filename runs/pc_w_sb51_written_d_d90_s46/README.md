# pc_w_sb51_written_d_d90_s46

State: **completed**. Record made 2026-11-18 12:26:34 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_d_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | d_d90_s46.md |
| reply file sha256 | b897ed1cb502e9d85c5304288a81e7108f478f987324e3629717804f27f08408 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 146 / 146 / 2503006 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10564 (after 42 steps) |
| best score | 0.35232 (after 2142 steps) |
| mean of the last 10 evaluations | 0.25489 |
| lowest of the last 10 evaluations | 0.099605 |
| last evaluation | 0.35232 (after 2142 steps) |
| score from training start positions, last evaluation | 0.44413 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.814 / 0.011543 |
| validation loss, first / lowest / last | 0.80622 / 0.012481 / 0.012857 |
| action error of the sampling diagnostic, last | 2185.9 |
| largest gradient norm | 3.3908 |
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
| started | 2026-11-18 11:10:58 UTC |
| ended | 2026-11-18 11:45:51 UTC |
| wall-clock time (hours) | 0.58116 |
| of which training steps | 0.098945 |
| of which rollouts | 0.44383 |
| of which validation | 0.027601 |
| of which sampling diagnostic | 0.010757 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.582e-05 |
| steps per second while training | 6.0135 |
| seconds per rollout | 145.25 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_d_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 51 |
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
| lr warmup steps | 214 |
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
| validation passes (spacings that differ) | 51 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 213 |
| learning rate at the last step | 0 |
| log rows (one per step) | 2142 |
| first 10 training losses | 0.81891 0.81928 0.82393 0.82377 0.81976 0.81766 0.82245 0.81643 0.81942 0.80279 |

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
- training.num_epochs=51
- training.rollout_every=5
- training.lr_warmup_steps=214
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
- [d_d90_s46.md](d_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10564 | 0.15141 |
| 252 | 5 | 0.099605 | 0.14717 |
| 462 | 10 | 0.12012 | 0.17681 |
| 672 | 15 | 0.22918 | 0.24997 |
| 882 | 20 | 0.23365 | 0.28002 |
| 1092 | 25 | 0.2639 | 0.46917 |
| 1302 | 30 | 0.2932 | 0.24629 |
| 1512 | 35 | 0.28132 | 0.35921 |
| 1722 | 40 | 0.32581 | 0.21894 |
| 1932 | 45 | 0.34976 | 0.30261 |
| 2142 | 50 | 0.35232 | 0.44413 |

</details>
