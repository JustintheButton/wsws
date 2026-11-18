# pc_w_sb101_written_d_d90_s45

State: **completed**. Record made 2026-11-18 23:37:53 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_d_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | d_d90_s45.md |
| reply file sha256 | 7e518e1bc410be10007728d7008a397b08143939aa2e9103e05ae0f1df442605 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 292 / 490 / 203072 |
| written on top of | random_init |
| largest written value | 4 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10174 (after 42 steps) |
| best score | 0.93994 (after 3822 steps) |
| mean of the last 10 evaluations | 0.86746 |
| lowest of the last 10 evaluations | 0.72114 |
| last evaluation | 0.89016 (after 4242 steps) |
| score from training start positions, last evaluation | 0.97964 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2772 steps (= epoch 66 of a 90-demonstration run) |
| first reached 0.9 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.21421 / 0.0043789 |
| validation loss, first / lowest / last | 0.20262 / 0.0080049 / 0.0085985 |
| action error of the sampling diagnostic, last | 1183.3 |
| largest gradient norm | 5.9342 |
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
| started | 2026-11-18 22:20:47 UTC |
| ended | 2026-11-18 23:21:17 UTC |
| wall-clock time (hours) | 1.0082 |
| of which training steps | 0.20339 |
| of which rollouts | 0.73122 |
| of which validation | 0.055145 |
| of which sampling diagnostic | 0.018392 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.0718e-05 |
| steps per second while training | 5.7935 |
| seconds per rollout | 125.35 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_d_d90_s45 |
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
| first 10 training losses | 0.23219 0.22643 0.21369 0.22654 0.2333 0.23614 0.21128 0.21889 0.23701 0.21274 |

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
- [d_d90_s45.md](d_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10174 | 0.12532 |
| 252 | 5 | 0.1108 | 0.16553 |
| 462 | 10 | 0.30124 | 0.3802 |
| 672 | 15 | 0.32 | 0.30732 |
| 882 | 20 | 0.3056 | 0.37441 |
| 1092 | 25 | 0.3197 | 0.54067 |
| 1302 | 30 | 0.3011 | 0.24337 |
| 1512 | 35 | 0.3505 | 0.31748 |
| 1722 | 40 | 0.33225 | 0.40303 |
| 1932 | 45 | 0.37781 | 0.33875 |
| 2142 | 50 | 0.56105 | 0.5078 |
| 2352 | 55 | 0.72114 | 0.89166 |
| 2562 | 60 | 0.79078 | 0.81897 |
| 2772 | 65 | 0.86855 | 0.85761 |
| 2982 | 70 | 0.88767 | 0.80982 |
| 3192 | 75 | 0.86892 | 0.90675 |
| 3402 | 80 | 0.90477 | 0.95956 |
| 3612 | 85 | 0.90407 | 0.91538 |
| 3822 | 90 | 0.93994 | 0.98047 |
| 4032 | 95 | 0.89858 | 0.95532 |
| 4242 | 100 | 0.89016 | 0.97964 |

</details>
