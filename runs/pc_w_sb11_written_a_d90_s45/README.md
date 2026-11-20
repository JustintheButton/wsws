# pc_w_sb11_written_a_d90_s45

State: **completed**. Record made 2026-11-20 01:21:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb11_written_a_d90_s45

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
| gradient steps done / planned | 462 / 462 |
| epochs done / planned | 11 / 11 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.15686 (after 42 steps) |
| best score | 0.25955 (after 462 steps) |
| mean of the last 10 evaluations | 0.19222 |
| lowest of the last 10 evaluations | 0.15686 |
| last evaluation | 0.25955 (after 462 steps) |
| score from training start positions, last evaluation | 0.22139 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 3 |
| training loss, first epoch / last epoch | 0.21047 / 0.01838 |
| validation loss, first / lowest / last | 0.1605 / 0.018618 / 0.018618 |
| action error of the sampling diagnostic, last | 5026.3 |
| largest gradient norm | 10.404 |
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
| started | 2026-11-20 00:19:07 UTC |
| ended | 2026-11-20 00:24:18 UTC |
| wall-clock time (hours) | 0.086398 |
| of which training steps | 0.014879 |
| of which rollouts | 0.06581 |
| of which validation | 0.0039841 |
| of which sampling diagnostic | 0.0017213 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 3.4176e-06 |
| steps per second while training | 8.6252 |
| seconds per rollout | 78.973 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb11_written_a_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 11 |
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
| lr warmup steps | 46 |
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
| validation passes (spacings that differ) | 11 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 45 |
| learning rate at the last step | 0 |
| log rows (one per step) | 462 |
| first 10 training losses | 0.23032 0.22555 0.22714 0.22889 0.23275 0.23547 0.22462 0.22124 0.23542 0.22264 |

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
- training.num_epochs=11
- training.rollout_every=5
- training.lr_warmup_steps=46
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
| 42 | 0 | 0.15686 | 0.17917 |
| 252 | 5 | 0.16025 | 0.21999 |
| 462 | 10 | 0.25955 | 0.22139 |

</details>
