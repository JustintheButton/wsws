# pc_w_sb26_written_c_d90_s46

State: **completed**. Record made 2026-11-18 13:26:42 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb26_written_c_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | c_d90_s46.md |
| reply file sha256 | 5f144fdccf87b841d2f757dc33ee16b5ca5a8dc732e8956198e714a49fa1cbd6 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 587 / 587 / 859027 |
| written on top of | random_init |
| largest written value | 13 |
| statements with errors | 0 |
| gradient steps done / planned | 1092 / 1092 |
| epochs done / planned | 26 / 26 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.13489 (after 42 steps) |
| best score | 0.29157 (after 882 steps) |
| mean of the last 10 evaluations | 0.24449 |
| lowest of the last 10 evaluations | 0.13489 |
| last evaluation | 0.28404 (after 1092 steps) |
| score from training start positions, last evaluation | 0.37533 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 6 |
| training loss, first epoch / last epoch | 0.066823 / 0.010145 |
| validation loss, first / lowest / last | 0.058255 / 0.010935 / 0.011051 |
| action error of the sampling diagnostic, last | 2410.9 |
| largest gradient norm | 10.841 |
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
| started | 2026-11-18 12:52:36 UTC |
| ended | 2026-11-18 13:12:49 UTC |
| wall-clock time (hours) | 0.33696 |
| of which training steps | 0.055555 |
| of which rollouts | 0.25999 |
| of which validation | 0.015392 |
| of which sampling diagnostic | 0.0060116 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 1.2745e-05 |
| steps per second while training | 5.46 |
| seconds per rollout | 155.99 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb26_written_c_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.059658 0.080961 0.068465 0.061025 0.077219 0.077398 0.06606 0.064495 0.080849 0.073175 |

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
- [c_d90_s46.md](c_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.13489 | 0.13439 |
| 252 | 5 | 0.2071 | 0.34951 |
| 462 | 10 | 0.27961 | 0.3432 |
| 672 | 15 | 0.26973 | 0.46348 |
| 882 | 20 | 0.29157 | 0.47374 |
| 1092 | 25 | 0.28404 | 0.37533 |

</details>
