# pc_w_sb201_written_b_d90_s44

State: **completed**. Record made 2026-11-19 16:09:52 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_b_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | b_d90_s44.md |
| reply file sha256 | d079f57b5f5c648c413894d83b27bb1e163a1be33741f999ffcc0a0382d64fde |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 738 / 900 / 5216146 |
| written on top of | random_init |
| largest written value | 440 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.18197 (after 42 steps) |
| best score | 0.95043 (after 6132 steps) |
| mean of the last 10 evaluations | 0.90447 |
| lowest of the last 10 evaluations | 0.85801 |
| last evaluation | 0.91119 (after 8442 steps) |
| score from training start positions, last evaluation | 0.9241 |
| first reached 0.5 | 672 steps (= epoch 16 of a 90-demonstration run) |
| first reached 0.8 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.9 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.091386 / 0.0024265 |
| validation loss, first / lowest / last | 0.090394 / 0.007888 / 0.011874 |
| action error of the sampling diagnostic, last | 324.77 |
| largest gradient norm | 1.9008 |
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
| started | 2026-11-19 14:51:21 UTC |
| ended | 2026-11-19 16:06:29 UTC |
| wall-clock time (hours) | 1.2523 |
| of which training steps | 0.2309 |
| of which rollouts | 0.93405 |
| of which validation | 0.063876 |
| of which sampling diagnostic | 0.023358 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.3894e-05 |
| steps per second while training | 10.156 |
| seconds per rollout | 82.014 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_b_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.10641 0.10877 0.094221 0.09847 0.099759 0.094328 0.08321 0.088474 0.10375 0.085497 |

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
- [b_d90_s44.md](b_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.18197 | 0.15895 |
| 252 | 5 | 0.23412 | 0.28991 |
| 462 | 10 | 0.33186 | 0.38962 |
| 672 | 15 | 0.53899 | 0.48363 |
| 882 | 20 | 0.69029 | 0.65045 |
| 1092 | 25 | 0.81218 | 0.87007 |
| 1302 | 30 | 0.81892 | 0.94937 |
| 1512 | 35 | 0.88916 | 0.96085 |
| 1722 | 40 | 0.87182 | 0.93292 |
| 1932 | 45 | 0.89369 | 0.91423 |
| 2142 | 50 | 0.90285 | 0.95329 |
| 2352 | 55 | 0.90506 | 0.96084 |
| 2562 | 60 | 0.87073 | 0.98239 |
| 2772 | 65 | 0.89239 | 0.96094 |
| 2982 | 70 | 0.85876 | 0.97825 |
| 3192 | 75 | 0.90362 | 0.98633 |
| 3402 | 80 | 0.88891 | 0.87678 |
| 3612 | 85 | 0.90745 | 0.98657 |
| 3822 | 90 | 0.89999 | 0.93549 |
| 4032 | 95 | 0.91645 | 0.97509 |
| 4242 | 100 | 0.89804 | 0.98453 |
| 4452 | 105 | 0.92494 | 0.98395 |
| 4662 | 110 | 0.92401 | 0.96579 |
| 4872 | 115 | 0.91009 | 0.89923 |
| 5082 | 120 | 0.88257 | 0.98949 |
| 5292 | 125 | 0.92979 | 0.9895 |
| 5502 | 130 | 0.90994 | 0.97681 |
| 5712 | 135 | 0.92778 | 0.99019 |
| 5922 | 140 | 0.93043 | 0.98748 |
| 6132 | 145 | 0.95043 | 0.99602 |
| 6342 | 150 | 0.9072 | 0.96939 |
| 6552 | 155 | 0.89625 | 0.99135 |
| 6762 | 160 | 0.93425 | 0.92599 |
| 6972 | 165 | 0.93249 | 0.99476 |
| 7182 | 170 | 0.91488 | 0.87458 |
| 7392 | 175 | 0.91145 | 0.9909 |
| 7602 | 180 | 0.90861 | 0.96805 |
| 7812 | 185 | 0.88546 | 0.98288 |
| 8022 | 190 | 0.89209 | 0.99106 |
| 8232 | 195 | 0.85801 | 0.99432 |
| 8442 | 200 | 0.91119 | 0.9241 |

</details>
