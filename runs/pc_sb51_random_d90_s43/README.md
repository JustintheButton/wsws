# pc_sb51_random_d90_s43

State: **completed**. Record made 2026-11-18 06:25:51 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb51_random_d90_s43

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12203 (after 42 steps) |
| best score | 0.29553 (after 882 steps) |
| mean of the last 10 evaluations | 0.22249 |
| lowest of the last 10 evaluations | 0.10426 |
| last evaluation | 0.22414 (after 2142 steps) |
| score from training start positions, last evaluation | 0.34637 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.92271 / 0.014586 |
| validation loss, first / lowest / last | 0.88753 / 0.015119 / 0.015206 |
| action error of the sampling diagnostic, last | 3614.6 |
| largest gradient norm | 3.1009 |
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
| started | 2026-11-18 05:22:04 UTC |
| ended | 2026-11-18 05:41:29 UTC |
| wall-clock time (hours) | 0.32384 |
| of which training steps | 0.060302 |
| of which rollouts | 0.24083 |
| of which validation | 0.016487 |
| of which sampling diagnostic | 0.0062001 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.1781e-05 |
| steps per second while training | 9.867 |
| seconds per rollout | 78.816 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb51_random_d90_s43 |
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
| first 10 training losses | 0.99794 1.0052 1.0023 0.99157 0.98758 0.97754 0.96438 0.95853 0.94671 0.94761 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12203 | 0.12994 |
| 252 | 5 | 0.10426 | 0.17439 |
| 462 | 10 | 0.14111 | 0.2881 |
| 672 | 15 | 0.20964 | 0.22955 |
| 882 | 20 | 0.29553 | 0.32201 |
| 1092 | 25 | 0.27439 | 0.26971 |
| 1302 | 30 | 0.28142 | 0.24388 |
| 1512 | 35 | 0.25249 | 0.25988 |
| 1722 | 40 | 0.23796 | 0.27581 |
| 1932 | 45 | 0.20398 | 0.32031 |
| 2142 | 50 | 0.22414 | 0.34637 |

</details>
