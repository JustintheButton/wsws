# a40_random_d10_s42

State: **running**. Record made 2026-11-17 13:01:32 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d10_s42

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 2104 / 210000 |
| epochs done / planned | 421 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11835 (after 5 steps) |
| best score | 0.11835 (after 5 steps) |
| mean of the last 10 evaluations | 0.11835 |
| lowest of the last 10 evaluations | 0.11835 |
| last evaluation | 0.11835 (after 5 steps) |
| score from training start positions, last evaluation | 0.22745 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 1 |
| training loss, first epoch / last epoch | 1.0519 / 0.011839 |
| validation loss, first / lowest / last | 1.0441 / 0.024954 / 0.024954 |
| action error of the sampling diagnostic, last | 2336.9 |
| largest gradient norm | 4.3685 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40, 46068 MiB, 610.43.02 / NVIDIA A40, 46068 MiB, 610.43.02 |
| note | one A40 shared under MPS by up to 12 training runs, 10 pinned CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-17 12:38:08 UTC |
| log last written | 2026-11-17 12:58:30 UTC |
| wall-clock time (hours) | 0.33939 |
| of which training steps | 0.23051 |
| of which rollouts | 0.070206 |
| of which validation | 0.011905 |
| of which sampling diagnostic | 0.024971 |
| of which checkpoints | 0.00082189 |
| in no phase (start-up, pauses, restarts) | 0.00097339 |
| steps per second while training | 2.5306 |
| seconds per rollout | 252.74 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d10_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
| training demonstrations (max_train_episodes) | 10 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 42000 |
| batch size | 256 |
| evaluation every (epochs) | 420 |
| checkpoint every (epochs) | 420 |
| validation every (epochs) | 84 |
| sampling diagnostic every (epochs) | 42 |
| learning rate | 0.0001 |
| weight decay | 1e-06 |
| betas | 0.95 / 0.999 |
| lr schedule | cosine |
| lr warmup steps | 500 |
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
| validation every | 420 steps (84 epochs of 5 steps) |
| validation passes (spacings that differ) | 5 / 0 |
| evaluation every | not recorded |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (42 epochs of 5 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 9.9986e-05 |
| log rows (one per step) | 2104 |
| first 10 training losses | 1.0511 1.0479 1.0506 1.0579 1.052 1.0437 1.029 1.0183 1.0218 1.0236 |

## Overrides on the command line

```
- training.seed=42
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/iris/u/aneeshm/justin/data/pusht_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- task.dataset.max_train_episodes=10
- training.num_epochs=42000
- training.rollout_every=420
- training.checkpoint_every=420
- training.val_every=84
- training.sample_every=42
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
| 5 | 0 | 0.11835 | 0.22745 |

</details>
