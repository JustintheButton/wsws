# pc_w_written_fm_d30_s42

State: **completed**. Record made 2026-11-21 19:49:19 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_fm_d30_s42

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | fm_d30_s42.md |
| reply file sha256 | 1f8c38c1b9fec50e0dc24c28f027c21289e9df9f3d94548046312db3da35de36 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 491 / 667 / 382548 |
| written on top of | random_init |
| largest written value | 1 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1197 (after 14 steps) |
| best score | 0.64022 (after 44114 steps) |
| mean of the last 10 evaluations | 0.56468 |
| lowest of the last 10 evaluations | 0.55272 |
| last evaluation | 0.56102 (after 207914 steps) |
| score from training start positions, last evaluation | 0.53193 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.24435 / 3.6287e-05 |
| validation loss, first / lowest / last | 0.24457 / 0.015228 / 0.087577 |
| action error of the sampling diagnostic, last | 1.4402 |
| largest gradient norm | 1.6127 |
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
| started | 2026-11-21 06:22:16 UTC |
| ended | 2026-11-21 19:20:02 UTC |
| wall-clock time (hours) | 12.963 |
| of which training steps | 9.0661 |
| of which rollouts | 2.5633 |
| of which validation | 0.39173 |
| of which sampling diagnostic | 0.89718 |
| of which checkpoints | 0.037355 |
| in no phase (start-up, pauses, restarts) | 0.0071269 |
| steps per second while training | 6.4342 |
| seconds per rollout | 92.279 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d30_s42 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d30_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
| training demonstrations (max_train_episodes) | 30 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 15000 |
| batch size | 256 |
| evaluation every (epochs) | 150 |
| checkpoint every (epochs) | 150 |
| keep the last checkpoint | yes |
| validation every (epochs) | 30 |
| sampling diagnostic every (epochs) | 15 |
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
| validation every | 420 steps (30 epochs of 14 steps) |
| validation passes (spacings that differ) | 500 / 0 |
| evaluation every | 2100 steps (150 epochs of 14 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (15 epochs of 14 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.24241 0.2426 0.25059 0.24969 0.24621 0.23728 0.24159 0.24727 0.2493 0.23651 |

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
- task.dataset.max_train_episodes=30
- training.num_epochs=15000
- training.rollout_every=150
- training.checkpoint_every=150
- training.val_every=30
- training.sample_every=15
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [fm_d30_s42.md](fm_d30_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.1197 | 0.20328 |
| 2114 | 150 | 0.54051 | 0.29374 |
| 4214 | 300 | 0.59258 | 0.55258 |
| 6314 | 450 | 0.57873 | 0.68279 |
| 8414 | 600 | 0.6013 | 0.70489 |
| 10514 | 750 | 0.58424 | 0.67751 |
| 12614 | 900 | 0.59686 | 0.67685 |
| 14714 | 1050 | 0.57892 | 0.53015 |
| 16814 | 1200 | 0.55898 | 0.53042 |
| 18914 | 1350 | 0.55815 | 0.41631 |
| 21014 | 1500 | 0.63919 | 0.55444 |
| 23114 | 1650 | 0.593 | 0.53746 |
| 25214 | 1800 | 0.63676 | 0.52997 |
| 27314 | 1950 | 0.6218 | 0.69675 |
| 29414 | 2100 | 0.6046 | 0.36544 |
| 31514 | 2250 | 0.59568 | 0.53623 |
| 33614 | 2400 | 0.59579 | 0.55428 |
| 35714 | 2550 | 0.61454 | 0.38554 |
| 37814 | 2700 | 0.54908 | 0.53966 |
| 39914 | 2850 | 0.59061 | 0.68503 |
| 42014 | 3000 | 0.61195 | 0.68979 |
| 44114 | 3150 | 0.64022 | 0.51542 |
| 46214 | 3300 | 0.57529 | 0.39707 |
| 48314 | 3450 | 0.62876 | 0.53804 |
| 50414 | 3600 | 0.61377 | 0.60732 |
| 52514 | 3750 | 0.62485 | 0.56353 |
| 54614 | 3900 | 0.6123 | 0.39373 |
| 56714 | 4050 | 0.62593 | 0.63673 |
| 58814 | 4200 | 0.59683 | 0.39646 |
| 60914 | 4350 | 0.6219 | 0.51842 |
| 63014 | 4500 | 0.61532 | 0.39088 |
| 65114 | 4650 | 0.58595 | 0.53275 |
| 67214 | 4800 | 0.57904 | 0.53767 |
| 69314 | 4950 | 0.59609 | 0.67526 |
| 71414 | 5100 | 0.58121 | 0.54863 |
| 73514 | 5250 | 0.56957 | 0.54349 |
| 75614 | 5400 | 0.56949 | 0.3556 |
| 77714 | 5550 | 0.61156 | 0.53211 |
| 79814 | 5700 | 0.63753 | 0.51823 |
| 81914 | 5850 | 0.60433 | 0.40423 |
| 84014 | 6000 | 0.59301 | 0.53363 |
| 86114 | 6150 | 0.58062 | 0.64046 |
| 88214 | 6300 | 0.61047 | 0.65483 |
| 90314 | 6450 | 0.62379 | 0.54641 |
| 92414 | 6600 | 0.60962 | 0.52797 |
| 94514 | 6750 | 0.57544 | 0.53541 |
| 96614 | 6900 | 0.61252 | 0.52821 |
| 98714 | 7050 | 0.54133 | 0.64301 |
| 100814 | 7200 | 0.58199 | 0.52132 |
| 102914 | 7350 | 0.60428 | 0.65571 |
| 105014 | 7500 | 0.63748 | 0.51682 |
| 107114 | 7650 | 0.61202 | 0.42585 |
| 109214 | 7800 | 0.59813 | 0.53543 |
| 111314 | 7950 | 0.62933 | 0.53414 |
| 113414 | 8100 | 0.59648 | 0.51508 |
| 115514 | 8250 | 0.59784 | 0.52488 |
| 117614 | 8400 | 0.59026 | 0.41037 |
| 119714 | 8550 | 0.5917 | 0.50719 |
| 121814 | 8700 | 0.63737 | 0.50496 |
| 123914 | 8850 | 0.59716 | 0.42653 |
| 126014 | 9000 | 0.59834 | 0.52412 |
| 128114 | 9150 | 0.60094 | 0.52265 |
| 130214 | 9300 | 0.59567 | 0.53372 |
| 132314 | 9450 | 0.59314 | 0.53404 |
| 134414 | 9600 | 0.57903 | 0.52928 |
| 136514 | 9750 | 0.58432 | 0.41742 |
| 138614 | 9900 | 0.58242 | 0.50951 |
| 140714 | 10050 | 0.60357 | 0.42752 |
| 142814 | 10200 | 0.61122 | 0.51546 |
| 144914 | 10350 | 0.57295 | 0.53354 |
| 147014 | 10500 | 0.56236 | 0.5313 |
| 149114 | 10650 | 0.60305 | 0.5075 |
| 151214 | 10800 | 0.5975 | 0.50513 |
| 153314 | 10950 | 0.58202 | 0.68537 |
| 155414 | 11100 | 0.54419 | 0.68861 |
| 157514 | 11250 | 0.56503 | 0.52473 |
| 159614 | 11400 | 0.60156 | 0.6952 |
| 161714 | 11550 | 0.59661 | 0.52885 |
| 163814 | 11700 | 0.5714 | 0.52813 |
| 165914 | 11850 | 0.59442 | 0.68846 |
| 168014 | 12000 | 0.59999 | 0.52299 |
| 170114 | 12150 | 0.58535 | 0.52458 |
| 172214 | 12300 | 0.58031 | 0.52397 |
| 174314 | 12450 | 0.56155 | 0.53238 |
| 176414 | 12600 | 0.59229 | 0.5304 |
| 178514 | 12750 | 0.58469 | 0.52841 |
| 180614 | 12900 | 0.57161 | 0.53166 |
| 182714 | 13050 | 0.55177 | 0.52856 |
| 184814 | 13200 | 0.58487 | 0.53043 |
| 186914 | 13350 | 0.58151 | 0.53444 |
| 189014 | 13500 | 0.55916 | 0.53025 |
| 191114 | 13650 | 0.55564 | 0.52619 |
| 193214 | 13800 | 0.55877 | 0.53453 |
| 195314 | 13950 | 0.58877 | 0.53454 |
| 197414 | 14100 | 0.55641 | 0.46138 |
| 199514 | 14250 | 0.5733 | 0.53151 |
| 201614 | 14400 | 0.55272 | 0.53003 |
| 203714 | 14550 | 0.56499 | 0.53461 |
| 205814 | 14700 | 0.57606 | 0.53196 |
| 207914 | 14850 | 0.56102 | 0.53193 |

</details>
