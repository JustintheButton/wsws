# pc_sb101_random_d90_s46

State: **completed**. Record made 2026-11-18 16:27:02 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_random_d90_s46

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12309 (after 42 steps) |
| best score | 0.56885 (after 4242 steps) |
| mean of the last 10 evaluations | 0.4099 |
| lowest of the last 10 evaluations | 0.28606 |
| last evaluation | 0.56885 (after 4242 steps) |
| score from training start positions, last evaluation | 0.44739 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.94358 / 0.0092944 |
| validation loss, first / lowest / last | 0.89085 / 0.010409 / 0.010412 |
| action error of the sampling diagnostic, last | 1958.1 |
| largest gradient norm | 4.1915 |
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
| started | 2026-11-18 15:08:15 UTC |
| ended | 2026-11-18 15:46:05 UTC |
| wall-clock time (hours) | 0.63061 |
| of which training steps | 0.12383 |
| of which rollouts | 0.45636 |
| of which validation | 0.035398 |
| of which sampling diagnostic | 0.014983 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.5826e-05 |
| steps per second while training | 9.5161 |
| seconds per rollout | 78.233 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_random_d90_s46 |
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
| first 10 training losses | 1.0321 1.0272 1.0315 1.031 1.0191 1.0109 1.0129 0.99737 0.99356 0.97065 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12309 | 0.19116 |
| 252 | 5 | 0.12342 | 0.13834 |
| 462 | 10 | 0.13975 | 0.090518 |
| 672 | 15 | 0.15208 | 0.11498 |
| 882 | 20 | 0.1969 | 0.25902 |
| 1092 | 25 | 0.23899 | 0.34035 |
| 1302 | 30 | 0.27543 | 0.35262 |
| 1512 | 35 | 0.24762 | 0.30505 |
| 1722 | 40 | 0.2506 | 0.23963 |
| 1932 | 45 | 0.26212 | 0.1891 |
| 2142 | 50 | 0.248 | 0.27292 |
| 2352 | 55 | 0.30483 | 0.27515 |
| 2562 | 60 | 0.28606 | 0.43644 |
| 2772 | 65 | 0.3238 | 0.25545 |
| 2982 | 70 | 0.37111 | 0.50624 |
| 3192 | 75 | 0.4269 | 0.36753 |
| 3402 | 80 | 0.44616 | 0.36731 |
| 3612 | 85 | 0.43648 | 0.46242 |
| 3822 | 90 | 0.45439 | 0.54509 |
| 4032 | 95 | 0.48038 | 0.38831 |
| 4242 | 100 | 0.56885 | 0.44739 |

</details>
