# pc_w_sb51_written_cl_d90_s43

State: **completed**. Record made 2026-11-19 05:38:41 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_cl_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | cl_d90_s43.md |
| reply file sha256 | 189b254171f9d0e7a927b7ea79f5d8a1f75f029a23e091923dc931af77be1447 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 694 / 694 / 2554042 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12561 (after 42 steps) |
| best score | 0.8842 (after 2142 steps) |
| mean of the last 10 evaluations | 0.52206 |
| lowest of the last 10 evaluations | 0.15113 |
| last evaluation | 0.8842 (after 2142 steps) |
| score from training start positions, last evaluation | 0.95404 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.073346 / 0.0059541 |
| validation loss, first / lowest / last | 0.067128 / 0.0084609 / 0.0085736 |
| action error of the sampling diagnostic, last | 1540.2 |
| largest gradient norm | 8.1572 |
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
| started | 2026-11-19 04:49:48 UTC |
| ended | 2026-11-19 05:12:57 UTC |
| wall-clock time (hours) | 0.3859 |
| of which training steps | 0.071294 |
| of which rollouts | 0.28781 |
| of which validation | 0.019354 |
| of which sampling diagnostic | 0.0074165 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.4183e-05 |
| steps per second while training | 8.3457 |
| seconds per rollout | 94.191 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_cl_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 51 |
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
| lr warmup steps | 214 |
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
| validation passes (spacings that differ) | 51 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 213 |
| learning rate at the last step | 0 |
| log rows (one per step) | 2142 |
| first 10 training losses | 0.051607 0.059169 0.082257 0.070479 0.074744 0.081124 0.087613 0.086919 0.066428 0.079759 |

## Overrides on the command line

```
- training.seed=43
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- training.num_epochs=51
- training.rollout_every=5
- training.lr_warmup_steps=214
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
- [cl_d90_s43.md](cl_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12561 | 0.20668 |
| 252 | 5 | 0.15113 | 0.16684 |
| 462 | 10 | 0.24567 | 0.32895 |
| 672 | 15 | 0.27726 | 0.32979 |
| 882 | 20 | 0.38698 | 0.41372 |
| 1092 | 25 | 0.44154 | 0.36057 |
| 1302 | 30 | 0.54475 | 0.59923 |
| 1512 | 35 | 0.72012 | 0.72324 |
| 1722 | 40 | 0.75582 | 0.76706 |
| 1932 | 45 | 0.81309 | 0.88792 |
| 2142 | 50 | 0.8842 | 0.95404 |

</details>
