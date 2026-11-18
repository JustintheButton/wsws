# pc_sb101_written_e_d90_s42

State: **completed**. Record made 2026-11-18 20:27:30 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_e_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | e_demos_d90.md |
| reply file sha256 | bdee80caee44c7518427342af94545cf070facd2bce119278e4f60b422087905 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1972 / 3379 / 3562154 |
| written on top of | random_init |
| largest written value | 14686 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.29571 (after 42 steps) |
| best score | 0.67394 (after 4032 steps) |
| mean of the last 10 evaluations | 0.53581 |
| lowest of the last 10 evaluations | 0.3782 |
| last evaluation | 0.65381 (after 4242 steps) |
| score from training start positions, last evaluation | 0.84557 |
| first reached 0.5 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.020914 / 0.0049266 |
| validation loss, first / lowest / last | 0.020751 / 0.006465 / 0.0066659 |
| action error of the sampling diagnostic, last | 1189 |
| largest gradient norm | 41.025 |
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
| started | 2026-11-18 19:05:32 UTC |
| ended | 2026-11-18 20:14:17 UTC |
| wall-clock time (hours) | 1.1457 |
| of which training steps | 0.20216 |
| of which rollouts | 0.86348 |
| of which validation | 0.057401 |
| of which sampling diagnostic | 0.022655 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.0615e-05 |
| steps per second while training | 5.8287 |
| seconds per rollout | 148.02 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_e_d90_s42 |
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
| first 10 training losses | 0.021825 0.018924 0.025324 0.023155 0.021809 0.015525 0.020081 0.022671 0.025615 0.01932 |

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
- [e_demos_d90.md](e_demos_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.29571 | 0.35429 |
| 252 | 5 | 0.28488 | 0.22201 |
| 462 | 10 | 0.28771 | 0.2752 |
| 672 | 15 | 0.33275 | 0.33283 |
| 882 | 20 | 0.29991 | 0.33946 |
| 1092 | 25 | 0.298 | 0.32925 |
| 1302 | 30 | 0.30792 | 0.3157 |
| 1512 | 35 | 0.2871 | 0.41455 |
| 1722 | 40 | 0.30417 | 0.28861 |
| 1932 | 45 | 0.29772 | 0.42142 |
| 2142 | 50 | 0.36244 | 0.26787 |
| 2352 | 55 | 0.39279 | 0.50199 |
| 2562 | 60 | 0.40134 | 0.41874 |
| 2772 | 65 | 0.3782 | 0.45001 |
| 2982 | 70 | 0.41124 | 0.75359 |
| 3192 | 75 | 0.55474 | 0.55658 |
| 3402 | 80 | 0.66355 | 0.74679 |
| 3612 | 85 | 0.59412 | 0.72364 |
| 3822 | 90 | 0.63437 | 0.41303 |
| 4032 | 95 | 0.67394 | 0.62858 |
| 4242 | 100 | 0.65381 | 0.84557 |

</details>
