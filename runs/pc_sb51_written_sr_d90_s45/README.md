# pc_sb51_written_sr_d90_s45

State: **completed**. Record made 2026-11-20 01:21:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb51_written_sr_d90_s45

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | sr_stats_d90.md |
| reply file sha256 | 097a567f58e2499e1a23953d4bcfe35865c52cc16bf73b64f0356328b1867bd1 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 804 / 2523 / 475135 |
| written on top of | random_init |
| largest written value | 1928.8 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.09451 (after 42 steps) |
| best score | 0.82434 (after 1722 steps) |
| mean of the last 10 evaluations | 0.52851 |
| lowest of the last 10 evaluations | 0.15103 |
| last evaluation | 0.82313 (after 2142 steps) |
| score from training start positions, last evaluation | 0.934 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.09016 / 0.0060806 |
| validation loss, first / lowest / last | 0.087339 / 0.007692 / 0.0077704 |
| action error of the sampling diagnostic, last | 1610.7 |
| largest gradient norm | 853.15 |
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
| started | 2026-11-20 00:12:37 UTC |
| ended | 2026-11-20 00:31:36 UTC |
| wall-clock time (hours) | 0.31637 |
| of which training steps | 0.061819 |
| of which rollouts | 0.23142 |
| of which validation | 0.016861 |
| of which sampling diagnostic | 0.0062522 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.2692e-05 |
| steps per second while training | 9.6249 |
| seconds per rollout | 75.736 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb51_written_sr_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 51 |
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
| lr warmup steps | 214 |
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
| validation passes (spacings that differ) | 51 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 213 |
| learning rate at the last step | 0 |
| log rows (one per step) | 2142 |
| first 10 training losses | 0.093837 0.090167 0.090274 0.094319 0.09731 0.1013 0.089351 0.091111 0.10186 0.091995 |

## Overrides on the command line

```
- training.seed=45
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- training.num_epochs=51
- training.rollout_every=5
- training.lr_warmup_steps=214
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
- [sr_stats_d90.md](sr_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.09451 | 0.12505 |
| 252 | 5 | 0.15103 | 0.20132 |
| 462 | 10 | 0.2352 | 0.27295 |
| 672 | 15 | 0.29827 | 0.28496 |
| 882 | 20 | 0.3381 | 0.40254 |
| 1092 | 25 | 0.45988 | 0.49922 |
| 1302 | 30 | 0.63652 | 0.50663 |
| 1512 | 35 | 0.76008 | 0.88987 |
| 1722 | 40 | 0.82434 | 0.69531 |
| 1932 | 45 | 0.75857 | 0.82401 |
| 2142 | 50 | 0.82313 | 0.934 |

</details>
