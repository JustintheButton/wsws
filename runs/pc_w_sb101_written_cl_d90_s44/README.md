# pc_w_sb101_written_cl_d90_s44

State: **completed**. Record made 2026-11-20 03:21:22 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_cl_d90_s44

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10379 (after 42 steps) |
| best score | 0.91509 (after 3192 steps) |
| mean of the last 10 evaluations | 0.85999 |
| lowest of the last 10 evaluations | 0.73377 |
| last evaluation | 0.87697 (after 4242 steps) |
| score from training start positions, last evaluation | 0.99202 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| first reached 0.9 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.12784 / 0.0043089 |
| validation loss, first / lowest / last | 0.12097 / 0.0086507 / 0.0091556 |
| action error of the sampling diagnostic, last | 831.95 |
| largest gradient norm | 5.0017 |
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
| started | 2026-11-20 02:35:48 UTC |
| ended | 2026-11-20 03:14:08 UTC |
| wall-clock time (hours) | 0.63873 |
| of which training steps | 0.1188 |
| of which rollouts | 0.47375 |
| of which validation | 0.03284 |
| of which sampling diagnostic | 0.013287 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.767e-05 |
| steps per second while training | 9.9183 |
| seconds per rollout | 81.215 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_cl_d90_s44 |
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
| first 10 training losses | 0.15375 0.15306 0.134 0.13627 0.13963 0.13191 0.1254 0.14085 0.12655 0.13491 |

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
- [cl_d90_s44.md](cl_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10379 | 0.12189 |
| 252 | 5 | 0.16455 | 0.16444 |
| 462 | 10 | 0.25233 | 0.31349 |
| 672 | 15 | 0.30022 | 0.26197 |
| 882 | 20 | 0.26428 | 0.4044 |
| 1092 | 25 | 0.29574 | 0.33644 |
| 1302 | 30 | 0.38608 | 0.38709 |
| 1512 | 35 | 0.35937 | 0.5641 |
| 1722 | 40 | 0.56189 | 0.65651 |
| 1932 | 45 | 0.70571 | 0.73752 |
| 2142 | 50 | 0.7555 | 0.72661 |
| 2352 | 55 | 0.73377 | 0.87711 |
| 2562 | 60 | 0.82396 | 0.97144 |
| 2772 | 65 | 0.86173 | 0.95783 |
| 2982 | 70 | 0.84632 | 0.91267 |
| 3192 | 75 | 0.91509 | 0.97738 |
| 3402 | 80 | 0.90584 | 0.95441 |
| 3612 | 85 | 0.85895 | 0.96206 |
| 3822 | 90 | 0.90205 | 0.89302 |
| 4032 | 95 | 0.87523 | 0.99316 |
| 4242 | 100 | 0.87697 | 0.99202 |

</details>
