# pc_random_d30_s42

State: **completed**. Record made 2026-11-18 02:25:21 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_random_d30_s42

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 30 |
| training seed | 42 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11474 (after 14 steps) |
| best score | 0.62515 (after 63014 steps) |
| mean of the last 10 evaluations | 0.54638 |
| lowest of the last 10 evaluations | 0.51159 |
| last evaluation | 0.57016 (after 207914 steps) |
| score from training start positions, last evaluation | 0.86505 |
| first reached 0.5 | 6314 steps (= epoch 150.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0277 / 3.744e-05 |
| validation loss, first / lowest / last | 0.96134 / 0.01571 / 0.10666 |
| action error of the sampling diagnostic, last | 1.6363 |
| largest gradient norm | 4.573 |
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
| started | 2026-11-17 12:22:50 UTC |
| ended | 2026-11-18 02:01:05 UTC |
| wall-clock time (hours) | 13.638 |
| of which training steps | 8.4214 |
| of which rollouts | 2.3607 |
| of which validation | 0.35293 |
| of which sampling diagnostic | 0.81625 |
| of which checkpoints | 0.038691 |
| in no phase (start-up, pauses, restarts) | 1.6475 |
| steps per second while training | 6.9268 |
| seconds per rollout | 84.986 |
| restarts from a checkpoint | 1 |
| restart times | 2026-11-17 22:23:09 UTC |
| attempts counted by the queue | 2 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_random_d30_s42 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_random_d30_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 1.0519 1.0483 1.0507 1.0582 1.0515 1.0443 1.0362 1.0297 1.0228 1.0088 |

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
- [restarts.jsonl](restarts.jsonl)
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.11474 | 0.19517 |
| 2114 | 150 | 0.34513 | 0.23457 |
| 4214 | 300 | 0.49244 | 0.52386 |
| 6314 | 450 | 0.54087 | 0.77623 |
| 8414 | 600 | 0.5596 | 0.76874 |
| 10514 | 750 | 0.57176 | 0.78751 |
| 12614 | 900 | 0.55043 | 0.79371 |
| 14714 | 1050 | 0.62152 | 0.81585 |
| 16814 | 1200 | 0.51336 | 0.71194 |
| 18914 | 1350 | 0.58307 | 0.54571 |
| 21014 | 1500 | 0.58908 | 0.83998 |
| 23114 | 1650 | 0.56151 | 0.67641 |
| 25214 | 1800 | 0.57013 | 0.83641 |
| 27314 | 1950 | 0.6077 | 0.8608 |
| 29414 | 2100 | 0.51037 | 0.70643 |
| 31514 | 2250 | 0.56467 | 0.86096 |
| 33614 | 2400 | 0.58976 | 0.6757 |
| 35714 | 2550 | 0.5602 | 0.72364 |
| 37814 | 2700 | 0.56863 | 0.56174 |
| 39914 | 2850 | 0.59856 | 0.70836 |
| 42014 | 3000 | 0.59563 | 0.86253 |
| 44114 | 3150 | 0.57868 | 0.44098 |
| 46214 | 3300 | 0.57695 | 0.6958 |
| 48314 | 3450 | 0.60268 | 0.85491 |
| 50414 | 3600 | 0.59708 | 0.70835 |
| 52514 | 3750 | 0.5931 | 0.60336 |
| 54614 | 3900 | 0.61003 | 0.57804 |
| 56714 | 4050 | 0.60372 | 0.56906 |
| 58814 | 4200 | 0.56874 | 0.84891 |
| 60914 | 4350 | 0.59054 | 0.72758 |
| 63014 | 4500 | 0.62515 | 0.84863 |
| 65114 | 4650 | 0.61292 | 0.80512 |
| 67214 | 4800 | 0.62061 | 0.70306 |
| 69314 | 4950 | 0.59825 | 0.86475 |
| 71414 | 5100 | 0.56655 | 0.71526 |
| 73514 | 5250 | 0.55713 | 0.71889 |
| 75614 | 5400 | 0.59339 | 0.86342 |
| 77714 | 5550 | 0.54673 | 0.73055 |
| 79814 | 5700 | 0.58523 | 0.86389 |
| 81914 | 5850 | 0.60021 | 0.85654 |
| 84014 | 6000 | 0.5783 | 0.85676 |
| 86114 | 6150 | 0.5828 | 0.74169 |
| 88214 | 6300 | 0.60102 | 0.57903 |
| 90314 | 6450 | 0.57717 | 0.73238 |
| 92414 | 6600 | 0.56803 | 0.85607 |
| 94514 | 6750 | 0.59922 | 0.85758 |
| 96614 | 6900 | 0.57405 | 0.71563 |
| 98714 | 7050 | 0.56343 | 0.85736 |
| 100814 | 7200 | 0.60264 | 0.85952 |
| 102914 | 7350 | 0.58955 | 0.72923 |
| 105014 | 7500 | 0.59594 | 0.7352 |
| 107114 | 7650 | 0.56267 | 0.85705 |
| 109214 | 7800 | 0.5692 | 0.7226 |
| 111314 | 7950 | 0.54857 | 0.86505 |
| 113414 | 8100 | 0.58026 | 0.72731 |
| 115514 | 8250 | 0.58048 | 0.86254 |
| 117614 | 8400 | 0.57596 | 0.73181 |
| 119714 | 8550 | 0.5331 | 0.8589 |
| 121814 | 8700 | 0.59456 | 0.72454 |
| 123914 | 8850 | 0.58592 | 0.73043 |
| 126014 | 9000 | 0.58151 | 0.73037 |
| 128114 | 9150 | 0.57308 | 0.85705 |
| 130214 | 9300 | 0.58176 | 0.73655 |
| 132314 | 9450 | 0.57795 | 0.86433 |
| 134414 | 9600 | 0.58698 | 0.59629 |
| 136514 | 9750 | 0.58505 | 0.72987 |
| 138614 | 9900 | 0.54996 | 0.72694 |
| 140714 | 10050 | 0.58327 | 0.73086 |
| 142814 | 10200 | 0.53554 | 0.74578 |
| 144914 | 10350 | 0.54386 | 0.73112 |
| 147014 | 10500 | 0.58912 | 0.86005 |
| 149114 | 10650 | 0.51248 | 0.86415 |
| 151214 | 10800 | 0.5354 | 0.85585 |
| 153314 | 10950 | 0.55368 | 0.71919 |
| 155414 | 11100 | 0.57244 | 0.86285 |
| 157514 | 11250 | 0.58083 | 0.85029 |
| 159614 | 11400 | 0.57004 | 0.84192 |
| 161714 | 11550 | 0.55429 | 0.85426 |
| 163814 | 11700 | 0.5543 | 0.86323 |
| 165914 | 11850 | 0.5756 | 0.74348 |
| 168014 | 12000 | 0.57744 | 0.8587 |
| 170114 | 12150 | 0.53662 | 0.80522 |
| 172214 | 12300 | 0.55785 | 0.86203 |
| 174314 | 12450 | 0.55747 | 0.8636 |
| 176414 | 12600 | 0.51546 | 0.80888 |
| 178514 | 12750 | 0.56007 | 0.85971 |
| 180614 | 12900 | 0.53696 | 0.85365 |
| 182714 | 13050 | 0.5481 | 0.86314 |
| 184814 | 13200 | 0.55175 | 0.86143 |
| 186914 | 13350 | 0.55161 | 0.8077 |
| 189014 | 13500 | 0.53231 | 0.86505 |
| 191114 | 13650 | 0.55365 | 0.85649 |
| 193214 | 13800 | 0.54868 | 0.81013 |
| 195314 | 13950 | 0.54419 | 0.86468 |
| 197414 | 14100 | 0.54553 | 0.8559 |
| 199514 | 14250 | 0.51159 | 0.85775 |
| 201614 | 14400 | 0.55871 | 0.80669 |
| 203714 | 14550 | 0.54934 | 0.85282 |
| 205814 | 14700 | 0.54961 | 0.80237 |
| 207914 | 14850 | 0.57016 | 0.86505 |

</details>
