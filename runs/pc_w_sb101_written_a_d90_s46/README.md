# pc_w_sb101_written_a_d90_s46

State: **completed**. Record made 2026-11-19 23:10:49 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_a_d90_s46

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1297 (after 42 steps) |
| best score | 0.93267 (after 4242 steps) |
| mean of the last 10 evaluations | 0.88206 |
| lowest of the last 10 evaluations | 0.78873 |
| last evaluation | 0.93267 (after 4242 steps) |
| score from training start positions, last evaluation | 0.97138 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | 2772 steps (= epoch 66 of a 90-demonstration run) |
| first reached 0.9 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.040942 / 0.0036875 |
| validation loss, first / lowest / last | 0.037912 / 0.0068505 / 0.0069318 |
| action error of the sampling diagnostic, last | 521.77 |
| largest gradient norm | 21.098 |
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
| started | 2026-11-19 21:40:23 UTC |
| ended | 2026-11-19 22:41:54 UTC |
| wall-clock time (hours) | 1.0253 |
| of which training steps | 0.176 |
| of which rollouts | 0.77819 |
| of which validation | 0.050477 |
| of which sampling diagnostic | 0.02053 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.3037e-05 |
| steps per second while training | 6.6949 |
| seconds per rollout | 133.4 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_a_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.034659 0.042655 0.039885 0.039123 0.045548 0.044121 0.041701 0.036097 0.043473 0.04262 |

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
- [a_d90_s46.md](a_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1297 | 0.15978 |
| 252 | 5 | 0.2177 | 0.24361 |
| 462 | 10 | 0.21549 | 0.39354 |
| 672 | 15 | 0.24781 | 0.41906 |
| 882 | 20 | 0.20931 | 0.33103 |
| 1092 | 25 | 0.26992 | 0.44971 |
| 1302 | 30 | 0.36758 | 0.29749 |
| 1512 | 35 | 0.45509 | 0.48148 |
| 1722 | 40 | 0.55092 | 0.78222 |
| 1932 | 45 | 0.6112 | 0.68113 |
| 2142 | 50 | 0.68629 | 0.85014 |
| 2352 | 55 | 0.79739 | 0.93729 |
| 2562 | 60 | 0.78873 | 0.91172 |
| 2772 | 65 | 0.8617 | 0.89949 |
| 2982 | 70 | 0.88263 | 0.85801 |
| 3192 | 75 | 0.92168 | 0.93221 |
| 3402 | 80 | 0.92522 | 0.98466 |
| 3612 | 85 | 0.88203 | 0.95975 |
| 3822 | 90 | 0.91392 | 0.95243 |
| 4032 | 95 | 0.91462 | 0.94713 |
| 4242 | 100 | 0.93267 | 0.97138 |

</details>
