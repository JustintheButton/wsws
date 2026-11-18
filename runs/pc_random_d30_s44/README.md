# pc_random_d30_s44

State: **completed**. Record made 2026-11-18 02:25:24 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_random_d30_s44

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 30 |
| training seed | 44 |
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
| score at the first evaluation | 0.11804 (after 14 steps) |
| best score | 0.61784 (after 69314 steps) |
| mean of the last 10 evaluations | 0.51192 |
| lowest of the last 10 evaluations | 0.49324 |
| last evaluation | 0.5104 (after 207914 steps) |
| score from training start positions, last evaluation | 0.67502 |
| first reached 0.5 | 6314 steps (= epoch 150.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0081 / 3.7022e-05 |
| validation loss, first / lowest / last | 0.95675 / 0.015443 / 0.11333 |
| action error of the sampling diagnostic, last | 25.949 |
| largest gradient norm | 4.3114 |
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
| ended | 2026-11-18 02:01:09 UTC |
| wall-clock time (hours) | 13.639 |
| of which training steps | 8.4327 |
| of which rollouts | 2.3578 |
| of which validation | 0.35026 |
| of which sampling diagnostic | 0.80955 |
| of which checkpoints | 0.036359 |
| in no phase (start-up, pauses, restarts) | 1.6519 |
| steps per second while training | 6.9175 |
| seconds per rollout | 84.882 |
| restarts from a checkpoint | 1 |
| restart times | 2026-11-17 22:23:09 UTC |
| attempts counted by the queue | 2 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_random_d30_s44 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_random_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 1.0238 1.032 1.0322 1.0347 1.0269 1.0225 1.017 1.0063 0.99799 0.98706 |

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
| 14 | 0 | 0.11804 | 0.18343 |
| 2114 | 150 | 0.33597 | 0.37828 |
| 4214 | 300 | 0.49719 | 0.58739 |
| 6314 | 450 | 0.51783 | 0.83539 |
| 8414 | 600 | 0.51415 | 0.97854 |
| 10514 | 750 | 0.57407 | 0.76775 |
| 12614 | 900 | 0.5831 | 0.90931 |
| 14714 | 1050 | 0.59894 | 0.5414 |
| 16814 | 1200 | 0.54426 | 0.68532 |
| 18914 | 1350 | 0.53896 | 0.60403 |
| 21014 | 1500 | 0.59834 | 0.72807 |
| 23114 | 1650 | 0.55598 | 0.70208 |
| 25214 | 1800 | 0.56216 | 0.75604 |
| 27314 | 1950 | 0.59363 | 0.81323 |
| 29414 | 2100 | 0.61529 | 0.78978 |
| 31514 | 2250 | 0.54363 | 0.84206 |
| 33614 | 2400 | 0.57818 | 0.76793 |
| 35714 | 2550 | 0.59695 | 0.91742 |
| 37814 | 2700 | 0.51429 | 0.83572 |
| 39914 | 2850 | 0.6112 | 0.92744 |
| 42014 | 3000 | 0.61407 | 0.84385 |
| 44114 | 3150 | 0.55278 | 0.99294 |
| 46214 | 3300 | 0.60346 | 0.68409 |
| 48314 | 3450 | 0.57365 | 0.83238 |
| 50414 | 3600 | 0.53921 | 0.68739 |
| 52514 | 3750 | 0.57002 | 0.99881 |
| 54614 | 3900 | 0.54442 | 0.83192 |
| 56714 | 4050 | 0.55374 | 0.67247 |
| 58814 | 4200 | 0.5762 | 0.83831 |
| 60914 | 4350 | 0.59512 | 0.82304 |
| 63014 | 4500 | 0.57882 | 0.85745 |
| 65114 | 4650 | 0.56954 | 0.70053 |
| 67214 | 4800 | 0.5851 | 0.85778 |
| 69314 | 4950 | 0.61784 | 0.82466 |
| 71414 | 5100 | 0.57839 | 0.80061 |
| 73514 | 5250 | 0.57753 | 0.7018 |
| 75614 | 5400 | 0.59219 | 0.7017 |
| 77714 | 5550 | 0.57894 | 0.85341 |
| 79814 | 5700 | 0.53455 | 0.90409 |
| 81914 | 5850 | 0.56758 | 0.83887 |
| 84014 | 6000 | 0.56798 | 0.68887 |
| 86114 | 6150 | 0.58021 | 0.69542 |
| 88214 | 6300 | 0.51571 | 0.69967 |
| 90314 | 6450 | 0.55808 | 0.70716 |
| 92414 | 6600 | 0.55219 | 0.85829 |
| 94514 | 6750 | 0.57895 | 0.8572 |
| 96614 | 6900 | 0.55776 | 0.71397 |
| 98714 | 7050 | 0.53497 | 0.71377 |
| 100814 | 7200 | 0.54987 | 0.71133 |
| 102914 | 7350 | 0.53662 | 0.84806 |
| 105014 | 7500 | 0.55814 | 0.74148 |
| 107114 | 7650 | 0.56486 | 0.69694 |
| 109214 | 7800 | 0.55087 | 0.71263 |
| 111314 | 7950 | 0.55134 | 0.85764 |
| 113414 | 8100 | 0.53839 | 0.84231 |
| 115514 | 8250 | 0.56396 | 0.74336 |
| 117614 | 8400 | 0.55097 | 0.84539 |
| 119714 | 8550 | 0.56092 | 0.69789 |
| 121814 | 8700 | 0.58043 | 0.59933 |
| 123914 | 8850 | 0.52061 | 0.77528 |
| 126014 | 9000 | 0.50507 | 0.85648 |
| 128114 | 9150 | 0.5221 | 0.84036 |
| 130214 | 9300 | 0.53615 | 0.85802 |
| 132314 | 9450 | 0.5392 | 0.73315 |
| 134414 | 9600 | 0.56228 | 0.70388 |
| 136514 | 9750 | 0.54287 | 0.8534 |
| 138614 | 9900 | 0.52118 | 0.85587 |
| 140714 | 10050 | 0.53118 | 0.85132 |
| 142814 | 10200 | 0.53371 | 0.85675 |
| 144914 | 10350 | 0.55275 | 0.53666 |
| 147014 | 10500 | 0.50774 | 0.55731 |
| 149114 | 10650 | 0.55999 | 0.76072 |
| 151214 | 10800 | 0.5202 | 0.82183 |
| 153314 | 10950 | 0.53391 | 0.85228 |
| 155414 | 11100 | 0.51891 | 0.82929 |
| 157514 | 11250 | 0.56102 | 0.69391 |
| 159614 | 11400 | 0.55706 | 0.75264 |
| 161714 | 11550 | 0.51539 | 0.70001 |
| 163814 | 11700 | 0.56283 | 0.84691 |
| 165914 | 11850 | 0.53343 | 0.83695 |
| 168014 | 12000 | 0.52042 | 0.82414 |
| 170114 | 12150 | 0.55382 | 0.84946 |
| 172214 | 12300 | 0.55184 | 0.84792 |
| 174314 | 12450 | 0.55242 | 0.67302 |
| 176414 | 12600 | 0.5449 | 0.73611 |
| 178514 | 12750 | 0.53617 | 0.85296 |
| 180614 | 12900 | 0.5258 | 0.74153 |
| 182714 | 13050 | 0.55288 | 0.84323 |
| 184814 | 13200 | 0.5027 | 0.85492 |
| 186914 | 13350 | 0.51817 | 0.85272 |
| 189014 | 13500 | 0.54462 | 0.84885 |
| 191114 | 13650 | 0.50711 | 0.73598 |
| 193214 | 13800 | 0.51933 | 0.85586 |
| 195314 | 13950 | 0.50232 | 0.72683 |
| 197414 | 14100 | 0.51896 | 0.8372 |
| 199514 | 14250 | 0.50549 | 0.74645 |
| 201614 | 14400 | 0.50945 | 0.71886 |
| 203714 | 14550 | 0.49324 | 0.8553 |
| 205814 | 14700 | 0.50823 | 0.74403 |
| 207914 | 14850 | 0.5104 | 0.67502 |

</details>
