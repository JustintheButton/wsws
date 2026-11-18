# pc_sb51_written_cl_d90_s42

State: **completed**. Record made 2026-11-18 15:26:55 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb51_written_cl_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | c_lossprobe.md |
| reply file sha256 | 14ea34faa1ffd435afb2571f5675bf8a7f7d627cb6c85e924878f5551df089c3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 313 / 313 / 197282 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11931 (after 42 steps) |
| best score | 0.37028 (after 1302 steps) |
| mean of the last 10 evaluations | 0.32212 |
| lowest of the last 10 evaluations | 0.26596 |
| last evaluation | 0.33328 (after 2142 steps) |
| score from training start positions, last evaluation | 0.39435 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.26726 / 0.010269 |
| validation loss, first / lowest / last | 0.21171 / 0.010747 / 0.011166 |
| action error of the sampling diagnostic, last | 2746.2 |
| largest gradient norm | 8.6567 |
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
| started | 2026-11-18 14:20:12 UTC |
| ended | 2026-11-18 14:39:40 UTC |
| wall-clock time (hours) | 0.32439 |
| of which training steps | 0.061142 |
| of which rollouts | 0.23996 |
| of which validation | 0.016583 |
| of which sampling diagnostic | 0.0066833 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.2776e-05 |
| steps per second while training | 9.7315 |
| seconds per rollout | 78.532 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb51_written_cl_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.35025 0.33407 0.36795 0.3606 0.35237 0.31618 0.3382 0.32302 0.32981 0.30924 |

## Overrides on the command line

```
- training.seed=42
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
- [c_lossprobe.md](c_lossprobe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11931 | 0.11063 |
| 252 | 5 | 0.26596 | 0.31997 |
| 462 | 10 | 0.28338 | 0.22982 |
| 672 | 15 | 0.32667 | 0.27259 |
| 882 | 20 | 0.33639 | 0.39284 |
| 1092 | 25 | 0.29554 | 0.35067 |
| 1302 | 30 | 0.37028 | 0.26529 |
| 1512 | 35 | 0.31786 | 0.45965 |
| 1722 | 40 | 0.33851 | 0.29398 |
| 1932 | 45 | 0.35333 | 0.31028 |
| 2142 | 50 | 0.33328 | 0.39435 |

</details>
