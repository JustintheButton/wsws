# pc_sb51_written_d_d90_s46

State: **completed**. Record made 2026-11-18 09:26:10 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb51_written_d_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | d_oneshot.md |
| reply file sha256 | a408f3ca90252a1574d5545b4a105c932a1d3227bc99ca8d67c7690378af2cef |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 324 / 324 / 181268 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.092502 (after 42 steps) |
| best score | 0.38206 (after 882 steps) |
| mean of the last 10 evaluations | 0.3049 |
| lowest of the last 10 evaluations | 0.14426 |
| last evaluation | 0.32505 (after 2142 steps) |
| score from training start positions, last evaluation | 0.25713 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.22268 / 0.0091055 |
| validation loss, first / lowest / last | 0.1858 / 0.010061 / 0.01039 |
| action error of the sampling diagnostic, last | 2246.9 |
| largest gradient norm | 7.7213 |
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
| started | 2026-11-18 08:06:45 UTC |
| ended | 2026-11-18 08:26:07 UTC |
| wall-clock time (hours) | 0.32293 |
| of which training steps | 0.066641 |
| of which rollouts | 0.23157 |
| of which validation | 0.018142 |
| of which sampling diagnostic | 0.0065571 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.4446e-05 |
| steps per second while training | 8.9284 |
| seconds per rollout | 75.786 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb51_written_d_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.2383 0.23513 0.25813 0.20631 0.24725 0.24902 0.23894 0.23611 0.23787 0.23731 |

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
- [d_oneshot.md](d_oneshot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.092502 | 0.14638 |
| 252 | 5 | 0.14426 | 0.24875 |
| 462 | 10 | 0.2675 | 0.28689 |
| 672 | 15 | 0.3373 | 0.34759 |
| 882 | 20 | 0.38206 | 0.27019 |
| 1092 | 25 | 0.33257 | 0.32866 |
| 1302 | 30 | 0.25543 | 0.37214 |
| 1512 | 35 | 0.33827 | 0.26487 |
| 1722 | 40 | 0.3045 | 0.26546 |
| 1932 | 45 | 0.36207 | 0.2637 |
| 2142 | 50 | 0.32505 | 0.25713 |

</details>
