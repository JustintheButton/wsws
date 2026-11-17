# a40_written_b_d90_s42

State: **running**. Record made 2026-11-17 13:01:39 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_b_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | b_checkpoints.md |
| reply file sha256 | e5237ea0df45ded375938a1bf557d107a3a090f448d62f8328a89255f18f7817 |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 676 / 1809 / 1800262 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 49415 / 210000 |
| epochs done / planned | 1177 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12347 (after 42 steps) |
| best score | 0.94049 (after 27342 steps) |
| mean of the last 10 evaluations | 0.9275 |
| lowest of the last 10 evaluations | 0.91497 |
| last evaluation | 0.91878 (after 48342 steps) |
| score from training start positions, last evaluation | 0.99494 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 10542 steps (= epoch 251 of a 90-demonstration run) |
| evaluations | 24 |
| training loss, first epoch / last epoch | 0.040299 / 0.0010816 |
| validation loss, first / lowest / last | 0.039728 / 0.0086739 / 0.018801 |
| action error of the sampling diagnostic, last | 26.543 |
| largest gradient norm | 8.7417 |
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
| started | 2026-11-17 07:15:11 UTC |
| log last written | 2026-11-17 13:01:39 UTC |
| wall-clock time (hours) | 5.7743 |
| of which training steps | 3.1555 |
| of which rollouts | 1.282 |
| of which validation | 0.9661 |
| of which sampling diagnostic | 0.3498 |
| of which checkpoints | 0.017652 |
| in no phase (start-up, pauses, restarts) | 0.0032841 |
| steps per second while training | 4.348 |
| seconds per rollout | 192.3 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_b_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_b_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| validation passes (spacings that differ) | 1176 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 8.7141e-05 |
| log rows (one per step) | 49415 |
| first 10 training losses | 0.043593 0.035101 0.044899 0.046215 0.042464 0.032614 0.041196 0.041401 0.049224 0.038067 |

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
- [b_checkpoints.md](b_checkpoints.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12347 | 0.18576 |
| 2142 | 50 | 0.8785 | 0.97123 |
| 4242 | 100 | 0.88581 | 0.96835 |
| 6342 | 150 | 0.8834 | 0.98793 |
| 8442 | 200 | 0.89227 | 0.99875 |
| 10542 | 250 | 0.91245 | 0.99414 |
| 12642 | 300 | 0.91536 | 0.99824 |
| 14742 | 350 | 0.91869 | 0.99329 |
| 16842 | 400 | 0.91849 | 0.99864 |
| 18942 | 450 | 0.91855 | 0.99679 |
| 21042 | 500 | 0.91893 | 0.99794 |
| 23142 | 550 | 0.91539 | 0.99917 |
| 25242 | 600 | 0.92067 | 0.99113 |
| 27342 | 650 | 0.94049 | 1 |
| 29442 | 700 | 0.93384 | 0.99382 |
| 31542 | 750 | 0.91849 | 0.99895 |
| 33642 | 800 | 0.93017 | 0.84992 |
| 35742 | 850 | 0.92006 | 0.9946 |
| 37842 | 900 | 0.91497 | 0.99478 |
| 39942 | 950 | 0.92756 | 0.99962 |
| 42042 | 1000 | 0.93479 | 1 |
| 44142 | 1050 | 0.93685 | 0.99016 |
| 46242 | 1100 | 0.93952 | 0.84636 |
| 48342 | 1150 | 0.91878 | 0.99494 |

</details>
