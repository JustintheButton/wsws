# pc_sb26_written_a_d90_s44

State: **completed**. Record made 2026-11-18 04:25:38 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb26_written_a_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | a_all.md |
| reply file sha256 | d0d6f951e603441e8772975a995370dc425f2d61e1bc81ef4e65a9d74adbca8a |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1725 / 1922 / 16700735 |
| written on top of | random_init |
| largest written value | 20000 |
| statements with errors | 0 |
| gradient steps done / planned | 1092 / 1092 |
| epochs done / planned | 26 / 26 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.20591 (after 42 steps) |
| best score | 0.80061 (after 1092 steps) |
| mean of the last 10 evaluations | 0.45116 |
| lowest of the last 10 evaluations | 0.20591 |
| last evaluation | 0.80061 (after 1092 steps) |
| score from training start positions, last evaluation | 0.7969 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 6 |
| training loss, first epoch / last epoch | 0.054925 / 0.0063281 |
| validation loss, first / lowest / last | 0.051851 / 0.0075415 / 0.0075415 |
| action error of the sampling diagnostic, last | 1703.2 |
| largest gradient norm | 3.4148 |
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
| started | 2026-11-18 03:46:26 UTC |
| ended | 2026-11-18 04:00:51 UTC |
| wall-clock time (hours) | 0.24035 |
| of which training steps | 0.043494 |
| of which rollouts | 0.17955 |
| of which validation | 0.012462 |
| of which sampling diagnostic | 0.0048334 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 1.139e-05 |
| steps per second while training | 6.9742 |
| seconds per rollout | 107.73 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb26_written_a_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 26 |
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
| lr warmup steps | 109 |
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
| validation passes (spacings that differ) | 26 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 108 |
| learning rate at the last step | 0 |
| log rows (one per step) | 1092 |
| first 10 training losses | 0.068424 0.066165 0.057869 0.059988 0.058374 0.055158 0.052348 0.055629 0.060028 0.05495 |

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
- training.num_epochs=26
- training.rollout_every=5
- training.lr_warmup_steps=109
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
- [a_all.md](a_all.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.20591 | 0.19942 |
| 252 | 5 | 0.28054 | 0.21104 |
| 462 | 10 | 0.253 | 0.33568 |
| 672 | 15 | 0.48921 | 0.50085 |
| 882 | 20 | 0.67771 | 0.60006 |
| 1092 | 25 | 0.80061 | 0.7969 |

</details>
