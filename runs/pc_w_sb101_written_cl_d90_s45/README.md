# pc_w_sb101_written_cl_d90_s45

State: **completed**. Record made 2026-11-20 02:21:15 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_cl_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | cl_d90_s45.md |
| reply file sha256 | e3c9c4bbf12fb4389f3176c0c64b4e84e979ee86a1030481d197b5044b8260e2 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 650 / 1779 / 2525827 |
| written on top of | random_init |
| largest written value | 10000 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11753 (after 42 steps) |
| best score | 0.92985 (after 4032 steps) |
| mean of the last 10 evaluations | 0.85593 |
| lowest of the last 10 evaluations | 0.71951 |
| last evaluation | 0.88084 (after 4242 steps) |
| score from training start positions, last evaluation | 0.99104 |
| first reached 0.5 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.8 | 2772 steps (= epoch 66 of a 90-demonstration run) |
| first reached 0.9 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.087758 / 0.0040258 |
| validation loss, first / lowest / last | 0.073493 / 0.007666 / 0.008313 |
| action error of the sampling diagnostic, last | 1160.6 |
| largest gradient norm | 15.027 |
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
| started | 2026-11-20 01:01:40 UTC |
| ended | 2026-11-20 01:52:47 UTC |
| wall-clock time (hours) | 0.85202 |
| of which training steps | 0.15409 |
| of which rollouts | 0.63667 |
| of which validation | 0.043625 |
| of which sampling diagnostic | 0.017596 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.7391e-05 |
| steps per second while training | 7.6471 |
| seconds per rollout | 109.14 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_cl_d90_s45 |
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
| first 10 training losses | 0.10644 0.10135 0.088973 0.094863 0.109 0.11281 0.10216 0.088495 0.1122 0.088629 |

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
- [cl_d90_s45.md](cl_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11753 | 0.26222 |
| 252 | 5 | 0.21622 | 0.24494 |
| 462 | 10 | 0.31604 | 0.36413 |
| 672 | 15 | 0.28669 | 0.24609 |
| 882 | 20 | 0.29197 | 0.25247 |
| 1092 | 25 | 0.28322 | 0.37749 |
| 1302 | 30 | 0.25103 | 0.39821 |
| 1512 | 35 | 0.29006 | 0.32281 |
| 1722 | 40 | 0.34279 | 0.60416 |
| 1932 | 45 | 0.51538 | 0.59363 |
| 2142 | 50 | 0.62732 | 0.70763 |
| 2352 | 55 | 0.71951 | 0.8779 |
| 2562 | 60 | 0.796 | 0.85732 |
| 2772 | 65 | 0.8035 | 0.84095 |
| 2982 | 70 | 0.87128 | 0.96104 |
| 3192 | 75 | 0.87129 | 0.87257 |
| 3402 | 80 | 0.90879 | 0.90285 |
| 3612 | 85 | 0.89592 | 0.93649 |
| 3822 | 90 | 0.88233 | 0.93407 |
| 4032 | 95 | 0.92985 | 0.96677 |
| 4242 | 100 | 0.88084 | 0.99104 |

</details>
