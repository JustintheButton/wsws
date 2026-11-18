# pc_sb51_written_b_d90_s44

State: **completed**. Record made 2026-11-18 08:26:03 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb51_written_b_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 44 |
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
| score at the first evaluation | 0.16862 (after 42 steps) |
| best score | 0.91421 (after 1512 steps) |
| mean of the last 10 evaluations | 0.64485 |
| lowest of the last 10 evaluations | 0.19834 |
| last evaluation | 0.88441 (after 2142 steps) |
| score from training start positions, last evaluation | 0.96097 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.9 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.040117 / 0.0053382 |
| validation loss, first / lowest / last | 0.040715 / 0.008362 / 0.0086076 |
| action error of the sampling diagnostic, last | 1225.2 |
| largest gradient norm | 13.768 |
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
| started | 2026-11-18 07:07:41 UTC |
| ended | 2026-11-18 07:27:07 UTC |
| wall-clock time (hours) | 0.324 |
| of which training steps | 0.068295 |
| of which rollouts | 0.23085 |
| of which validation | 0.018564 |
| of which sampling diagnostic | 0.006264 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.2913e-05 |
| steps per second while training | 8.7121 |
| seconds per rollout | 75.551 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb51_written_b_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.04533 0.044081 0.037797 0.040669 0.043101 0.042577 0.036357 0.038839 0.043198 0.037266 |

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
| 42 | 0 | 0.16862 | 0.24316 |
| 252 | 5 | 0.19834 | 0.25484 |
| 462 | 10 | 0.21936 | 0.30202 |
| 672 | 15 | 0.42347 | 0.49609 |
| 882 | 20 | 0.57205 | 0.42608 |
| 1092 | 25 | 0.68384 | 0.84739 |
| 1302 | 30 | 0.79689 | 0.93582 |
| 1512 | 35 | 0.91421 | 0.97966 |
| 1722 | 40 | 0.8844 | 0.91498 |
| 1932 | 45 | 0.87157 | 0.94631 |
| 2142 | 50 | 0.88441 | 0.96097 |

</details>
