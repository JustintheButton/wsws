# pc_w_sb26_written_a_d90_s43

State: **completed**. Record made 2026-11-19 04:38:33 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb26_written_a_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | a_d90_s43.md |
| reply file sha256 | d35e6f91398e6f19800097ec9f02ff1c6be25d0f2d1ba8589f78cc7cefe0a304 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1812 / 1974 / 3189114 |
| written on top of | random_init |
| largest written value | 800 |
| statements with errors | 0 |
| gradient steps done / planned | 1092 / 1092 |
| epochs done / planned | 26 / 26 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.22188 (after 42 steps) |
| best score | 0.82363 (after 882 steps) |
| mean of the last 10 evaluations | 0.53116 |
| lowest of the last 10 evaluations | 0.22188 |
| last evaluation | 0.77919 (after 1092 steps) |
| score from training start positions, last evaluation | 0.81698 |
| first reached 0.5 | 672 steps (= epoch 16 of a 90-demonstration run) |
| first reached 0.8 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 6 |
| training loss, first epoch / last epoch | 0.026648 / 0.005221 |
| validation loss, first / lowest / last | 0.021956 / 0.0077079 / 0.007776 |
| action error of the sampling diagnostic, last | 819.07 |
| largest gradient norm | 7.6593 |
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
| started | 2026-11-19 04:18:48 UTC |
| ended | 2026-11-19 04:32:51 UTC |
| wall-clock time (hours) | 0.23429 |
| of which training steps | 0.043992 |
| of which rollouts | 0.17367 |
| of which validation | 0.011892 |
| of which sampling diagnostic | 0.0047261 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 1.4802e-05 |
| steps per second while training | 6.8952 |
| seconds per rollout | 104.2 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb26_written_a_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.020162 0.024148 0.031844 0.028866 0.033513 0.031979 0.03683 0.028043 0.025773 0.030518 |

## Overrides on the command line

```
- training.seed=43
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
- [a_d90_s43.md](a_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.22188 | 0.30315 |
| 252 | 5 | 0.28142 | 0.30056 |
| 462 | 10 | 0.44195 | 0.47213 |
| 672 | 15 | 0.63886 | 0.71377 |
| 882 | 20 | 0.82363 | 0.88873 |
| 1092 | 25 | 0.77919 | 0.81698 |

</details>
