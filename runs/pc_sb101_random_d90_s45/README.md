# pc_sb101_random_d90_s45

State: **completed**. Record made 2026-11-18 16:27:02 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_random_d90_s45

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10063 (after 42 steps) |
| best score | 0.53786 (after 4242 steps) |
| mean of the last 10 evaluations | 0.41948 |
| lowest of the last 10 evaluations | 0.28054 |
| last evaluation | 0.53786 (after 4242 steps) |
| score from training start positions, last evaluation | 0.61364 |
| first reached 0.5 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.93297 / 0.0088975 |
| validation loss, first / lowest / last | 0.89239 / 0.010199 / 0.010489 |
| action error of the sampling diagnostic, last | 2088.8 |
| largest gradient norm | 4.4894 |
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
| started | 2026-11-18 15:06:15 UTC |
| ended | 2026-11-18 15:44:12 UTC |
| wall-clock time (hours) | 0.63267 |
| of which training steps | 0.13438 |
| of which rollouts | 0.45035 |
| of which validation | 0.035836 |
| of which sampling diagnostic | 0.012062 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.5175e-05 |
| steps per second while training | 8.7684 |
| seconds per rollout | 77.202 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_random_d90_s45 |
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
| first 10 training losses | 1.0024 1.0004 0.99699 1.0048 0.99243 0.99554 0.98157 0.96941 0.97322 0.96779 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10063 | 0.17652 |
| 252 | 5 | 0.12047 | 0.15328 |
| 462 | 10 | 0.19156 | 0.23736 |
| 672 | 15 | 0.12987 | 0.2169 |
| 882 | 20 | 0.25138 | 0.39854 |
| 1092 | 25 | 0.27063 | 0.3294 |
| 1302 | 30 | 0.24654 | 0.2667 |
| 1512 | 35 | 0.28189 | 0.30302 |
| 1722 | 40 | 0.25755 | 0.31507 |
| 1932 | 45 | 0.22595 | 0.3736 |
| 2142 | 50 | 0.28845 | 0.24649 |
| 2352 | 55 | 0.28054 | 0.28822 |
| 2562 | 60 | 0.34498 | 0.26371 |
| 2772 | 65 | 0.30869 | 0.36875 |
| 2982 | 70 | 0.37065 | 0.30668 |
| 3192 | 75 | 0.38967 | 0.46291 |
| 3402 | 80 | 0.40887 | 0.54593 |
| 3612 | 85 | 0.52137 | 0.48835 |
| 3822 | 90 | 0.5223 | 0.4252 |
| 4032 | 95 | 0.50985 | 0.50649 |
| 4242 | 100 | 0.53786 | 0.61364 |

</details>
