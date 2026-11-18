# pc_sb101_written_a_d90_s42

State: **completed**. Record made 2026-11-18 15:26:55 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_a_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | a_all.md |
| reply file sha256 | d0d6f951e603441e8772975a995370dc425f2d61e1bc81ef4e65a9d74adbca8a |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1725 / 1922 / 16700735 |
| written on top of | random_init |
| largest written value | 20000 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.13348 (after 42 steps) |
| best score | 0.91337 (after 2142 steps) |
| mean of the last 10 evaluations | 0.89415 |
| lowest of the last 10 evaluations | 0.8582 |
| last evaluation | 0.90054 (after 4242 steps) |
| score from training start positions, last evaluation | 0.9977 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.9 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.058671 / 0.0027663 |
| validation loss, first / lowest / last | 0.05594 / 0.0083487 / 0.012997 |
| action error of the sampling diagnostic, last | 371.11 |
| largest gradient norm | 6.2676 |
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
| started | 2026-11-18 14:27:43 UTC |
| ended | 2026-11-18 15:05:39 UTC |
| wall-clock time (hours) | 0.63236 |
| of which training steps | 0.12547 |
| of which rollouts | 0.45974 |
| of which validation | 0.034905 |
| of which sampling diagnostic | 0.012203 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.4238e-05 |
| steps per second while training | 9.3911 |
| seconds per rollout | 78.812 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_a_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 101 |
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
| lr warmup steps | 424 |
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
| validation passes (spacings that differ) | 101 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 423 |
| learning rate at the last step | 0 |
| log rows (one per step) | 4242 |
| first 10 training losses | 0.063465 0.050865 0.067071 0.066871 0.059536 0.048477 0.063478 0.064286 0.069962 0.059418 |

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
- training.num_epochs=101
- training.rollout_every=5
- training.lr_warmup_steps=424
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
| 42 | 0 | 0.13348 | 0.21953 |
| 252 | 5 | 0.33976 | 0.26681 |
| 462 | 10 | 0.27167 | 0.32687 |
| 672 | 15 | 0.42022 | 0.3182 |
| 882 | 20 | 0.60132 | 0.70522 |
| 1092 | 25 | 0.76084 | 0.81967 |
| 1302 | 30 | 0.85817 | 0.78729 |
| 1512 | 35 | 0.8624 | 0.93043 |
| 1722 | 40 | 0.88253 | 0.95791 |
| 1932 | 45 | 0.87904 | 0.9196 |
| 2142 | 50 | 0.91337 | 0.86642 |
| 2352 | 55 | 0.8582 | 0.99756 |
| 2562 | 60 | 0.89675 | 0.94291 |
| 2772 | 65 | 0.90673 | 0.95541 |
| 2982 | 70 | 0.88776 | 0.99052 |
| 3192 | 75 | 0.9106 | 0.98857 |
| 3402 | 80 | 0.88783 | 0.9976 |
| 3612 | 85 | 0.90959 | 0.97943 |
| 3822 | 90 | 0.88733 | 0.98243 |
| 4032 | 95 | 0.89617 | 0.98346 |
| 4242 | 100 | 0.90054 | 0.9977 |

</details>
