# pc_w_sb51_written_e_d90_s46

State: **completed**. Record made 2026-11-18 15:26:55 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_e_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | e_d90_s46.md |
| reply file sha256 | 614a2bf284213c49eb52e2f07865385253328a6ce1516b5be3e82b950100eeea |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 3242 / 3587 / 17569309 |
| written on top of | random_init |
| largest written value | 2145.1 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.32805 (after 42 steps) |
| best score | 0.53017 (after 1932 steps) |
| mean of the last 10 evaluations | 0.38145 |
| lowest of the last 10 evaluations | 0.29617 |
| last evaluation | 0.48162 (after 2142 steps) |
| score from training start positions, last evaluation | 0.64145 |
| first reached 0.5 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.019813 / 0.0052831 |
| validation loss, first / lowest / last | 0.019635 / 0.0063983 / 0.0065769 |
| action error of the sampling diagnostic, last | 1188.7 |
| largest gradient norm | 2.0477 |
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
| started | 2026-11-18 14:10:41 UTC |
| ended | 2026-11-18 14:29:51 UTC |
| wall-clock time (hours) | 0.31941 |
| of which training steps | 0.058418 |
| of which rollouts | 0.23859 |
| of which validation | 0.016129 |
| of which sampling diagnostic | 0.0062448 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.2251e-05 |
| steps per second while training | 10.185 |
| seconds per rollout | 78.086 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_e_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.015851 0.021323 0.020034 0.018402 0.01979 0.0213 0.021095 0.017168 0.020458 0.022328 |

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
- [e_d90_s46.md](e_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.32805 | 0.39624 |
| 252 | 5 | 0.29617 | 0.4984 |
| 462 | 10 | 0.34345 | 0.44027 |
| 672 | 15 | 0.30694 | 0.54972 |
| 882 | 20 | 0.30155 | 0.40301 |
| 1092 | 25 | 0.34205 | 0.3754 |
| 1302 | 30 | 0.31314 | 0.47743 |
| 1512 | 35 | 0.40835 | 0.45806 |
| 1722 | 40 | 0.49101 | 0.46444 |
| 1932 | 45 | 0.53017 | 0.65926 |
| 2142 | 50 | 0.48162 | 0.64145 |

</details>
