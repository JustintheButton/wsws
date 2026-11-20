# pc_w_sb201_written_cl_d90_s45

State: **completed**. Record made 2026-11-20 03:21:23 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_cl_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | cl_d90_s45.md |
| reply file sha256 | e3c9c4bbf12fb4389f3176c0c64b4e84e979ee86a1030481d197b5044b8260e2 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 650 / 1779 / 2525827 |
| written on top of | random_init |
| largest written value | 10000 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11394 (after 42 steps) |
| best score | 0.93428 (after 6762 steps) |
| mean of the last 10 evaluations | 0.87475 |
| lowest of the last 10 evaluations | 0.84611 |
| last evaluation | 0.88411 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99037 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| first reached 0.9 | 3822 steps (= epoch 91 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.088486 / 0.002213 |
| validation loss, first / lowest / last | 0.075179 / 0.0083794 / 0.017479 |
| action error of the sampling diagnostic, last | 283.87 |
| largest gradient norm | 15.95 |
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
| started | 2026-11-20 01:14:11 UTC |
| ended | 2026-11-20 02:45:53 UTC |
| wall-clock time (hours) | 1.5284 |
| of which training steps | 0.28291 |
| of which rollouts | 1.1389 |
| of which validation | 0.078245 |
| of which sampling diagnostic | 0.028176 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.8584e-05 |
| steps per second while training | 8.2889 |
| seconds per rollout | 100 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_cl_d90_s45 |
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
| first 10 training losses | 0.10644 0.10135 0.089049 0.095075 0.10917 0.11295 0.10217 0.088182 0.11191 0.08869 |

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
- [cl_d90_s45.md](cl_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11394 | 0.2123 |
| 252 | 5 | 0.19621 | 0.21084 |
| 462 | 10 | 0.31653 | 0.29342 |
| 672 | 15 | 0.29098 | 0.28148 |
| 882 | 20 | 0.29491 | 0.27295 |
| 1092 | 25 | 0.29751 | 0.46064 |
| 1302 | 30 | 0.27547 | 0.41442 |
| 1512 | 35 | 0.3072 | 0.28562 |
| 1722 | 40 | 0.33383 | 0.64218 |
| 1932 | 45 | 0.42962 | 0.4808 |
| 2142 | 50 | 0.6576 | 0.7086 |
| 2352 | 55 | 0.71756 | 0.88336 |
| 2562 | 60 | 0.80631 | 0.81839 |
| 2772 | 65 | 0.78552 | 0.77784 |
| 2982 | 70 | 0.85263 | 0.97105 |
| 3192 | 75 | 0.86115 | 0.90366 |
| 3402 | 80 | 0.82869 | 0.97048 |
| 3612 | 85 | 0.86785 | 0.95377 |
| 3822 | 90 | 0.93202 | 0.95296 |
| 4032 | 95 | 0.8771 | 0.97863 |
| 4242 | 100 | 0.85065 | 0.97673 |
| 4452 | 105 | 0.85563 | 0.98858 |
| 4662 | 110 | 0.89971 | 0.98874 |
| 4872 | 115 | 0.84684 | 0.79841 |
| 5082 | 120 | 0.89902 | 0.82868 |
| 5292 | 125 | 0.92488 | 0.89792 |
| 5502 | 130 | 0.88431 | 0.81681 |
| 5712 | 135 | 0.89064 | 0.83039 |
| 5922 | 140 | 0.90968 | 0.98264 |
| 6132 | 145 | 0.88271 | 0.98921 |
| 6342 | 150 | 0.8557 | 0.83967 |
| 6552 | 155 | 0.86639 | 0.99066 |
| 6762 | 160 | 0.93428 | 0.82386 |
| 6972 | 165 | 0.87924 | 0.98636 |
| 7182 | 170 | 0.86395 | 0.99653 |
| 7392 | 175 | 0.84611 | 0.93437 |
| 7602 | 180 | 0.87076 | 0.93838 |
| 7812 | 185 | 0.87925 | 0.98575 |
| 8022 | 190 | 0.85 | 0.91639 |
| 8232 | 195 | 0.87339 | 0.9856 |
| 8442 | 200 | 0.88411 | 0.99037 |

</details>
