# a40_random_d90_s45

State: **running**. Record made 2026-11-17 13:01:37 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d90_s45

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 68627 / 210000 |
| epochs done / planned | 1634 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10768 (after 42 steps) |
| best score | 0.93601 (after 60942 steps) |
| mean of the last 10 evaluations | 0.88929 |
| lowest of the last 10 evaluations | 0.86326 |
| last evaluation | 0.88686 (after 67242 steps) |
| score from training start positions, last evaluation | 1 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 8442 steps (= epoch 201 of a 90-demonstration run) |
| evaluations | 33 |
| training loss, first epoch / last epoch | 0.93585 / 0.0010883 |
| validation loss, first / lowest / last | 0.89364 / 0.0094275 / 0.025373 |
| action error of the sampling diagnostic, last | 47.052 |
| largest gradient norm | 5.1005 |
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
| log last written | 2026-11-17 13:01:34 UTC |
| wall-clock time (hours) | 7.199 |
| of which training steps | 4.1666 |
| of which rollouts | 1.2762 |
| of which validation | 1.2704 |
| of which sampling diagnostic | 0.45623 |
| of which checkpoints | 0.024224 |
| in no phase (start-up, pauses, restarts) | 0.0053044 |
| steps per second while training | 4.5724 |
| seconds per rollout | 139.22 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s45 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s45/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| validation passes (spacings that differ) | 1633 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 7.61e-05 |
| log rows (one per step) | 68627 |
| first 10 training losses | 1.0024 1.0004 0.99716 1.0053 0.99334 0.99706 0.98361 0.97204 0.97664 0.97169 |

## Overrides on the command line

```
- training.seed=45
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
| 42 | 0 | 0.10768 | 0.20114 |
| 2142 | 50 | 0.28047 | 0.28507 |
| 4242 | 100 | 0.72365 | 0.75403 |
| 6342 | 150 | 0.89349 | 0.97829 |
| 8442 | 200 | 0.90884 | 0.97865 |
| 10542 | 250 | 0.85037 | 0.98124 |
| 12642 | 300 | 0.86881 | 0.97511 |
| 14742 | 350 | 0.84753 | 0.9907 |
| 16842 | 400 | 0.89292 | 0.99954 |
| 18942 | 450 | 0.85052 | 0.98612 |
| 21042 | 500 | 0.85096 | 0.99431 |
| 23142 | 550 | 0.8483 | 0.99818 |
| 25242 | 600 | 0.86354 | 0.9977 |
| 27342 | 650 | 0.87828 | 1 |
| 29442 | 700 | 0.84426 | 0.99956 |
| 31542 | 750 | 0.85293 | 1 |
| 33642 | 800 | 0.85158 | 0.99725 |
| 35742 | 850 | 0.85682 | 0.99411 |
| 37842 | 900 | 0.8591 | 0.97683 |
| 39942 | 950 | 0.89168 | 0.99185 |
| 42042 | 1000 | 0.88217 | 1 |
| 44142 | 1050 | 0.89562 | 0.99886 |
| 46242 | 1100 | 0.88072 | 0.99501 |
| 48342 | 1150 | 0.87797 | 0.98696 |
| 50442 | 1200 | 0.86859 | 0.99405 |
| 52542 | 1250 | 0.89648 | 1 |
| 54642 | 1300 | 0.86326 | 0.99906 |
| 56742 | 1350 | 0.90241 | 0.99949 |
| 58842 | 1400 | 0.89158 | 0.99868 |
| 60942 | 1450 | 0.93601 | 0.99423 |
| 63042 | 1500 | 0.89269 | 0.9985 |
| 65142 | 1550 | 0.87708 | 0.99737 |
| 67242 | 1600 | 0.88686 | 1 |

</details>
