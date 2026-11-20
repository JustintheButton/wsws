# pc_w_sb11_written_cl_d90_s46

State: **completed**. Record made 2026-11-20 01:21:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb11_written_cl_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | cl_d90_s46.md |
| reply file sha256 | b8e87fbbe55b33285cfeb11d7a3f7b8202a8078edaebaa4632b8c97274d488b4 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 682 / 688 / 1678754 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 462 / 462 |
| epochs done / planned | 11 / 11 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.21973 (after 42 steps) |
| best score | 0.2294 (after 252 steps) |
| mean of the last 10 evaluations | 0.22404 |
| lowest of the last 10 evaluations | 0.21973 |
| last evaluation | 0.22299 (after 462 steps) |
| score from training start positions, last evaluation | 0.31646 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 3 |
| training loss, first epoch / last epoch | 0.062056 / 0.012805 |
| validation loss, first / lowest / last | 0.050552 / 0.013147 / 0.013147 |
| action error of the sampling diagnostic, last | 2510.9 |
| largest gradient norm | 6.6724 |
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
| started | 2026-11-20 00:49:09 UTC |
| ended | 2026-11-20 00:54:14 UTC |
| wall-clock time (hours) | 0.084658 |
| of which training steps | 0.013807 |
| of which rollouts | 0.065571 |
| of which validation | 0.0035623 |
| of which sampling diagnostic | 0.0017134 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 3.771e-06 |
| steps per second while training | 9.2945 |
| seconds per rollout | 78.685 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb11_written_cl_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.056308 0.078427 0.064322 0.058432 0.077105 0.073667 0.066337 0.062499 0.077883 0.074046 |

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
- [cl_d90_s46.md](cl_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.21973 | 0.28615 |
| 252 | 5 | 0.2294 | 0.29036 |
| 462 | 10 | 0.22299 | 0.31646 |

</details>
