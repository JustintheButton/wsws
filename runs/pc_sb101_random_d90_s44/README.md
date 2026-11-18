# pc_sb101_random_d90_s44

State: **completed**. Record made 2026-11-18 15:26:55 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_random_d90_s44

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 44 |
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
| score at the first evaluation | 0.11353 (after 42 steps) |
| best score | 0.53632 (after 3612 steps) |
| mean of the last 10 evaluations | 0.40162 |
| lowest of the last 10 evaluations | 0.30934 |
| last evaluation | 0.45726 (after 4242 steps) |
| score from training start positions, last evaluation | 0.51009 |
| first reached 0.5 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.94512 / 0.0088977 |
| validation loss, first / lowest / last | 0.89522 / 0.010109 / 0.010239 |
| action error of the sampling diagnostic, last | 1990.9 |
| largest gradient norm | 4.0444 |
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
| started | 2026-11-18 14:40:13 UTC |
| ended | 2026-11-18 15:18:12 UTC |
| wall-clock time (hours) | 0.63321 |
| of which training steps | 0.12454 |
| of which rollouts | 0.46104 |
| of which validation | 0.034507 |
| of which sampling diagnostic | 0.013082 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.4398e-05 |
| steps per second while training | 9.4617 |
| seconds per rollout | 79.035 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_random_d90_s44 |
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
| first 10 training losses | 1.0232 1.0324 1.0318 1.0339 1.0252 1.0208 1.0141 1.0024 0.99282 0.98147 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11353 | 0.16363 |
| 252 | 5 | 0.099883 | 0.12577 |
| 462 | 10 | 0.11983 | 0.14042 |
| 672 | 15 | 0.1548 | 0.24825 |
| 882 | 20 | 0.2064 | 0.24806 |
| 1092 | 25 | 0.24344 | 0.28781 |
| 1302 | 30 | 0.29664 | 0.23795 |
| 1512 | 35 | 0.25328 | 0.43427 |
| 1722 | 40 | 0.26767 | 0.34606 |
| 1932 | 45 | 0.28193 | 0.22456 |
| 2142 | 50 | 0.2896 | 0.43176 |
| 2352 | 55 | 0.31517 | 0.33388 |
| 2562 | 60 | 0.30934 | 0.30184 |
| 2772 | 65 | 0.36888 | 0.40644 |
| 2982 | 70 | 0.38404 | 0.3606 |
| 3192 | 75 | 0.3657 | 0.53972 |
| 3402 | 80 | 0.35986 | 0.3538 |
| 3612 | 85 | 0.53632 | 0.37402 |
| 3822 | 90 | 0.42243 | 0.59383 |
| 4032 | 95 | 0.49717 | 0.536 |
| 4242 | 100 | 0.45726 | 0.51009 |

</details>
