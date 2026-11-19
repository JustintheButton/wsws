# pc_w_sb101_written_c_d90_s43

State: **completed**. Record made 2026-11-19 06:38:48 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_c_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | c_d90_s43.md |
| reply file sha256 | f0679adbc377b5e4dcb86c58f8720f339f810b05cc72efa6c74216f0f02d4d7b |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 65 / 65 / 57006358 |
| written on top of | random_init |
| largest written value | 1.0625 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.13175 (after 42 steps) |
| best score | 0.89257 (after 4242 steps) |
| mean of the last 10 evaluations | 0.82696 |
| lowest of the last 10 evaluations | 0.6698 |
| last evaluation | 0.89257 (after 4242 steps) |
| score from training start positions, last evaluation | 0.88111 |
| first reached 0.5 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.8 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.88592 / 0.0061297 |
| validation loss, first / lowest / last | 0.88392 / 0.009247 / 0.0097561 |
| action error of the sampling diagnostic, last | 1135.9 |
| largest gradient norm | 1.5495 |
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
| started | 2026-11-19 04:56:18 UTC |
| ended | 2026-11-19 05:41:44 UTC |
| wall-clock time (hours) | 0.75715 |
| of which training steps | 0.14199 |
| of which rollouts | 0.55826 |
| of which validation | 0.040564 |
| of which sampling diagnostic | 0.016283 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.1227e-05 |
| steps per second while training | 8.2987 |
| seconds per rollout | 95.702 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_c_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.88289 0.88706 0.8917 0.88861 0.88943 0.88175 0.87912 0.88101 0.87941 0.88813 |

## Overrides on the command line

```
- training.seed=43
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
- [c_d90_s43.md](c_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.13175 | 0.15138 |
| 252 | 5 | 0.11169 | 0.14922 |
| 462 | 10 | 0.10698 | 0.14368 |
| 672 | 15 | 0.13231 | 0.15931 |
| 882 | 20 | 0.28111 | 0.19004 |
| 1092 | 25 | 0.24047 | 0.34079 |
| 1302 | 30 | 0.27135 | 0.3178 |
| 1512 | 35 | 0.34146 | 0.46954 |
| 1722 | 40 | 0.48424 | 0.39405 |
| 1932 | 45 | 0.57898 | 0.49029 |
| 2142 | 50 | 0.64343 | 0.47026 |
| 2352 | 55 | 0.6698 | 0.80044 |
| 2562 | 60 | 0.76101 | 0.75274 |
| 2772 | 65 | 0.79971 | 0.84325 |
| 2982 | 70 | 0.87076 | 0.89097 |
| 3192 | 75 | 0.82053 | 0.84809 |
| 3402 | 80 | 0.86591 | 0.87235 |
| 3612 | 85 | 0.85588 | 0.92447 |
| 3822 | 90 | 0.86202 | 0.93412 |
| 4032 | 95 | 0.87136 | 0.95002 |
| 4242 | 100 | 0.89257 | 0.88111 |

</details>
