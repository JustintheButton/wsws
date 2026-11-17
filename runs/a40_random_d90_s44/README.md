# a40_random_d90_s44

State: **running**. Record made 2026-11-17 13:01:35 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d90_s44

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 44 |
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
| score at the first evaluation | 0.12441 (after 42 steps) |
| best score | 0.93705 (after 50442 steps) |
| mean of the last 10 evaluations | 0.91671 |
| lowest of the last 10 evaluations | 0.87514 |
| last evaluation | 0.89698 (after 67242 steps) |
| score from training start positions, last evaluation | 0.83159 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 12642 steps (= epoch 301 of a 90-demonstration run) |
| evaluations | 33 |
| training loss, first epoch / last epoch | 0.94867 / 0.0011305 |
| validation loss, first / lowest / last | 0.89664 / 0.0095534 / 0.025258 |
| action error of the sampling diagnostic, last | 66.226 |
| largest gradient norm | 4.2771 |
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
| started | 2026-11-17 05:49:34 UTC |
| log last written | 2026-11-17 13:01:33 UTC |
| wall-clock time (hours) | 7.1997 |
| of which training steps | 4.1678 |
| of which rollouts | 1.2726 |
| of which validation | 1.2727 |
| of which sampling diagnostic | 0.45618 |
| of which checkpoints | 0.024979 |
| in no phase (start-up, pauses, restarts) | 0.0054065 |
| steps per second while training | 4.5711 |
| seconds per rollout | 138.83 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 1.0232 1.0324 1.032 1.0346 1.0264 1.0228 1.0171 1.0062 0.99764 0.98723 |

## Overrides on the command line

```
- training.seed=44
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
| 42 | 0 | 0.12441 | 0.11798 |
| 2142 | 50 | 0.30465 | 0.37075 |
| 4242 | 100 | 0.71714 | 0.66902 |
| 6342 | 150 | 0.89209 | 0.93284 |
| 8442 | 200 | 0.89939 | 0.97456 |
| 10542 | 250 | 0.89577 | 0.97796 |
| 12642 | 300 | 0.90703 | 0.98216 |
| 14742 | 350 | 0.91694 | 0.96857 |
| 16842 | 400 | 0.90063 | 0.98875 |
| 18942 | 450 | 0.90313 | 0.82936 |
| 21042 | 500 | 0.89804 | 0.83359 |
| 23142 | 550 | 0.90556 | 0.99044 |
| 25242 | 600 | 0.88488 | 0.99943 |
| 27342 | 650 | 0.89106 | 0.75208 |
| 29442 | 700 | 0.91285 | 0.99615 |
| 31542 | 750 | 0.92641 | 0.92911 |
| 33642 | 800 | 0.89205 | 0.98191 |
| 35742 | 850 | 0.91249 | 0.83827 |
| 37842 | 900 | 0.87795 | 1 |
| 39942 | 950 | 0.93181 | 0.99964 |
| 42042 | 1000 | 0.93148 | 0.92041 |
| 44142 | 1050 | 0.93479 | 0.83422 |
| 46242 | 1100 | 0.88223 | 0.81661 |
| 48342 | 1150 | 0.91555 | 0.8373 |
| 50442 | 1200 | 0.93705 | 1 |
| 52542 | 1250 | 0.91093 | 0.82071 |
| 54642 | 1300 | 0.93401 | 0.9978 |
| 56742 | 1350 | 0.9152 | 0.99169 |
| 58842 | 1400 | 0.93113 | 0.95615 |
| 60942 | 1450 | 0.87514 | 0.96463 |
| 63042 | 1500 | 0.93427 | 0.83417 |
| 65142 | 1550 | 0.91681 | 0.83351 |
| 67242 | 1600 | 0.89698 | 0.83159 |

</details>
