# pc_w_sb26_written_e_d90_s43

State: **completed**. Record made 2026-11-18 14:26:49 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb26_written_e_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | e_d90_s43.md |
| reply file sha256 | 2473a5be0a1642404a7b96adf3d9a64f37fb17742ed444dd40b9235d303a3103 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1248 / 2031 / 1777295 |
| written on top of | random_init |
| largest written value | 22 |
| statements with errors | 0 |
| gradient steps done / planned | 1092 / 1092 |
| epochs done / planned | 26 / 26 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.16399 (after 42 steps) |
| best score | 0.43612 (after 1092 steps) |
| mean of the last 10 evaluations | 0.30962 |
| lowest of the last 10 evaluations | 0.16399 |
| last evaluation | 0.43612 (after 1092 steps) |
| score from training start positions, last evaluation | 0.41914 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 6 |
| training loss, first epoch / last epoch | 0.043756 / 0.0088024 |
| validation loss, first / lowest / last | 0.037464 / 0.009494 / 0.00951 |
| action error of the sampling diagnostic, last | 1767.9 |
| largest gradient norm | 131.4 |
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
| started | 2026-11-18 13:29:39 UTC |
| ended | 2026-11-18 13:48:34 UTC |
| wall-clock time (hours) | 0.31537 |
| of which training steps | 0.052807 |
| of which rollouts | 0.24191 |
| of which validation | 0.014834 |
| of which sampling diagnostic | 0.0058033 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 1.218e-05 |
| steps per second while training | 5.7442 |
| seconds per rollout | 145.15 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb26_written_e_d90_s43 |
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
| first 10 training losses | 0.024418 0.027278 0.037619 0.035413 0.037436 0.043843 0.049647 0.053362 0.040415 0.056814 |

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
- [e_d90_s43.md](e_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.16399 | 0.10785 |
| 252 | 5 | 0.24969 | 0.20207 |
| 462 | 10 | 0.28819 | 0.31392 |
| 672 | 15 | 0.30272 | 0.30869 |
| 882 | 20 | 0.41698 | 0.44094 |
| 1092 | 25 | 0.43612 | 0.41914 |

</details>
