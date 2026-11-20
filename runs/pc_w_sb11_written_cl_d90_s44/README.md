# pc_w_sb11_written_cl_d90_s44

State: **completed**. Record made 2026-11-20 01:21:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb11_written_cl_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | cl_d90_s44.md |
| reply file sha256 | bcc4aa62677163466d80ce781c3f01c31ed3944040a0f11dd4d1b21d9faded75 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 499 / 1006 / 312822 |
| written on top of | random_init |
| largest written value | 4 |
| statements with errors | 0 |
| gradient steps done / planned | 462 / 462 |
| epochs done / planned | 11 / 11 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.113 (after 42 steps) |
| best score | 0.28974 (after 462 steps) |
| mean of the last 10 evaluations | 0.20734 |
| lowest of the last 10 evaluations | 0.113 |
| last evaluation | 0.28974 (after 462 steps) |
| score from training start positions, last evaluation | 0.42373 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 3 |
| training loss, first epoch / last epoch | 0.11072 / 0.017931 |
| validation loss, first / lowest / last | 0.086573 / 0.018279 / 0.018279 |
| action error of the sampling diagnostic, last | 4968.4 |
| largest gradient norm | 5.2168 |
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
| started | 2026-11-20 00:35:38 UTC |
| ended | 2026-11-20 00:40:26 UTC |
| wall-clock time (hours) | 0.080024 |
| of which training steps | 0.014302 |
| of which rollouts | 0.059644 |
| of which validation | 0.0040815 |
| of which sampling diagnostic | 0.0019919 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.3403e-06 |
| steps per second while training | 8.973 |
| seconds per rollout | 71.573 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb11_written_cl_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.15375 0.15306 0.13229 0.13261 0.13564 0.12981 0.11971 0.1283 0.11834 0.11999 |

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
- [cl_d90_s44.md](cl_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.113 | 0.19556 |
| 252 | 5 | 0.21929 | 0.16417 |
| 462 | 10 | 0.28974 | 0.42373 |

</details>
