# pc_w_sb51_written_c_d90_s45

State: **completed**. Record made 2026-11-19 04:38:33 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_c_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | c_d90_s45.md |
| reply file sha256 | 6fd04cd6ac1fcf5a365980c90f7d7561ff639cf2500199f83bae8912928188af |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 773 / 1223 / 58529247 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12848 (after 42 steps) |
| best score | 0.85875 (after 2142 steps) |
| mean of the last 10 evaluations | 0.55027 |
| lowest of the last 10 evaluations | 0.23931 |
| last evaluation | 0.85875 (after 2142 steps) |
| score from training start positions, last evaluation | 0.90391 |
| first reached 0.5 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.8 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.03761 / 0.0059432 |
| validation loss, first / lowest / last | 0.032953 / 0.0076098 / 0.0077072 |
| action error of the sampling diagnostic, last | 1705.5 |
| largest gradient norm | 9.1416 |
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
| started | 2026-11-19 03:46:12 UTC |
| ended | 2026-11-19 04:25:55 UTC |
| wall-clock time (hours) | 0.66184 |
| of which training steps | 0.11491 |
| of which rollouts | 0.50324 |
| of which validation | 0.031746 |
| of which sampling diagnostic | 0.011919 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 3.2061e-05 |
| steps per second while training | 5.1779 |
| seconds per rollout | 164.7 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_c_d90_s45 |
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
| first 10 training losses | 0.04386 0.042072 0.040316 0.038145 0.044111 0.050713 0.044833 0.039442 0.049023 0.040212 |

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
- [c_d90_s45.md](c_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12848 | 0.1942 |
| 252 | 5 | 0.23931 | 0.14964 |
| 462 | 10 | 0.28369 | 0.30504 |
| 672 | 15 | 0.3547 | 0.33035 |
| 882 | 20 | 0.37976 | 0.49756 |
| 1092 | 25 | 0.50406 | 0.45898 |
| 1302 | 30 | 0.61435 | 0.65096 |
| 1512 | 35 | 0.65712 | 0.76019 |
| 1722 | 40 | 0.79576 | 0.75478 |
| 1932 | 45 | 0.81521 | 0.89654 |
| 2142 | 50 | 0.85875 | 0.90391 |

</details>
