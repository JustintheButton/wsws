# pc_sb201_written_sr_d90_s46

State: **completed**. Record made 2026-11-20 09:22:19 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_sr_d90_s46

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | sr_stats_d90.md |
| reply file sha256 | 097a567f58e2499e1a23953d4bcfe35865c52cc16bf73b64f0356328b1867bd1 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 804 / 2523 / 475135 |
| written on top of | random_init |
| largest written value | 1928.8 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10717 (after 42 steps) |
| best score | 0.96591 (after 5082 steps) |
| mean of the last 10 evaluations | 0.91102 |
| lowest of the last 10 evaluations | 0.88831 |
| last evaluation | 0.91257 (after 8442 steps) |
| score from training start positions, last evaluation | 0.96276 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.087921 / 0.002474 |
| validation loss, first / lowest / last | 0.086345 / 0.0080704 / 0.011188 |
| action error of the sampling diagnostic, last | 312.75 |
| largest gradient norm | 838.6 |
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
| started | 2026-11-20 07:35:16 UTC |
| ended | 2026-11-20 09:11:36 UTC |
| wall-clock time (hours) | 1.6056 |
| of which training steps | 0.29986 |
| of which rollouts | 1.1918 |
| of which validation | 0.083205 |
| of which sampling diagnostic | 0.030578 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00011334 |
| steps per second while training | 7.8203 |
| seconds per rollout | 104.65 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_sr_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.086557 0.085608 0.089817 0.076856 0.087902 0.089996 0.087754 0.086336 0.087995 0.090525 |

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
- [sr_stats_d90.md](sr_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10717 | 0.17703 |
| 252 | 5 | 0.11276 | 0.20703 |
| 462 | 10 | 0.21029 | 0.31251 |
| 672 | 15 | 0.29269 | 0.39914 |
| 882 | 20 | 0.28476 | 0.34877 |
| 1092 | 25 | 0.33157 | 0.49295 |
| 1302 | 30 | 0.44351 | 0.51377 |
| 1512 | 35 | 0.63298 | 0.65024 |
| 1722 | 40 | 0.71795 | 0.67964 |
| 1932 | 45 | 0.78972 | 0.90479 |
| 2142 | 50 | 0.84103 | 0.79379 |
| 2352 | 55 | 0.88355 | 0.92515 |
| 2562 | 60 | 0.90522 | 0.86479 |
| 2772 | 65 | 0.89159 | 0.95018 |
| 2982 | 70 | 0.9505 | 0.94464 |
| 3192 | 75 | 0.90329 | 0.98242 |
| 3402 | 80 | 0.94391 | 0.96372 |
| 3612 | 85 | 0.94054 | 0.84995 |
| 3822 | 90 | 0.90116 | 0.98066 |
| 4032 | 95 | 0.93153 | 0.96389 |
| 4242 | 100 | 0.93022 | 0.96559 |
| 4452 | 105 | 0.9077 | 0.99126 |
| 4662 | 110 | 0.91602 | 0.92734 |
| 4872 | 115 | 0.89229 | 0.96619 |
| 5082 | 120 | 0.96591 | 0.99142 |
| 5292 | 125 | 0.89073 | 0.98514 |
| 5502 | 130 | 0.94161 | 0.99171 |
| 5712 | 135 | 0.92432 | 0.98773 |
| 5922 | 140 | 0.96206 | 0.91864 |
| 6132 | 145 | 0.87245 | 0.99765 |
| 6342 | 150 | 0.9025 | 0.99487 |
| 6552 | 155 | 0.92969 | 0.97748 |
| 6762 | 160 | 0.92131 | 0.922 |
| 6972 | 165 | 0.88831 | 0.84347 |
| 7182 | 170 | 0.941 | 0.99413 |
| 7392 | 175 | 0.90033 | 0.84355 |
| 7602 | 180 | 0.90169 | 0.97275 |
| 7812 | 185 | 0.90665 | 0.97661 |
| 8022 | 190 | 0.91127 | 0.90729 |
| 8232 | 195 | 0.8974 | 0.99484 |
| 8442 | 200 | 0.91257 | 0.96276 |

</details>
