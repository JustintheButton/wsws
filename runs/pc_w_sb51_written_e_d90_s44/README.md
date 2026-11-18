# pc_w_sb51_written_e_d90_s44

State: **completed**. Record made 2026-11-18 14:26:49 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_e_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | e_d90_s44.md |
| reply file sha256 | d57b6cc402b495a231e2c5b881d7207cf135a3d8349e95d83e734fe17754546c |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 498 / 1170 / 1766581 |
| written on top of | random_init |
| largest written value | 50.361 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.09321 (after 42 steps) |
| best score | 0.8133 (after 2142 steps) |
| mean of the last 10 evaluations | 0.52113 |
| lowest of the last 10 evaluations | 0.22374 |
| last evaluation | 0.8133 (after 2142 steps) |
| score from training start positions, last evaluation | 0.80539 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.049657 / 0.0057583 |
| validation loss, first / lowest / last | 0.04767 / 0.0077356 / 0.0080044 |
| action error of the sampling diagnostic, last | 1766.8 |
| largest gradient norm | 6.8776 |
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
| started | 2026-11-18 13:51:40 UTC |
| ended | 2026-11-18 14:10:55 UTC |
| wall-clock time (hours) | 0.32102 |
| of which training steps | 0.061363 |
| of which rollouts | 0.23642 |
| of which validation | 0.017001 |
| of which sampling diagnostic | 0.0062161 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.2886e-05 |
| steps per second while training | 9.6964 |
| seconds per rollout | 77.373 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_e_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.057712 0.058416 0.050815 0.052703 0.053057 0.051828 0.046658 0.049222 0.054018 0.047511 |

## Overrides on the command line

```
- training.seed=44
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
- [e_d90_s44.md](e_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.09321 | 0.19475 |
| 252 | 5 | 0.22374 | 0.2967 |
| 462 | 10 | 0.2628 | 0.34874 |
| 672 | 15 | 0.35014 | 0.2976 |
| 882 | 20 | 0.34615 | 0.35369 |
| 1092 | 25 | 0.46622 | 0.41755 |
| 1302 | 30 | 0.57514 | 0.59688 |
| 1512 | 35 | 0.65895 | 0.77321 |
| 1722 | 40 | 0.70695 | 0.85902 |
| 1932 | 45 | 0.8079 | 0.8388 |
| 2142 | 50 | 0.8133 | 0.80539 |

</details>
