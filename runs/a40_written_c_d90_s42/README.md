# a40_written_c_d90_s42

State: **running**. Record made 2026-11-17 13:01:40 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_c_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | c_probe.md |
| reply file sha256 | 2972199435be51f923dffb2b66e306ae6362391a2da7b9598bc27fd624191974 |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 478 / 486 / 1305553 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 21041 / 210000 |
| epochs done / planned | 501 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1245 (after 42 steps) |
| best score | 0.93808 (after 16842 steps) |
| mean of the last 10 evaluations | 0.82996 |
| lowest of the last 10 evaluations | 0.1245 |
| last evaluation | 0.92675 (after 18942 steps) |
| score from training start positions, last evaluation | 0.99366 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| evaluations | 10 |
| training loss, first epoch / last epoch | 0.091494 / 0.0025624 |
| validation loss, first / lowest / last | 0.086755 / 0.0084113 / 0.016313 |
| action error of the sampling diagnostic, last | 106.75 |
| largest gradient norm | 22.255 |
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
| started | 2026-11-17 09:57:20 UTC |
| log last written | 2026-11-17 13:00:31 UTC |
| wall-clock time (hours) | 3.0531 |
| of which training steps | 1.699 |
| of which rollouts | 0.63904 |
| of which validation | 0.5178 |
| of which sampling diagnostic | 0.1836 |
| of which checkpoints | 0.0088975 |
| in no phase (start-up, pauses, restarts) | 0.0046988 |
| steps per second while training | 3.4333 |
| seconds per rollout | 230.06 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_c_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_c_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| validation passes (spacings that differ) | 500 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 9.7647e-05 |
| log rows (one per step) | 21041 |
| first 10 training losses | 0.095374 0.07026 0.11672 0.11996 0.09696 0.076123 0.097883 0.097197 0.1232 0.087414 |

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
- [c_probe.md](c_probe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1245 | 0.14469 |
| 2142 | 50 | 0.80566 | 0.85349 |
| 4242 | 100 | 0.88844 | 0.983 |
| 6342 | 150 | 0.91743 | 0.94833 |
| 8442 | 200 | 0.91564 | 0.99427 |
| 10542 | 250 | 0.92922 | 0.97771 |
| 12642 | 300 | 0.92053 | 0.98982 |
| 14742 | 350 | 0.93339 | 0.83348 |
| 16842 | 400 | 0.93808 | 0.99639 |
| 18942 | 450 | 0.92675 | 0.99366 |

</details>
