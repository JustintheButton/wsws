# pc_w_sb101_written_c_d90_s44

State: **completed**. Record made 2026-11-19 03:38:24 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_c_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | c_d90_s44.md |
| reply file sha256 | d551b86d1300e14495069ed268dfddc0debe8b47c64c061a2bdc570c882e6ac6 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 586 / 675 / 583438 |
| written on top of | random_init |
| largest written value | 20 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.139 (after 42 steps) |
| best score | 0.93269 (after 3402 steps) |
| mean of the last 10 evaluations | 0.9031 |
| lowest of the last 10 evaluations | 0.84355 |
| last evaluation | 0.9195 (after 4242 steps) |
| score from training start positions, last evaluation | 0.99705 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.1123 / 0.0044374 |
| validation loss, first / lowest / last | 0.10587 / 0.0084397 / 0.0086766 |
| action error of the sampling diagnostic, last | 856.4 |
| largest gradient norm | 4.6351 |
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
| started | 2026-11-19 02:15:34 UTC |
| ended | 2026-11-19 03:24:37 UTC |
| wall-clock time (hours) | 1.1508 |
| of which training steps | 0.19794 |
| of which rollouts | 0.87744 |
| of which validation | 0.055291 |
| of which sampling diagnostic | 0.020049 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.1446e-05 |
| steps per second while training | 5.9531 |
| seconds per rollout | 150.42 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_c_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.13226 0.1311 0.11957 0.12129 0.12547 0.12396 0.11275 0.11792 0.1146 0.11668 |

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
- [c_d90_s44.md](c_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.139 | 0.1813 |
| 252 | 5 | 0.18286 | 0.15261 |
| 462 | 10 | 0.25072 | 0.46182 |
| 672 | 15 | 0.30508 | 0.34135 |
| 882 | 20 | 0.27419 | 0.23084 |
| 1092 | 25 | 0.25325 | 0.33759 |
| 1302 | 30 | 0.42245 | 0.61423 |
| 1512 | 35 | 0.62124 | 0.59568 |
| 1722 | 40 | 0.74712 | 0.72354 |
| 1932 | 45 | 0.70937 | 0.85137 |
| 2142 | 50 | 0.81108 | 0.93312 |
| 2352 | 55 | 0.84355 | 0.87475 |
| 2562 | 60 | 0.90553 | 0.86558 |
| 2772 | 65 | 0.8893 | 0.92985 |
| 2982 | 70 | 0.90326 | 0.94203 |
| 3192 | 75 | 0.89722 | 0.99974 |
| 3402 | 80 | 0.93269 | 0.96912 |
| 3612 | 85 | 0.92816 | 0.81521 |
| 3822 | 90 | 0.89802 | 0.96564 |
| 4032 | 95 | 0.91375 | 0.99339 |
| 4242 | 100 | 0.9195 | 0.99705 |

</details>
