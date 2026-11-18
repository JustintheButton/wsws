# pc_sb26_written_c_d90_s45

State: **completed**. Record made 2026-11-18 04:25:38 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb26_written_c_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | c_probe.md |
| reply file sha256 | 2972199435be51f923dffb2b66e306ae6362391a2da7b9598bc27fd624191974 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 478 / 486 / 1305553 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 1092 / 1092 |
| epochs done / planned | 26 / 26 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.13195 (after 42 steps) |
| best score | 0.34715 (after 1092 steps) |
| mean of the last 10 evaluations | 0.25704 |
| lowest of the last 10 evaluations | 0.13195 |
| last evaluation | 0.34715 (after 1092 steps) |
| score from training start positions, last evaluation | 0.35922 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 6 |
| training loss, first epoch / last epoch | 0.085859 / 0.010675 |
| validation loss, first / lowest / last | 0.071239 / 0.011427 / 0.011819 |
| action error of the sampling diagnostic, last | 2766.5 |
| largest gradient norm | 20.769 |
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
| started | 2026-11-18 04:07:28 UTC |
| ended | 2026-11-18 04:17:32 UTC |
| wall-clock time (hours) | 0.16797 |
| of which training steps | 0.029288 |
| of which rollouts | 0.12679 |
| of which validation | 0.0082922 |
| of which sampling diagnostic | 0.0035903 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 1.0405e-05 |
| steps per second while training | 10.357 |
| seconds per rollout | 76.074 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb26_written_c_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 26 |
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
| lr warmup steps | 109 |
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
| validation passes (spacings that differ) | 26 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 108 |
| learning rate at the last step | 0 |
| log rows (one per step) | 1092 |
| first 10 training losses | 0.10081 0.09435 0.083376 0.091013 0.1145 0.11835 0.10835 0.087254 0.11158 0.087241 |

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
- training.num_epochs=26
- training.rollout_every=5
- training.lr_warmup_steps=109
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
- [c_probe.md](c_probe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.13195 | 0.19984 |
| 252 | 5 | 0.20179 | 0.17736 |
| 462 | 10 | 0.25728 | 0.35372 |
| 672 | 15 | 0.29535 | 0.35427 |
| 882 | 20 | 0.30869 | 0.38159 |
| 1092 | 25 | 0.34715 | 0.35922 |

</details>
