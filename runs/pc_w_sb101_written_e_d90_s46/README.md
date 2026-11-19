# pc_w_sb101_written_e_d90_s46

State: **completed**. Record made 2026-11-19 18:10:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_e_d90_s46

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.31219 (after 42 steps) |
| best score | 0.8351 (after 3402 steps) |
| mean of the last 10 evaluations | 0.74963 |
| lowest of the last 10 evaluations | 0.6175 |
| last evaluation | 0.81679 (after 4242 steps) |
| score from training start positions, last evaluation | 0.95785 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.019974 / 0.004053 |
| validation loss, first / lowest / last | 0.019925 / 0.0060521 / 0.0060576 |
| action error of the sampling diagnostic, last | 822.06 |
| largest gradient norm | 2.0984 |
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
| started | 2026-11-19 16:53:00 UTC |
| ended | 2026-11-19 17:31:18 UTC |
| wall-clock time (hours) | 0.63825 |
| of which training steps | 0.13449 |
| of which rollouts | 0.45661 |
| of which validation | 0.035158 |
| of which sampling diagnostic | 0.011947 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.6817e-05 |
| steps per second while training | 8.7616 |
| seconds per rollout | 78.276 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_e_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.015851 0.021323 0.020056 0.018478 0.019761 0.021301 0.021076 0.017126 0.020314 0.022388 |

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
- [e_d90_s46.md](e_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.31219 | 0.39185 |
| 252 | 5 | 0.25857 | 0.466 |
| 462 | 10 | 0.34251 | 0.38514 |
| 672 | 15 | 0.33266 | 0.54839 |
| 882 | 20 | 0.29287 | 0.3866 |
| 1092 | 25 | 0.34404 | 0.34126 |
| 1302 | 30 | 0.37984 | 0.45793 |
| 1512 | 35 | 0.38796 | 0.51051 |
| 1722 | 40 | 0.52056 | 0.44022 |
| 1932 | 45 | 0.56183 | 0.5256 |
| 2142 | 50 | 0.59123 | 0.68006 |
| 2352 | 55 | 0.6175 | 0.82145 |
| 2562 | 60 | 0.73069 | 0.71862 |
| 2772 | 65 | 0.67715 | 0.75042 |
| 2982 | 70 | 0.72829 | 0.77873 |
| 3192 | 75 | 0.75248 | 0.92182 |
| 3402 | 80 | 0.8351 | 0.85084 |
| 3612 | 85 | 0.8083 | 0.77097 |
| 3822 | 90 | 0.77364 | 0.81054 |
| 4032 | 95 | 0.75632 | 0.85736 |
| 4242 | 100 | 0.81679 | 0.95785 |

</details>
