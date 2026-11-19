# pc_w_sb101_written_d_d90_s46

State: **completed**. Record made 2026-11-19 01:38:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_d_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | d_d90_s46.md |
| reply file sha256 | b897ed1cb502e9d85c5304288a81e7108f478f987324e3629717804f27f08408 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 146 / 146 / 2503006 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11 (after 42 steps) |
| best score | 0.79292 (after 3822 steps) |
| mean of the last 10 evaluations | 0.68004 |
| lowest of the last 10 evaluations | 0.51035 |
| last evaluation | 0.78635 (after 4242 steps) |
| score from training start positions, last evaluation | 0.83962 |
| first reached 0.5 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.8155 / 0.0071947 |
| validation loss, first / lowest / last | 0.80957 / 0.0092472 / 0.0092472 |
| action error of the sampling diagnostic, last | 1406.2 |
| largest gradient norm | 2.9242 |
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
| started | 2026-11-19 00:08:55 UTC |
| ended | 2026-11-19 01:19:21 UTC |
| wall-clock time (hours) | 1.1739 |
| of which training steps | 0.20921 |
| of which rollouts | 0.88304 |
| of which validation | 0.058698 |
| of which sampling diagnostic | 0.022858 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 5.157e-05 |
| steps per second while training | 5.6323 |
| seconds per rollout | 151.38 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_d_d90_s46 |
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
| first 10 training losses | 0.81891 0.81928 0.82398 0.82391 0.82009 0.81819 0.82318 0.81731 0.82031 0.80403 |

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
- [d_d90_s46.md](d_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11 | 0.14526 |
| 252 | 5 | 0.10206 | 0.14693 |
| 462 | 10 | 0.10097 | 0.13402 |
| 672 | 15 | 0.14299 | 0.1559 |
| 882 | 20 | 0.19503 | 0.23259 |
| 1092 | 25 | 0.28467 | 0.41355 |
| 1302 | 30 | 0.29771 | 0.26929 |
| 1512 | 35 | 0.28594 | 0.37169 |
| 1722 | 40 | 0.35407 | 0.21157 |
| 1932 | 45 | 0.3802 | 0.38821 |
| 2142 | 50 | 0.37548 | 0.54649 |
| 2352 | 55 | 0.51035 | 0.42215 |
| 2562 | 60 | 0.57778 | 0.60848 |
| 2772 | 65 | 0.57698 | 0.60198 |
| 2982 | 70 | 0.63685 | 0.68056 |
| 3192 | 75 | 0.64825 | 0.6904 |
| 3402 | 80 | 0.75229 | 0.77682 |
| 3612 | 85 | 0.72774 | 0.82377 |
| 3822 | 90 | 0.79292 | 0.9008 |
| 4032 | 95 | 0.79093 | 0.86269 |
| 4242 | 100 | 0.78635 | 0.83962 |

</details>
