# pc_w_sb101_written_a_d90_s45

State: **completed**. Record made 2026-11-20 03:21:22 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_a_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | a_d90_s45.md |
| reply file sha256 | e9e7417baec415b1bdf94cb5852ab5dd15f66990958409f86015c52115cd3a09 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 539 / 539 / 57092820 |
| written on top of | random_init |
| largest written value | 3 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12687 (after 42 steps) |
| best score | 0.91556 (after 3402 steps) |
| mean of the last 10 evaluations | 0.85263 |
| lowest of the last 10 evaluations | 0.73605 |
| last evaluation | 0.87571 (after 4242 steps) |
| score from training start positions, last evaluation | 0.97682 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| first reached 0.9 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.22233 / 0.004304 |
| validation loss, first / lowest / last | 0.21656 / 0.0076201 / 0.0080025 |
| action error of the sampling diagnostic, last | 1291.8 |
| largest gradient norm | 6.7727 |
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
| started | 2026-11-20 01:53:16 UTC |
| ended | 2026-11-20 02:35:35 UTC |
| wall-clock time (hours) | 0.70521 |
| of which training steps | 0.12792 |
| of which rollouts | 0.5292 |
| of which validation | 0.035161 |
| of which sampling diagnostic | 0.012879 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.8591e-05 |
| steps per second while training | 9.2113 |
| seconds per rollout | 90.72 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_a_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 101 |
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
| lr warmup steps | 424 |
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
| validation passes (spacings that differ) | 101 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 423 |
| learning rate at the last step | 0 |
| log rows (one per step) | 4242 |
| first 10 training losses | 0.23032 0.22555 0.22905 0.22935 0.22801 0.23431 0.22498 0.22285 0.23287 0.22476 |

## Overrides on the command line

```
- training.seed=45
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- training.num_epochs=101
- training.rollout_every=5
- training.lr_warmup_steps=424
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
- [a_d90_s45.md](a_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12687 | 0.13011 |
| 252 | 5 | 0.1442 | 0.23957 |
| 462 | 10 | 0.28932 | 0.24302 |
| 672 | 15 | 0.29149 | 0.48064 |
| 882 | 20 | 0.27911 | 0.37316 |
| 1092 | 25 | 0.32204 | 0.32175 |
| 1302 | 30 | 0.30897 | 0.42822 |
| 1512 | 35 | 0.38999 | 0.53467 |
| 1722 | 40 | 0.4866 | 0.70132 |
| 1932 | 45 | 0.48446 | 0.5631 |
| 2142 | 50 | 0.62742 | 0.80515 |
| 2352 | 55 | 0.73605 | 0.53475 |
| 2562 | 60 | 0.82343 | 0.71946 |
| 2772 | 65 | 0.84057 | 0.9199 |
| 2982 | 70 | 0.85228 | 0.89356 |
| 3192 | 75 | 0.8373 | 0.92272 |
| 3402 | 80 | 0.91556 | 0.97639 |
| 3612 | 85 | 0.88869 | 0.94676 |
| 3822 | 90 | 0.88625 | 0.97319 |
| 4032 | 95 | 0.87041 | 0.94568 |
| 4242 | 100 | 0.87571 | 0.97682 |

</details>
