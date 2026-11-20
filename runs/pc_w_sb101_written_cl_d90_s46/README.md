# pc_w_sb101_written_cl_d90_s46

State: **completed**. Record made 2026-11-20 04:21:31 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_cl_d90_s46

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12793 (after 42 steps) |
| best score | 0.94127 (after 4242 steps) |
| mean of the last 10 evaluations | 0.88586 |
| lowest of the last 10 evaluations | 0.80351 |
| last evaluation | 0.94127 (after 4242 steps) |
| score from training start positions, last evaluation | 0.95861 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.9 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.068495 / 0.0039745 |
| validation loss, first / lowest / last | 0.063691 / 0.0071485 / 0.0072663 |
| action error of the sampling diagnostic, last | 644.29 |
| largest gradient norm | 7.1203 |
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
| started | 2026-11-20 03:14:22 UTC |
| ended | 2026-11-20 03:52:37 UTC |
| wall-clock time (hours) | 0.63759 |
| of which training steps | 0.11601 |
| of which rollouts | 0.47709 |
| of which validation | 0.032357 |
| of which sampling diagnostic | 0.012091 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.6409e-05 |
| steps per second while training | 10.157 |
| seconds per rollout | 81.786 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_cl_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.056308 0.078427 0.065118 0.059401 0.078619 0.0766 0.068428 0.062156 0.08009 0.074038 |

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
- [cl_d90_s46.md](cl_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12793 | 0.18654 |
| 252 | 5 | 0.17947 | 0.29825 |
| 462 | 10 | 0.2125 | 0.41155 |
| 672 | 15 | 0.31469 | 0.54767 |
| 882 | 20 | 0.26788 | 0.30207 |
| 1092 | 25 | 0.26439 | 0.52212 |
| 1302 | 30 | 0.33755 | 0.42107 |
| 1512 | 35 | 0.43519 | 0.38275 |
| 1722 | 40 | 0.54168 | 0.83196 |
| 1932 | 45 | 0.65376 | 0.57073 |
| 2142 | 50 | 0.67145 | 0.76569 |
| 2352 | 55 | 0.83709 | 0.91118 |
| 2562 | 60 | 0.80351 | 0.87244 |
| 2772 | 65 | 0.86136 | 0.94732 |
| 2982 | 70 | 0.86934 | 0.96495 |
| 3192 | 75 | 0.88596 | 0.96586 |
| 3402 | 80 | 0.92826 | 0.95657 |
| 3612 | 85 | 0.88383 | 0.95512 |
| 3822 | 90 | 0.92735 | 0.91102 |
| 4032 | 95 | 0.92063 | 0.96498 |
| 4242 | 100 | 0.94127 | 0.95861 |

</details>
