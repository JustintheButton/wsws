# pc_w_sb51_written_d_d90_s45

State: **completed**. Record made 2026-11-18 11:26:24 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_d_d90_s45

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
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.097046 (after 42 steps) |
| best score | 0.3787 (after 1512 steps) |
| mean of the last 10 evaluations | 0.30497 |
| lowest of the last 10 evaluations | 0.15417 |
| last evaluation | 0.36056 (after 2142 steps) |
| score from training start positions, last evaluation | 0.30623 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.21063 / 0.0087285 |
| validation loss, first / lowest / last | 0.19356 / 0.0095679 / 0.0097534 |
| action error of the sampling diagnostic, last | 2472.6 |
| largest gradient norm | 4.502 |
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
| started | 2026-11-18 10:35:56 UTC |
| ended | 2026-11-18 11:12:28 UTC |
| wall-clock time (hours) | 0.60884 |
| of which training steps | 0.10807 |
| of which rollouts | 0.45973 |
| of which validation | 0.029786 |
| of which sampling diagnostic | 0.011227 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.6106e-05 |
| steps per second while training | 5.5057 |
| seconds per rollout | 150.46 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_d_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 0.23219 0.22643 0.21357 0.22619 0.23269 0.23511 0.20992 0.21714 0.23472 0.21029 |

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
- [d_d90_s45.md](d_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.097046 | 0.12133 |
| 252 | 5 | 0.15417 | 0.19837 |
| 462 | 10 | 0.34116 | 0.21149 |
| 672 | 15 | 0.34833 | 0.23103 |
| 882 | 20 | 0.29633 | 0.30809 |
| 1092 | 25 | 0.29072 | 0.36445 |
| 1302 | 30 | 0.27032 | 0.20879 |
| 1512 | 35 | 0.3787 | 0.4147 |
| 1722 | 40 | 0.31795 | 0.27492 |
| 1932 | 45 | 0.29145 | 0.37668 |
| 2142 | 50 | 0.36056 | 0.30623 |

</details>
