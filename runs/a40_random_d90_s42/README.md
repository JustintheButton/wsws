# a40_random_d90_s42

State: **running**. Record made 2026-11-17 13:01:33 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d90_s42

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
| gradient steps done / planned | 69215 / 210000 |
| epochs done / planned | 1648 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11567 (after 42 steps) |
| best score | 0.9325 (after 44142 steps) |
| mean of the last 10 evaluations | 0.89445 |
| lowest of the last 10 evaluations | 0.84834 |
| last evaluation | 0.89631 (after 67242 steps) |
| score from training start positions, last evaluation | 0.89826 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 14742 steps (= epoch 351 of a 90-demonstration run) |
| evaluations | 33 |
| training loss, first epoch / last epoch | 0.95429 / 0.0011369 |
| validation loss, first / lowest / last | 0.89718 / 0.0093419 / 0.02552 |
| action error of the sampling diagnostic, last | 40.635 |
| largest gradient norm | 4.3237 |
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
| started | 2026-11-17 05:49:38 UTC |
| log last written | 2026-11-17 13:01:31 UTC |
| wall-clock time (hours) | 7.198 |
| of which training steps | 4.2454 |
| of which rollouts | 1.1692 |
| of which validation | 1.2944 |
| of which sampling diagnostic | 0.45857 |
| of which checkpoints | 0.025103 |
| in no phase (start-up, pauses, restarts) | 0.0053433 |
| steps per second while training | 4.5261 |
| seconds per rollout | 127.55 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| validation passes (spacings that differ) | 1647 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 7.5723e-05 |
| log rows (one per step) | 69215 |
| first 10 training losses | 1.0517 1.0478 1.0508 1.058 1.0519 1.0439 1.036 1.0295 1.0229 1.0084 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11567 | 0.12011 |
| 2142 | 50 | 0.26815 | 0.30027 |
| 4242 | 100 | 0.72677 | 0.89378 |
| 6342 | 150 | 0.87148 | 0.91438 |
| 8442 | 200 | 0.89098 | 0.97561 |
| 10542 | 250 | 0.87781 | 0.99008 |
| 12642 | 300 | 0.88837 | 0.98563 |
| 14742 | 350 | 0.91064 | 0.99699 |
| 16842 | 400 | 0.88803 | 0.98447 |
| 18942 | 450 | 0.87949 | 0.98951 |
| 21042 | 500 | 0.91337 | 0.99291 |
| 23142 | 550 | 0.87685 | 0.98432 |
| 25242 | 600 | 0.89476 | 0.99991 |
| 27342 | 650 | 0.85707 | 0.99137 |
| 29442 | 700 | 0.88825 | 1 |
| 31542 | 750 | 0.92021 | 0.9911 |
| 33642 | 800 | 0.91864 | 0.99262 |
| 35742 | 850 | 0.89584 | 0.98233 |
| 37842 | 900 | 0.87757 | 0.99824 |
| 39942 | 950 | 0.87508 | 0.90827 |
| 42042 | 1000 | 0.88597 | 0.99819 |
| 44142 | 1050 | 0.9325 | 0.98838 |
| 46242 | 1100 | 0.91729 | 0.97426 |
| 48342 | 1150 | 0.84834 | 0.99585 |
| 50442 | 1200 | 0.89813 | 0.98478 |
| 52542 | 1250 | 0.915 | 0.89986 |
| 54642 | 1300 | 0.8947 | 0.82904 |
| 56742 | 1350 | 0.8567 | 1 |
| 58842 | 1400 | 0.87459 | 0.81599 |
| 60942 | 1450 | 0.92813 | 0.90041 |
| 63042 | 1500 | 0.91497 | 0.89608 |
| 65142 | 1550 | 0.91762 | 1 |
| 67242 | 1600 | 0.89631 | 0.89826 |

</details>
