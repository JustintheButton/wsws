# pc_w_sb51_written_b_d90_s45

State: **completed**. Record made 2026-11-18 13:26:42 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_b_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | b_d90_s45.md |
| reply file sha256 | 03201b959b50a83d307a4a23251f35150bb866043f1c83956b23a8ac87c1f2a3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 739 / 1123 / 1374934 |
| written on top of | random_init |
| largest written value | 400 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1944 (after 42 steps) |
| best score | 0.94732 (after 1932 steps) |
| mean of the last 10 evaluations | 0.66151 |
| lowest of the last 10 evaluations | 0.23513 |
| last evaluation | 0.93653 (after 2142 steps) |
| score from training start positions, last evaluation | 0.95875 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.9 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.080794 / 0.0049476 |
| validation loss, first / lowest / last | 0.072942 / 0.0073154 / 0.0073622 |
| action error of the sampling diagnostic, last | 1276.2 |
| largest gradient norm | 2.4113 |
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
| started | 2026-11-18 12:16:34 UTC |
| ended | 2026-11-18 12:51:59 UTC |
| wall-clock time (hours) | 0.59041 |
| of which training steps | 0.10109 |
| of which rollouts | 0.45115 |
| of which validation | 0.027774 |
| of which sampling diagnostic | 0.010359 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.5881e-05 |
| steps per second while training | 5.8857 |
| seconds per rollout | 147.65 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_b_d90_s45 |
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
| first 10 training losses | 0.090627 0.088806 0.073514 0.089665 0.10063 0.10415 0.09192 0.08115 0.095626 0.075338 |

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
- [b_d90_s45.md](b_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1944 | 0.35587 |
| 252 | 5 | 0.23513 | 0.23944 |
| 462 | 10 | 0.29218 | 0.27447 |
| 672 | 15 | 0.34126 | 0.3921 |
| 882 | 20 | 0.51228 | 0.5105 |
| 1092 | 25 | 0.70907 | 0.76275 |
| 1302 | 30 | 0.87696 | 0.73053 |
| 1512 | 35 | 0.83173 | 0.83324 |
| 1722 | 40 | 0.93268 | 0.95043 |
| 1932 | 45 | 0.94732 | 0.85597 |
| 2142 | 50 | 0.93653 | 0.95875 |

</details>
