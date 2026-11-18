# pc_sb51_written_a_d90_s44

State: **completed**. Record made 2026-11-18 08:26:03 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb51_written_a_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | a_all.md |
| reply file sha256 | d0d6f951e603441e8772975a995370dc425f2d61e1bc81ef4e65a9d74adbca8a |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1725 / 1922 / 16700735 |
| written on top of | random_init |
| largest written value | 20000 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.16201 (after 42 steps) |
| best score | 0.90234 (after 1722 steps) |
| mean of the last 10 evaluations | 0.69949 |
| lowest of the last 10 evaluations | 0.25648 |
| last evaluation | 0.89375 (after 2142 steps) |
| score from training start positions, last evaluation | 0.81256 |
| first reached 0.5 | 672 steps (= epoch 16 of a 90-demonstration run) |
| first reached 0.8 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.9 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.056211 / 0.0040592 |
| validation loss, first / lowest / last | 0.054081 / 0.007771 / 0.0081113 |
| action error of the sampling diagnostic, last | 905.77 |
| largest gradient norm | 4.7847 |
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
| started | 2026-11-18 07:25:42 UTC |
| ended | 2026-11-18 07:44:54 UTC |
| wall-clock time (hours) | 0.31996 |
| of which training steps | 0.056413 |
| of which rollouts | 0.24175 |
| of which validation | 0.015706 |
| of which sampling diagnostic | 0.0060728 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.3488e-05 |
| steps per second while training | 10.547 |
| seconds per rollout | 79.118 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb51_written_a_d90_s44 |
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
| first 10 training losses | 0.068424 0.066165 0.057984 0.060199 0.058719 0.055479 0.052565 0.055879 0.060661 0.054981 |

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
- [a_all.md](a_all.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.16201 | 0.20152 |
| 252 | 5 | 0.25648 | 0.31524 |
| 462 | 10 | 0.27807 | 0.347 |
| 672 | 15 | 0.50508 | 0.65744 |
| 882 | 20 | 0.70729 | 0.6149 |
| 1092 | 25 | 0.84478 | 0.84126 |
| 1302 | 30 | 0.84961 | 0.73098 |
| 1512 | 35 | 0.89349 | 0.97358 |
| 1722 | 40 | 0.90234 | 0.96943 |
| 1932 | 45 | 0.86404 | 0.97029 |
| 2142 | 50 | 0.89375 | 0.81256 |

</details>
