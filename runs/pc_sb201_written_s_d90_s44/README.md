# pc_sb201_written_s_d90_s44

State: **completed**. Record made 2026-11-19 22:10:41 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_s_d90_s44

## What was run

|  |  |
|---|---|
| condition | statistics start on zeros (baseline, no language model): built by code/pusht/stats_start.py from the training demonstrations' mean and covariance, every other weight 0 |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | s_stats_d90.md |
| reply file sha256 | 1994fa9973be06768bef490c1d2e65c91c7f0a8a1a8f7e5bff1e6810041a7ce8 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 765 / 2484 / 2779 |
| written on top of | zero |
| largest written value | 2e+05 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.095547 (after 42 steps) |
| best score | 0.24884 (after 4872 steps) |
| mean of the last 10 evaluations | 0.20169 |
| lowest of the last 10 evaluations | 0.17664 |
| last evaluation | 0.19739 (after 8442 steps) |
| score from training start positions, last evaluation | 0.1478 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.087182 / 0.02961 |
| validation loss, first / lowest / last | 0.090644 / 0.02892 / 0.029812 |
| action error of the sampling diagnostic, last | 10937 |
| largest gradient norm | 1638.1 |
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
| started | 2026-11-19 20:24:46 UTC |
| ended | 2026-11-19 21:39:57 UTC |
| wall-clock time (hours) | 1.2529 |
| of which training steps | 0.23673 |
| of which rollouts | 0.92404 |
| of which validation | 0.066569 |
| of which sampling diagnostic | 0.025512 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.3592e-05 |
| steps per second while training | 9.9058 |
| seconds per rollout | 81.135 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_s_d90_s44 |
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
| first 10 training losses | 0.094375 0.09249 0.084427 0.085025 0.088553 0.087141 0.08045 0.082894 0.082733 0.081951 |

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
- [s_stats_d90.md](s_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.095547 | 0.11457 |
| 252 | 5 | 0.10453 | 0.13614 |
| 462 | 10 | 0.11348 | 0.12131 |
| 672 | 15 | 0.12815 | 0.18691 |
| 882 | 20 | 0.10237 | 0.16809 |
| 1092 | 25 | 0.14498 | 0.14755 |
| 1302 | 30 | 0.14658 | 0.24677 |
| 1512 | 35 | 0.19165 | 0.22748 |
| 1722 | 40 | 0.15179 | 0.27286 |
| 1932 | 45 | 0.17518 | 0.17302 |
| 2142 | 50 | 0.21029 | 0.26447 |
| 2352 | 55 | 0.15556 | 0.22109 |
| 2562 | 60 | 0.17097 | 0.21914 |
| 2772 | 65 | 0.19281 | 0.25094 |
| 2982 | 70 | 0.17027 | 0.15119 |
| 3192 | 75 | 0.19077 | 0.21417 |
| 3402 | 80 | 0.16457 | 0.18032 |
| 3612 | 85 | 0.18786 | 0.23658 |
| 3822 | 90 | 0.18297 | 0.21241 |
| 4032 | 95 | 0.19773 | 0.20377 |
| 4242 | 100 | 0.1909 | 0.1984 |
| 4452 | 105 | 0.17891 | 0.14128 |
| 4662 | 110 | 0.22714 | 0.27862 |
| 4872 | 115 | 0.24884 | 0.44502 |
| 5082 | 120 | 0.20408 | 0.27587 |
| 5292 | 125 | 0.2057 | 0.27626 |
| 5502 | 130 | 0.19641 | 0.21126 |
| 5712 | 135 | 0.20862 | 0.3188 |
| 5922 | 140 | 0.21826 | 0.16868 |
| 6132 | 145 | 0.14872 | 0.20198 |
| 6342 | 150 | 0.17527 | 0.19016 |
| 6552 | 155 | 0.22505 | 0.38486 |
| 6762 | 160 | 0.17664 | 0.2672 |
| 6972 | 165 | 0.2018 | 0.29686 |
| 7182 | 170 | 0.19884 | 0.19244 |
| 7392 | 175 | 0.19698 | 0.28553 |
| 7602 | 180 | 0.2105 | 0.17109 |
| 7812 | 185 | 0.20571 | 0.13212 |
| 8022 | 190 | 0.2167 | 0.25268 |
| 8232 | 195 | 0.18731 | 0.23316 |
| 8442 | 200 | 0.19739 | 0.1478 |

</details>
