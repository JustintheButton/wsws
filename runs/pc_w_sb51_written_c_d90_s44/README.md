# pc_w_sb51_written_c_d90_s44

State: **completed**. Record made 2026-11-18 21:27:38 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_c_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | c_d90_s44.md |
| reply file sha256 | d551b86d1300e14495069ed268dfddc0debe8b47c64c061a2bdc570c882e6ac6 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 586 / 675 / 583438 |
| written on top of | random_init |
| largest written value | 20 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.13743 (after 42 steps) |
| best score | 0.81644 (after 2142 steps) |
| mean of the last 10 evaluations | 0.47556 |
| lowest of the last 10 evaluations | 0.21822 |
| last evaluation | 0.81644 (after 2142 steps) |
| score from training start positions, last evaluation | 0.89916 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.11014 / 0.0068608 |
| validation loss, first / lowest / last | 0.10246 / 0.0087616 / 0.0089827 |
| action error of the sampling diagnostic, last | 1731.3 |
| largest gradient norm | 4.6351 |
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
| started | 2026-11-18 20:01:07 UTC |
| ended | 2026-11-18 20:39:18 UTC |
| wall-clock time (hours) | 0.63638 |
| of which training steps | 0.11045 |
| of which rollouts | 0.48361 |
| of which validation | 0.030912 |
| of which sampling diagnostic | 0.011385 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.3084e-05 |
| steps per second while training | 5.3871 |
| seconds per rollout | 158.27 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_c_d90_s44 |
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
| first 10 training losses | 0.13226 0.1311 0.11922 0.12056 0.12425 0.12236 0.11148 0.11604 0.1138 0.11438 |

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
- [c_d90_s44.md](c_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.13743 | 0.24184 |
| 252 | 5 | 0.21822 | 0.20912 |
| 462 | 10 | 0.2581 | 0.49276 |
| 672 | 15 | 0.26137 | 0.31452 |
| 882 | 20 | 0.24046 | 0.20677 |
| 1092 | 25 | 0.31471 | 0.30752 |
| 1302 | 30 | 0.50982 | 0.39579 |
| 1512 | 35 | 0.64514 | 0.71578 |
| 1722 | 40 | 0.75442 | 0.76391 |
| 1932 | 45 | 0.73696 | 0.80524 |
| 2142 | 50 | 0.81644 | 0.89916 |

</details>
