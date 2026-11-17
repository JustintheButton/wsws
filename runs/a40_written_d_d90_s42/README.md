# a40_written_d_d90_s42

State: **running**. Record made 2026-11-17 13:01:40 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_d_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | d_oneshot.md |
| reply file sha256 | a408f3ca90252a1574d5545b4a105c932a1d3227bc99ca8d67c7690378af2cef |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 324 / 324 / 181268 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 62797 / 210000 |
| epochs done / planned | 1496 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10193 (after 42 steps) |
| best score | 0.97202 (after 16842 steps) |
| mean of the last 10 evaluations | 0.9236 |
| lowest of the last 10 evaluations | 0.87827 |
| last evaluation | 0.92 (after 60942 steps) |
| score from training start positions, last evaluation | 0.8345 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 30 |
| training loss, first epoch / last epoch | 0.23482 / 0.00098892 |
| validation loss, first / lowest / last | 0.22045 / 0.0086466 / 0.023649 |
| action error of the sampling diagnostic, last | 24.568 |
| largest gradient norm | 10.395 |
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
| started | 2026-11-17 06:11:51 UTC |
| log last written | 2026-11-17 13:01:40 UTC |
| wall-clock time (hours) | 6.8303 |
| of which training steps | 3.9835 |
| of which rollouts | 1.1716 |
| of which validation | 1.215 |
| of which sampling diagnostic | 0.43522 |
| of which checkpoints | 0.023011 |
| in no phase (start-up, pauses, restarts) | 0.0019909 |
| steps per second while training | 4.3784 |
| seconds per rollout | 140.59 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_d_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_d_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| validation passes (spacings that differ) | 1495 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 7.9724e-05 |
| log rows (one per step) | 62797 |
| first 10 training losses | 0.2425 0.22278 0.26099 0.25958 0.25031 0.21655 0.25118 0.24871 0.26619 0.24524 |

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
- [d_oneshot.md](d_oneshot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10193 | 0.10992 |
| 2142 | 50 | 0.38208 | 0.29068 |
| 4242 | 100 | 0.91208 | 0.9591 |
| 6342 | 150 | 0.91566 | 0.99412 |
| 8442 | 200 | 0.90271 | 0.99002 |
| 10542 | 250 | 0.93785 | 0.99346 |
| 12642 | 300 | 0.9153 | 0.8259 |
| 14742 | 350 | 0.93574 | 0.83362 |
| 16842 | 400 | 0.97202 | 0.82218 |
| 18942 | 450 | 0.93416 | 1 |
| 21042 | 500 | 0.93404 | 0.83312 |
| 23142 | 550 | 0.95256 | 0.82898 |
| 25242 | 600 | 0.93671 | 0.83556 |
| 27342 | 650 | 0.95589 | 0.83097 |
| 29442 | 700 | 0.91737 | 0.83171 |
| 31542 | 750 | 0.91714 | 0.83447 |
| 33642 | 800 | 0.89306 | 0.82824 |
| 35742 | 850 | 0.93902 | 0.83428 |
| 37842 | 900 | 0.93974 | 0.8332 |
| 39942 | 950 | 0.93089 | 0.83403 |
| 42042 | 1000 | 0.91843 | 0.83597 |
| 44142 | 1050 | 0.93676 | 0.8321 |
| 46242 | 1100 | 0.93068 | 0.8345 |
| 48342 | 1150 | 0.95261 | 0.83154 |
| 50442 | 1200 | 0.87827 | 0.82642 |
| 52542 | 1250 | 0.92613 | 0.83206 |
| 54642 | 1300 | 0.93784 | 0.83346 |
| 56742 | 1350 | 0.91737 | 0.8325 |
| 58842 | 1400 | 0.91792 | 0.83217 |
| 60942 | 1450 | 0.92 | 0.8345 |

</details>
