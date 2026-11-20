# pc_sb201_written_sr_d90_s45

State: **completed**. Record made 2026-11-20 09:22:19 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_sr_d90_s45

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 45 |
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
| score at the first evaluation | 0.094242 (after 42 steps) |
| best score | 0.94862 (after 4872 steps) |
| mean of the last 10 evaluations | 0.91077 |
| lowest of the last 10 evaluations | 0.88725 |
| last evaluation | 0.90932 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99517 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.088014 / 0.0027162 |
| validation loss, first / lowest / last | 0.084332 / 0.0078999 / 0.011358 |
| action error of the sampling diagnostic, last | 368.89 |
| largest gradient norm | 1305.1 |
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
| started | 2026-11-20 07:25:49 UTC |
| ended | 2026-11-20 09:00:38 UTC |
| wall-clock time (hours) | 1.5803 |
| of which training steps | 0.30642 |
| of which rollouts | 1.1571 |
| of which validation | 0.085108 |
| of which sampling diagnostic | 0.03163 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.0001152 |
| steps per second while training | 7.6528 |
| seconds per rollout | 101.6 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_sr_d90_s45 |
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
| first 10 training losses | 0.093837 0.090167 0.08866 0.091161 0.094206 0.096738 0.087026 0.086183 0.099118 0.087844 |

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
- [sr_stats_d90.md](sr_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.094242 | 0.12709 |
| 252 | 5 | 0.11057 | 0.1539 |
| 462 | 10 | 0.17188 | 0.26404 |
| 672 | 15 | 0.30788 | 0.23074 |
| 882 | 20 | 0.33789 | 0.41295 |
| 1092 | 25 | 0.41957 | 0.48469 |
| 1302 | 30 | 0.44286 | 0.44738 |
| 1512 | 35 | 0.617 | 0.50958 |
| 1722 | 40 | 0.71103 | 0.75359 |
| 1932 | 45 | 0.79285 | 0.8055 |
| 2142 | 50 | 0.8421 | 0.88148 |
| 2352 | 55 | 0.8373 | 0.9398 |
| 2562 | 60 | 0.86042 | 0.96231 |
| 2772 | 65 | 0.89313 | 0.95609 |
| 2982 | 70 | 0.93551 | 0.80854 |
| 3192 | 75 | 0.92547 | 0.9789 |
| 3402 | 80 | 0.93875 | 0.99159 |
| 3612 | 85 | 0.9285 | 0.9825 |
| 3822 | 90 | 0.93768 | 0.98734 |
| 4032 | 95 | 0.93993 | 0.95339 |
| 4242 | 100 | 0.88338 | 0.92987 |
| 4452 | 105 | 0.92267 | 0.94597 |
| 4662 | 110 | 0.91941 | 0.9816 |
| 4872 | 115 | 0.94862 | 0.99271 |
| 5082 | 120 | 0.92574 | 0.99557 |
| 5292 | 125 | 0.92126 | 0.98952 |
| 5502 | 130 | 0.92248 | 0.98081 |
| 5712 | 135 | 0.94189 | 0.97139 |
| 5922 | 140 | 0.94581 | 0.99044 |
| 6132 | 145 | 0.89552 | 0.98737 |
| 6342 | 150 | 0.88989 | 0.98225 |
| 6552 | 155 | 0.93071 | 0.99177 |
| 6762 | 160 | 0.91126 | 0.98733 |
| 6972 | 165 | 0.91002 | 0.99058 |
| 7182 | 170 | 0.91954 | 0.99696 |
| 7392 | 175 | 0.88725 | 0.99003 |
| 7602 | 180 | 0.91177 | 0.83691 |
| 7812 | 185 | 0.93323 | 0.99403 |
| 8022 | 190 | 0.90412 | 0.95586 |
| 8232 | 195 | 0.89048 | 0.95444 |
| 8442 | 200 | 0.90932 | 0.99517 |

</details>
