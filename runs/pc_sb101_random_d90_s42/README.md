# pc_sb101_random_d90_s42

State: **completed**. Record made 2026-11-18 10:26:17 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_random_d90_s42

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11258 (after 42 steps) |
| best score | 0.57554 (after 4242 steps) |
| mean of the last 10 evaluations | 0.41429 |
| lowest of the last 10 evaluations | 0.23253 |
| last evaluation | 0.57554 (after 4242 steps) |
| score from training start positions, last evaluation | 0.54459 |
| first reached 0.5 | 3822 steps (= epoch 91 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.95037 / 0.0089053 |
| validation loss, first / lowest / last | 0.89514 / 0.010057 / 0.010203 |
| action error of the sampling diagnostic, last | 2082.7 |
| largest gradient norm | 4.2148 |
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
| started | 2026-11-18 08:37:16 UTC |
| ended | 2026-11-18 09:28:29 UTC |
| wall-clock time (hours) | 0.85345 |
| of which training steps | 0.16442 |
| of which rollouts | 0.62914 |
| of which validation | 0.04446 |
| of which sampling diagnostic | 0.01538 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.8577e-05 |
| steps per second while training | 7.1665 |
| seconds per rollout | 107.85 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_random_d90_s42 |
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
| first 10 training losses | 1.0517 1.0478 1.0505 1.0573 1.0503 1.0414 1.0324 1.0246 1.0166 1.0011 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11258 | 0.14636 |
| 252 | 5 | 0.13275 | 0.11049 |
| 462 | 10 | 0.12763 | 0.12649 |
| 672 | 15 | 0.18543 | 0.17682 |
| 882 | 20 | 0.27095 | 0.20697 |
| 1092 | 25 | 0.26009 | 0.38521 |
| 1302 | 30 | 0.19501 | 0.26178 |
| 1512 | 35 | 0.23045 | 0.1898 |
| 1722 | 40 | 0.22752 | 0.3594 |
| 1932 | 45 | 0.28811 | 0.31495 |
| 2142 | 50 | 0.22223 | 0.25857 |
| 2352 | 55 | 0.23253 | 0.28552 |
| 2562 | 60 | 0.32163 | 0.3565 |
| 2772 | 65 | 0.29842 | 0.3717 |
| 2982 | 70 | 0.36347 | 0.3914 |
| 3192 | 75 | 0.43437 | 0.29156 |
| 3402 | 80 | 0.44061 | 0.40001 |
| 3612 | 85 | 0.41686 | 0.4835 |
| 3822 | 90 | 0.50779 | 0.5834 |
| 4032 | 95 | 0.55169 | 0.43447 |
| 4242 | 100 | 0.57554 | 0.54459 |

</details>
