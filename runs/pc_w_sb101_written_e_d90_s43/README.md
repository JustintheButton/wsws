# pc_w_sb101_written_e_d90_s43

State: **completed**. Record made 2026-11-19 17:10:00 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_e_d90_s43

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1433 (after 42 steps) |
| best score | 0.96584 (after 4242 steps) |
| mean of the last 10 evaluations | 0.91109 |
| lowest of the last 10 evaluations | 0.85377 |
| last evaluation | 0.96584 (after 4242 steps) |
| score from training start positions, last evaluation | 0.97356 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.03731 / 0.0032832 |
| validation loss, first / lowest / last | 0.035813 / 0.0073999 / 0.008722 |
| action error of the sampling diagnostic, last | 420.3 |
| largest gradient norm | 110.28 |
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
| started | 2026-11-19 16:06:56 UTC |
| ended | 2026-11-19 16:45:30 UTC |
| wall-clock time (hours) | 0.64271 |
| of which training steps | 0.13099 |
| of which rollouts | 0.46387 |
| of which validation | 0.035847 |
| of which sampling diagnostic | 0.011965 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.6737e-05 |
| steps per second while training | 8.9959 |
| seconds per rollout | 79.52 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_e_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 101 |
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
| lr warmup steps | 424 |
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
| validation passes (spacings that differ) | 101 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 423 |
| learning rate at the last step | 0 |
| log rows (one per step) | 4242 |
| first 10 training losses | 0.024418 0.027278 0.031656 0.031391 0.031839 0.037249 0.041931 0.043726 0.032246 0.039969 |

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
- training.num_epochs=101
- training.rollout_every=5
- training.lr_warmup_steps=424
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
| 42 | 0 | 0.1433 | 0.11375 |
| 252 | 5 | 0.23951 | 0.23146 |
| 462 | 10 | 0.2606 | 0.37305 |
| 672 | 15 | 0.31395 | 0.33434 |
| 882 | 20 | 0.42656 | 0.36401 |
| 1092 | 25 | 0.47413 | 0.59198 |
| 1302 | 30 | 0.62269 | 0.8374 |
| 1512 | 35 | 0.7528 | 0.69621 |
| 1722 | 40 | 0.82925 | 0.94192 |
| 1932 | 45 | 0.87225 | 0.96198 |
| 2142 | 50 | 0.86839 | 0.9763 |
| 2352 | 55 | 0.88263 | 0.91382 |
| 2562 | 60 | 0.87199 | 0.93003 |
| 2772 | 65 | 0.85377 | 0.97437 |
| 2982 | 70 | 0.939 | 0.99257 |
| 3192 | 75 | 0.93899 | 0.99754 |
| 3402 | 80 | 0.89057 | 0.9496 |
| 3612 | 85 | 0.92982 | 0.94442 |
| 3822 | 90 | 0.90309 | 0.76152 |
| 4032 | 95 | 0.93516 | 0.87554 |
| 4242 | 100 | 0.96584 | 0.97356 |

</details>
