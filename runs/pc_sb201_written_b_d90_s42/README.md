# pc_sb201_written_b_d90_s42

State: **completed**. Record made 2026-11-18 17:27:09 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_b_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | b_checkpoints.md |
| reply file sha256 | e5237ea0df45ded375938a1bf557d107a3a090f448d62f8328a89255f18f7817 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 676 / 1809 / 1800262 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12332 (after 42 steps) |
| best score | 0.94403 (after 8442 steps) |
| mean of the last 10 evaluations | 0.90652 |
| lowest of the last 10 evaluations | 0.87707 |
| last evaluation | 0.94403 (after 8442 steps) |
| score from training start positions, last evaluation | 0.98247 |
| first reached 0.5 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.8 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.9 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.040292 / 0.0020485 |
| validation loss, first / lowest / last | 0.039703 / 0.0087318 / 0.015213 |
| action error of the sampling diagnostic, last | 196.92 |
| largest gradient norm | 9.4776 |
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
| started | 2026-11-18 15:46:18 UTC |
| ended | 2026-11-18 17:01:11 UTC |
| wall-clock time (hours) | 1.2482 |
| of which training steps | 0.27711 |
| of which rollouts | 0.86952 |
| of which validation | 0.075867 |
| of which sampling diagnostic | 0.025611 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.1084e-05 |
| steps per second while training | 8.4625 |
| seconds per rollout | 76.348 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_b_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.043588 0.0351 0.044894 0.046213 0.042462 0.032612 0.04119 0.041393 0.049217 0.03806 |

## Overrides on the command line

```
- training.seed=42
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
- [b_checkpoints.md](b_checkpoints.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12332 | 0.18524 |
| 252 | 5 | 0.24098 | 0.37585 |
| 462 | 10 | 0.25996 | 0.23847 |
| 672 | 15 | 0.35064 | 0.21805 |
| 882 | 20 | 0.43988 | 0.44614 |
| 1092 | 25 | 0.63632 | 0.62106 |
| 1302 | 30 | 0.72677 | 0.87667 |
| 1512 | 35 | 0.75855 | 0.82134 |
| 1722 | 40 | 0.83358 | 0.7891 |
| 1932 | 45 | 0.88222 | 0.94634 |
| 2142 | 50 | 0.8733 | 0.86179 |
| 2352 | 55 | 0.88799 | 0.99805 |
| 2562 | 60 | 0.9145 | 0.94566 |
| 2772 | 65 | 0.88438 | 0.96367 |
| 2982 | 70 | 0.84165 | 0.97071 |
| 3192 | 75 | 0.91828 | 0.97951 |
| 3402 | 80 | 0.87251 | 0.98977 |
| 3612 | 85 | 0.88572 | 0.88848 |
| 3822 | 90 | 0.92521 | 0.9657 |
| 4032 | 95 | 0.89552 | 0.97404 |
| 4242 | 100 | 0.88565 | 0.98192 |
| 4452 | 105 | 0.90548 | 0.9642 |
| 4662 | 110 | 0.86463 | 0.94459 |
| 4872 | 115 | 0.90263 | 0.97956 |
| 5082 | 120 | 0.8955 | 0.99752 |
| 5292 | 125 | 0.85818 | 0.96892 |
| 5502 | 130 | 0.88149 | 0.99449 |
| 5712 | 135 | 0.88319 | 0.99321 |
| 5922 | 140 | 0.91117 | 0.9779 |
| 6132 | 145 | 0.9013 | 0.9879 |
| 6342 | 150 | 0.89827 | 0.88461 |
| 6552 | 155 | 0.90138 | 0.96771 |
| 6762 | 160 | 0.90974 | 0.99502 |
| 6972 | 165 | 0.90599 | 0.99889 |
| 7182 | 170 | 0.91595 | 0.99259 |
| 7392 | 175 | 0.87707 | 0.99871 |
| 7602 | 180 | 0.91019 | 1 |
| 7812 | 185 | 0.88872 | 0.99617 |
| 8022 | 190 | 0.90825 | 1 |
| 8232 | 195 | 0.90385 | 0.98949 |
| 8442 | 200 | 0.94403 | 0.98247 |

</details>
