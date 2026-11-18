# pc_sb51_random_d90_s42

State: **completed**. Record made 2026-11-18 05:25:44 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb51_random_d90_s42

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10562 (after 42 steps) |
| best score | 0.25387 (after 1092 steps) |
| mean of the last 10 evaluations | 0.2119 |
| lowest of the last 10 evaluations | 0.13589 |
| last evaluation | 0.22731 (after 2142 steps) |
| score from training start positions, last evaluation | 0.29611 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.93595 / 0.014941 |
| validation loss, first / lowest / last | 0.88879 / 0.014942 / 0.015368 |
| action error of the sampling diagnostic, last | 3189.8 |
| largest gradient norm | 4.2148 |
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
| started | 2026-11-18 04:32:02 UTC |
| ended | 2026-11-18 05:06:37 UTC |
| wall-clock time (hours) | 0.57644 |
| of which training steps | 0.10286 |
| of which rollouts | 0.43483 |
| of which validation | 0.028205 |
| of which sampling diagnostic | 0.010521 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.4653e-05 |
| steps per second while training | 5.7847 |
| seconds per rollout | 142.31 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb51_random_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 1.0517 1.0478 1.0488 1.0524 1.0406 1.0255 1.0104 0.99612 0.98247 0.96407 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10562 | 0.095887 |
| 252 | 5 | 0.13589 | 0.081296 |
| 462 | 10 | 0.17282 | 0.12213 |
| 672 | 15 | 0.16607 | 0.23171 |
| 882 | 20 | 0.22385 | 0.20998 |
| 1092 | 25 | 0.25387 | 0.32197 |
| 1302 | 30 | 0.19967 | 0.3178 |
| 1512 | 35 | 0.24074 | 0.30043 |
| 1722 | 40 | 0.25357 | 0.43391 |
| 1932 | 45 | 0.24522 | 0.2666 |
| 2142 | 50 | 0.22731 | 0.29611 |

</details>
