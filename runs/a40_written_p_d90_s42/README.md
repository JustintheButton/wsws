# a40_written_p_d90_s42

State: **running**. Record made 2026-11-17 13:01:41 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_p_d90_s42

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | p_plain.md |
| reply file sha256 | bc12b55c6a0821b827cc6ad06d784dc8e01c30e2a06667f4d0074afe13afb6fd |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 115 / 461 / 1351 |
| written on top of | zero |
| largest written value | 56568 |
| statements with errors | 0 |
| gradient steps done / planned | 11613 / 210000 |
| epochs done / planned | 277 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.18962 (after 42 steps) |
| best score | 0.18962 (after 42 steps) |
| mean of the last 10 evaluations | 0.12632 |
| lowest of the last 10 evaluations | 0.087562 |
| last evaluation | 0.087562 (after 10542 steps) |
| score from training start positions, last evaluation | 0.1095 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 6 |
| training loss, first epoch / last epoch | 81.53 / 0.82252 |
| validation loss, first / lowest / last | 81.213 / 0.82089 / 0.82206 |
| action error of the sampling diagnostic, last | 24839 |
| largest gradient norm | 2092.2 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40, 46068 MiB, 610.43.02 / NVIDIA A40, 46068 MiB, 610.43.02 |
| note | one A40 shared under MPS by up to 12 training runs, 10 pinned CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-17 11:05:32 UTC |
| log last written | 2026-11-17 13:01:41 UTC |
| wall-clock time (hours) | 1.9357 |
| of which training steps | 1.0426 |
| of which rollouts | 0.44699 |
| of which validation | 0.32001 |
| of which sampling diagnostic | 0.1178 |
| of which checkpoints | 0.0059853 |
| in no phase (start-up, pauses, restarts) | 0.0023317 |
| steps per second while training | 3.0884 |
| seconds per rollout | 268.19 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_p_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_p_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 5000 |
| batch size | 256 |
| evaluation every (epochs) | 50 |
| checkpoint every (epochs) | 50 |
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
| validation passes (spacings that differ) | 276 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 9.9307e-05 |
| log rows (one per step) | 11613 |
| first 10 training losses | 80.769 84.94 82.752 82.589 79.396 86.292 81.552 78.417 78.675 86.605 |

## Overrides on the command line

```
- training.seed=42
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/iris/u/aneeshm/justin/data/pusht_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [p_plain.md](p_plain.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.18962 | 0.21713 |
| 2142 | 50 | 0.14008 | 0.17097 |
| 4242 | 100 | 0.094085 | 0.12981 |
| 6342 | 150 | 0.12764 | 0.20232 |
| 8442 | 200 | 0.11895 | 0.19979 |
| 10542 | 250 | 0.087562 | 0.1095 |

</details>
