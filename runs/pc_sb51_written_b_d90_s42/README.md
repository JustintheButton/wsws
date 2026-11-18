# pc_sb51_written_b_d90_s42

State: **completed**. Record made 2026-11-18 05:25:44 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb51_written_b_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | b_checkpoints.md |
| reply file sha256 | e5237ea0df45ded375938a1bf557d107a3a090f448d62f8328a89255f18f7817 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 676 / 1809 / 1800262 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12348 (after 42 steps) |
| best score | 0.91584 (after 1722 steps) |
| mean of the last 10 evaluations | 0.63433 |
| lowest of the last 10 evaluations | 0.21422 |
| last evaluation | 0.83509 (after 2142 steps) |
| score from training start positions, last evaluation | 0.91192 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.9 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.039852 / 0.0055522 |
| validation loss, first / lowest / last | 0.039142 / 0.008143 / 0.0085925 |
| action error of the sampling diagnostic, last | 1001.2 |
| largest gradient norm | 8.5453 |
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
| started | 2026-11-18 04:51:02 UTC |
| ended | 2026-11-18 05:21:41 UTC |
| wall-clock time (hours) | 0.51096 |
| of which training steps | 0.088656 |
| of which rollouts | 0.38841 |
| of which validation | 0.024673 |
| of which sampling diagnostic | 0.0091922 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.424e-05 |
| steps per second while training | 6.7114 |
| seconds per rollout | 127.12 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb51_written_b_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.043588 0.0351 0.044815 0.046143 0.042367 0.032341 0.041373 0.04164 0.04869 0.038412 |

## Overrides on the command line

```
- training.seed=42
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
- [b_checkpoints.md](b_checkpoints.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12348 | 0.22135 |
| 252 | 5 | 0.24395 | 0.29964 |
| 462 | 10 | 0.21422 | 0.17596 |
| 672 | 15 | 0.40151 | 0.27737 |
| 882 | 20 | 0.52584 | 0.77969 |
| 1092 | 25 | 0.73488 | 0.81445 |
| 1302 | 30 | 0.77177 | 0.79415 |
| 1512 | 35 | 0.80942 | 0.89724 |
| 1722 | 40 | 0.91584 | 0.89019 |
| 1932 | 45 | 0.89074 | 0.94373 |
| 2142 | 50 | 0.83509 | 0.91192 |

</details>
