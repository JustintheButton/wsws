# pc_w_sb201_written_a_d90_s43

State: **completed**. Record made 2026-11-19 12:59:26 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_a_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | a_d90_s43.md |
| reply file sha256 | d35e6f91398e6f19800097ec9f02ff1c6be25d0f2d1ba8589f78cc7cefe0a304 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1812 / 1974 / 3189114 |
| written on top of | random_init |
| largest written value | 800 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.15641 (after 42 steps) |
| best score | 0.95663 (after 2982 steps) |
| mean of the last 10 evaluations | 0.90419 |
| lowest of the last 10 evaluations | 0.88908 |
| last evaluation | 0.92459 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99529 |
| first reached 0.5 | 672 steps (= epoch 16 of a 90-demonstration run) |
| first reached 0.8 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.9 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.028958 / 0.0012387 |
| validation loss, first / lowest / last | 0.026388 / 0.0082276 / 0.02269 |
| action error of the sampling diagnostic, last | 46.335 |
| largest gradient norm | 6.0052 |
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
| started | 2026-11-19 07:11:27 UTC |
| ended | 2026-11-19 12:07:24 UTC |
| wall-clock time (hours) | 4.9324 |
| of which training steps | 3.3651 |
| of which rollouts | 1.4404 |
| of which validation | 0.092879 |
| of which sampling diagnostic | 0.033871 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010282 |
| steps per second while training | 0.69685 |
| seconds per rollout | 126.47 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_a_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.020162 0.024148 0.031916 0.029095 0.034099 0.03256 0.037708 0.028239 0.026277 0.032051 |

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
- [a_d90_s43.md](a_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.15641 | 0.13234 |
| 252 | 5 | 0.29349 | 0.40857 |
| 462 | 10 | 0.38888 | 0.49707 |
| 672 | 15 | 0.65422 | 0.57004 |
| 882 | 20 | 0.76046 | 0.87204 |
| 1092 | 25 | 0.74845 | 0.95533 |
| 1302 | 30 | 0.89483 | 0.95658 |
| 1512 | 35 | 0.87376 | 0.93205 |
| 1722 | 40 | 0.85732 | 0.95207 |
| 1932 | 45 | 0.82327 | 0.98278 |
| 2142 | 50 | 0.91803 | 0.98528 |
| 2352 | 55 | 0.90336 | 0.98087 |
| 2562 | 60 | 0.88436 | 0.98771 |
| 2772 | 65 | 0.8938 | 0.99486 |
| 2982 | 70 | 0.95663 | 0.985 |
| 3192 | 75 | 0.92427 | 0.8424 |
| 3402 | 80 | 0.90903 | 0.9893 |
| 3612 | 85 | 0.90325 | 0.98079 |
| 3822 | 90 | 0.92791 | 0.99255 |
| 4032 | 95 | 0.91101 | 0.98244 |
| 4242 | 100 | 0.95115 | 0.98873 |
| 4452 | 105 | 0.9147 | 0.88061 |
| 4662 | 110 | 0.89992 | 0.91632 |
| 4872 | 115 | 0.9149 | 0.99431 |
| 5082 | 120 | 0.88814 | 0.84685 |
| 5292 | 125 | 0.88277 | 0.99287 |
| 5502 | 130 | 0.92885 | 0.99718 |
| 5712 | 135 | 0.88585 | 0.84045 |
| 5922 | 140 | 0.91727 | 0.98976 |
| 6132 | 145 | 0.894 | 0.99116 |
| 6342 | 150 | 0.88664 | 0.97676 |
| 6552 | 155 | 0.90435 | 0.98985 |
| 6762 | 160 | 0.88991 | 0.98519 |
| 6972 | 165 | 0.89575 | 0.97532 |
| 7182 | 170 | 0.88908 | 0.83691 |
| 7392 | 175 | 0.89798 | 0.98985 |
| 7602 | 180 | 0.90893 | 0.99972 |
| 7812 | 185 | 0.89909 | 0.99371 |
| 8022 | 190 | 0.92105 | 0.86589 |
| 8232 | 195 | 0.91119 | 0.86268 |
| 8442 | 200 | 0.92459 | 0.99529 |

</details>
