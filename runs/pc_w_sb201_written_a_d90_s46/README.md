# pc_w_sb201_written_a_d90_s46

State: **completed**. Record made 2026-11-20 03:21:22 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_a_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | a_d90_s46.md |
| reply file sha256 | 892ee754e8d0dffd0de5822a447f439b4a0825afc47aa4b095e6ca6a1c23b93c |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 681 / 753 / 1430147 |
| written on top of | random_init |
| largest written value | 160 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.14013 (after 42 steps) |
| best score | 0.951 (after 7182 steps) |
| mean of the last 10 evaluations | 0.91335 |
| lowest of the last 10 evaluations | 0.88563 |
| last evaluation | 0.92254 (after 8442 steps) |
| score from training start positions, last evaluation | 1 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| first reached 0.9 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.041036 / 0.0020881 |
| validation loss, first / lowest / last | 0.038246 / 0.0074411 / 0.011315 |
| action error of the sampling diagnostic, last | 267.02 |
| largest gradient norm | 16.862 |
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
| started | 2026-11-20 01:00:40 UTC |
| ended | 2026-11-20 02:32:42 UTC |
| wall-clock time (hours) | 1.534 |
| of which training steps | 0.27602 |
| of which rollouts | 1.1526 |
| of which validation | 0.077159 |
| of which sampling diagnostic | 0.028147 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.6923e-05 |
| steps per second while training | 8.4957 |
| seconds per rollout | 101.21 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_a_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 201 |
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
| validation passes (spacings that differ) | 201 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 8442 |
| first 10 training losses | 0.034659 0.042655 0.039891 0.039104 0.045822 0.044214 0.041936 0.036167 0.043416 0.042473 |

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
- training.num_epochs=201
- training.rollout_every=5
- training.lr_warmup_steps=500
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
- [a_d90_s46.md](a_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.14013 | 0.13102 |
| 252 | 5 | 0.20808 | 0.23033 |
| 462 | 10 | 0.19875 | 0.26167 |
| 672 | 15 | 0.28378 | 0.39705 |
| 882 | 20 | 0.25622 | 0.29472 |
| 1092 | 25 | 0.24436 | 0.48911 |
| 1302 | 30 | 0.34619 | 0.3648 |
| 1512 | 35 | 0.45818 | 0.63614 |
| 1722 | 40 | 0.51217 | 0.66531 |
| 1932 | 45 | 0.66085 | 0.75766 |
| 2142 | 50 | 0.77362 | 0.67239 |
| 2352 | 55 | 0.78028 | 0.72071 |
| 2562 | 60 | 0.83247 | 0.92701 |
| 2772 | 65 | 0.84118 | 0.9018 |
| 2982 | 70 | 0.89934 | 0.94579 |
| 3192 | 75 | 0.87288 | 0.94264 |
| 3402 | 80 | 0.94075 | 0.88388 |
| 3612 | 85 | 0.9142 | 0.91051 |
| 3822 | 90 | 0.91606 | 0.96544 |
| 4032 | 95 | 0.92961 | 0.97716 |
| 4242 | 100 | 0.90164 | 0.97281 |
| 4452 | 105 | 0.89416 | 0.98627 |
| 4662 | 110 | 0.92329 | 0.94744 |
| 4872 | 115 | 0.90813 | 0.9901 |
| 5082 | 120 | 0.91297 | 0.96479 |
| 5292 | 125 | 0.92018 | 0.97018 |
| 5502 | 130 | 0.94011 | 0.98466 |
| 5712 | 135 | 0.92056 | 0.98186 |
| 5922 | 140 | 0.89882 | 0.96685 |
| 6132 | 145 | 0.90738 | 0.98103 |
| 6342 | 150 | 0.89379 | 0.99736 |
| 6552 | 155 | 0.89608 | 0.98801 |
| 6762 | 160 | 0.91833 | 0.85941 |
| 6972 | 165 | 0.90233 | 0.98273 |
| 7182 | 170 | 0.951 | 0.98761 |
| 7392 | 175 | 0.91863 | 0.99807 |
| 7602 | 180 | 0.88669 | 0.85274 |
| 7812 | 185 | 0.91595 | 0.9859 |
| 8022 | 190 | 0.88563 | 0.84945 |
| 8232 | 195 | 0.93635 | 0.99999 |
| 8442 | 200 | 0.92254 | 1 |

</details>
