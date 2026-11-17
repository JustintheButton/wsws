# a40_random_d90_s46

State: **running**. Record made 2026-11-17 13:01:38 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d90_s46

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 69276 / 210000 |
| epochs done / planned | 1650 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12535 (after 42 steps) |
| best score | 0.93358 (after 52542 steps) |
| mean of the last 10 evaluations | 0.9059 |
| lowest of the last 10 evaluations | 0.85664 |
| last evaluation | 0.89696 (after 67242 steps) |
| score from training start positions, last evaluation | 0.99999 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 10542 steps (= epoch 251 of a 90-demonstration run) |
| evaluations | 33 |
| training loss, first epoch / last epoch | 0.94707 / 0.0011017 |
| validation loss, first / lowest / last | 0.89335 / 0.009422 / 0.025706 |
| action error of the sampling diagnostic, last | 69.836 |
| largest gradient norm | 5.3368 |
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
| started | 2026-11-17 05:49:35 UTC |
| log last written | 2026-11-17 13:01:37 UTC |
| wall-clock time (hours) | 7.2005 |
| of which training steps | 4.2333 |
| of which rollouts | 1.1861 |
| of which validation | 1.295 |
| of which sampling diagnostic | 0.45758 |
| of which checkpoints | 0.025392 |
| in no phase (start-up, pauses, restarts) | 0.0031684 |
| steps per second while training | 4.5445 |
| seconds per rollout | 129.39 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s46 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s46/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| validation passes (spacings that differ) | 1649 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 7.5683e-05 |
| log rows (one per step) | 69276 |
| first 10 training losses | 1.0321 1.0272 1.0317 1.0316 1.0203 1.0128 1.0157 1.0011 0.99794 0.97607 |

## Overrides on the command line

```
- training.seed=46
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
| 42 | 0 | 0.12535 | 0.10103 |
| 2142 | 50 | 0.28648 | 0.42074 |
| 4242 | 100 | 0.67184 | 0.68461 |
| 6342 | 150 | 0.85485 | 0.698 |
| 8442 | 200 | 0.86171 | 0.97367 |
| 10542 | 250 | 0.91535 | 0.97161 |
| 12642 | 300 | 0.84875 | 0.98541 |
| 14742 | 350 | 0.87838 | 0.81513 |
| 16842 | 400 | 0.90658 | 0.83229 |
| 18942 | 450 | 0.89128 | 0.99308 |
| 21042 | 500 | 0.91309 | 0.96549 |
| 23142 | 550 | 0.8634 | 0.82135 |
| 25242 | 600 | 0.86031 | 1 |
| 27342 | 650 | 0.87529 | 0.9228 |
| 29442 | 700 | 0.89153 | 0.92191 |
| 31542 | 750 | 0.85001 | 0.92106 |
| 33642 | 800 | 0.8635 | 0.95501 |
| 35742 | 850 | 0.85732 | 0.82499 |
| 37842 | 900 | 0.89707 | 0.99566 |
| 39942 | 950 | 0.85837 | 0.99481 |
| 42042 | 1000 | 0.89711 | 0.9968 |
| 44142 | 1050 | 0.89452 | 1 |
| 46242 | 1100 | 0.85683 | 0.99635 |
| 48342 | 1150 | 0.85664 | 0.98647 |
| 50442 | 1200 | 0.89634 | 0.99945 |
| 52542 | 1250 | 0.93358 | 0.99977 |
| 54642 | 1300 | 0.90633 | 0.99254 |
| 56742 | 1350 | 0.90748 | 0.99951 |
| 58842 | 1400 | 0.91534 | 0.99871 |
| 60942 | 1450 | 0.9297 | 0.99828 |
| 63042 | 1500 | 0.89839 | 0.99562 |
| 65142 | 1550 | 0.91828 | 1 |
| 67242 | 1600 | 0.89696 | 0.99999 |

</details>
