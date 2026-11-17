# a40_written_a_d90_s42

State: **running**. Record made 2026-11-17 13:01:39 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_a_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | a_all.md |
| reply file sha256 | d0d6f951e603441e8772975a995370dc425f2d61e1bc81ef4e65a9d74adbca8a |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 1725 / 1922 / 16700735 |
| written on top of | random_init |
| largest written value | 20000 |
| statements with errors | 0 |
| gradient steps done / planned | 18684 / 210000 |
| epochs done / planned | 445 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12005 (after 42 steps) |
| best score | 0.91505 (after 8442 steps) |
| mean of the last 10 evaluations | 0.81417 |
| lowest of the last 10 evaluations | 0.12005 |
| last evaluation | 0.91499 (after 16842 steps) |
| score from training start positions, last evaluation | 0.99359 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 9 |
| training loss, first epoch / last epoch | 0.058883 / 0.0019532 |
| validation loss, first / lowest / last | 0.056491 / 0.0084542 / 0.018574 |
| action error of the sampling diagnostic, last | 98.274 |
| largest gradient norm | 6.6613 |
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
| started | 2026-11-17 10:14:28 UTC |
| log last written | 2026-11-17 13:01:39 UTC |
| wall-clock time (hours) | 2.7863 |
| of which training steps | 1.5977 |
| of which rollouts | 0.51164 |
| of which validation | 0.4887 |
| of which sampling diagnostic | 0.17651 |
| of which checkpoints | 0.0078654 |
| in no phase (start-up, pauses, restarts) | 0.0039498 |
| steps per second while training | 3.2422 |
| seconds per rollout | 204.65 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_a_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_a_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 5000 |
| batch size | 256 |
| evaluation every (epochs) | 50 |
| checkpoint every (epochs) | 50 |
| validation every (epochs) | 1 |
| sampling diagnostic every (epochs) | 5 |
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
| validation every | 42 steps (1 epochs of 42 steps) |
| validation passes (spacings that differ) | 444 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 9.8153e-05 |
| log rows (one per step) | 18684 |
| first 10 training losses | 0.063468 0.050868 0.067083 0.066917 0.059613 0.048585 0.063567 0.064369 0.070096 0.059505 |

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
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [a_all.md](a_all.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12005 | 0.19282 |
| 2142 | 50 | 0.87002 | 0.97105 |
| 4242 | 100 | 0.91441 | 0.97741 |
| 6342 | 150 | 0.91066 | 0.98794 |
| 8442 | 200 | 0.91505 | 0.99531 |
| 10542 | 250 | 0.89652 | 0.99297 |
| 12642 | 300 | 0.89194 | 1 |
| 14742 | 350 | 0.8939 | 0.9945 |
| 16842 | 400 | 0.91499 | 0.99359 |

</details>
