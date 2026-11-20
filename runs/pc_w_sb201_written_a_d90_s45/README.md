# pc_w_sb201_written_a_d90_s45

State: **completed**. Record made 2026-11-20 04:21:31 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_a_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | a_d90_s45.md |
| reply file sha256 | e9e7417baec415b1bdf94cb5852ab5dd15f66990958409f86015c52115cd3a09 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 539 / 539 / 57092820 |
| written on top of | random_init |
| largest written value | 3 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12417 (after 42 steps) |
| best score | 0.93647 (after 4662 steps) |
| mean of the last 10 evaluations | 0.91043 |
| lowest of the last 10 evaluations | 0.89452 |
| last evaluation | 0.90194 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99358 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| first reached 0.9 | 3822 steps (= epoch 91 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.22265 / 0.0026049 |
| validation loss, first / lowest / last | 0.21731 / 0.0082809 / 0.013391 |
| action error of the sampling diagnostic, last | 408.98 |
| largest gradient norm | 6.3261 |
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
| started | 2026-11-20 02:33:18 UTC |
| ended | 2026-11-20 03:48:22 UTC |
| wall-clock time (hours) | 1.251 |
| of which training steps | 0.24125 |
| of which rollouts | 0.92082 |
| of which validation | 0.065585 |
| of which sampling diagnostic | 0.023253 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.4539e-05 |
| steps per second while training | 9.7202 |
| seconds per rollout | 80.852 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_a_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 201 |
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
| lr warmup steps | 500 |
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
| validation passes (spacings that differ) | 201 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 8442 |
| first 10 training losses | 0.23032 0.22555 0.22911 0.22951 0.2282 0.23453 0.22495 0.22282 0.2327 0.22478 |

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
- training.num_epochs=201
- training.rollout_every=5
- training.lr_warmup_steps=500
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
- [a_d90_s45.md](a_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12417 | 0.13695 |
| 252 | 5 | 0.15345 | 0.1687 |
| 462 | 10 | 0.24646 | 0.22299 |
| 672 | 15 | 0.26296 | 0.36704 |
| 882 | 20 | 0.28257 | 0.31762 |
| 1092 | 25 | 0.35127 | 0.46804 |
| 1302 | 30 | 0.39334 | 0.45954 |
| 1512 | 35 | 0.41084 | 0.4814 |
| 1722 | 40 | 0.46602 | 0.70782 |
| 1932 | 45 | 0.48673 | 0.74655 |
| 2142 | 50 | 0.63358 | 0.70383 |
| 2352 | 55 | 0.69232 | 0.7159 |
| 2562 | 60 | 0.78783 | 0.7189 |
| 2772 | 65 | 0.79945 | 0.8081 |
| 2982 | 70 | 0.87799 | 0.87698 |
| 3192 | 75 | 0.85956 | 0.87771 |
| 3402 | 80 | 0.87657 | 0.93986 |
| 3612 | 85 | 0.89366 | 0.94716 |
| 3822 | 90 | 0.91544 | 0.97224 |
| 4032 | 95 | 0.90245 | 0.92177 |
| 4242 | 100 | 0.933 | 0.9526 |
| 4452 | 105 | 0.90092 | 0.975 |
| 4662 | 110 | 0.93647 | 0.96664 |
| 4872 | 115 | 0.92163 | 0.98858 |
| 5082 | 120 | 0.92319 | 0.96923 |
| 5292 | 125 | 0.92145 | 0.98581 |
| 5502 | 130 | 0.89734 | 0.98634 |
| 5712 | 135 | 0.91877 | 0.99201 |
| 5922 | 140 | 0.91145 | 0.79118 |
| 6132 | 145 | 0.88543 | 0.98562 |
| 6342 | 150 | 0.92004 | 0.92846 |
| 6552 | 155 | 0.90909 | 0.98957 |
| 6762 | 160 | 0.89452 | 0.98756 |
| 6972 | 165 | 0.91122 | 0.9844 |
| 7182 | 170 | 0.92072 | 0.98365 |
| 7392 | 175 | 0.91376 | 0.98118 |
| 7602 | 180 | 0.91083 | 0.87928 |
| 7812 | 185 | 0.89525 | 0.86784 |
| 8022 | 190 | 0.92153 | 1 |
| 8232 | 195 | 0.92548 | 0.97296 |
| 8442 | 200 | 0.90194 | 0.99358 |

</details>
