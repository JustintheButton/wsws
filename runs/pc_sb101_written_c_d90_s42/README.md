# pc_sb101_written_c_d90_s42

State: **completed**. Record made 2026-11-18 11:26:24 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_c_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | c_probe.md |
| reply file sha256 | 2972199435be51f923dffb2b66e306ae6362391a2da7b9598bc27fd624191974 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 478 / 486 / 1305553 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12394 (after 42 steps) |
| best score | 0.91529 (after 3612 steps) |
| mean of the last 10 evaluations | 0.88658 |
| lowest of the last 10 evaluations | 0.84182 |
| last evaluation | 0.88069 (after 4242 steps) |
| score from training start positions, last evaluation | 0.99073 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.091084 / 0.0036688 |
| validation loss, first / lowest / last | 0.085528 / 0.0081155 / 0.0091656 |
| action error of the sampling diagnostic, last | 747.04 |
| largest gradient norm | 18.305 |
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
| started | 2026-11-18 09:28:51 UTC |
| ended | 2026-11-18 10:35:42 UTC |
| wall-clock time (hours) | 1.1142 |
| of which training steps | 0.20624 |
| of which rollouts | 0.8308 |
| of which validation | 0.056489 |
| of which sampling diagnostic | 0.020635 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.2598e-05 |
| steps per second while training | 5.7133 |
| seconds per rollout | 142.42 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_c_d90_s42 |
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
| first 10 training losses | 0.095377 0.070246 0.11673 0.12001 0.097009 0.076052 0.097722 0.096579 0.12264 0.08724 |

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
- [c_probe.md](c_probe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12394 | 0.14395 |
| 252 | 5 | 0.18093 | 0.24965 |
| 462 | 10 | 0.22693 | 0.22359 |
| 672 | 15 | 0.29795 | 0.26309 |
| 882 | 20 | 0.29948 | 0.45726 |
| 1092 | 25 | 0.33608 | 0.22343 |
| 1302 | 30 | 0.47404 | 0.58556 |
| 1512 | 35 | 0.56789 | 0.81174 |
| 1722 | 40 | 0.75495 | 0.85035 |
| 1932 | 45 | 0.75238 | 0.85464 |
| 2142 | 50 | 0.80646 | 0.88534 |
| 2352 | 55 | 0.87295 | 0.83958 |
| 2562 | 60 | 0.87687 | 0.93368 |
| 2772 | 65 | 0.84182 | 0.96601 |
| 2982 | 70 | 0.88836 | 0.88956 |
| 3192 | 75 | 0.89911 | 0.90089 |
| 3402 | 80 | 0.88667 | 0.91748 |
| 3612 | 85 | 0.91529 | 0.99097 |
| 3822 | 90 | 0.9112 | 0.98809 |
| 4032 | 95 | 0.89282 | 0.99269 |
| 4242 | 100 | 0.88069 | 0.99073 |

</details>
