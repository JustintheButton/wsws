# pc_random_d30_s43

State: **completed**. Record made 2026-11-18 02:25:22 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_random_d30_s43

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 30 |
| training seed | 43 |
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
| score at the first evaluation | 0.12811 (after 14 steps) |
| best score | 0.65285 (after 111314 steps) |
| mean of the last 10 evaluations | 0.59752 |
| lowest of the last 10 evaluations | 0.57171 |
| last evaluation | 0.57596 (after 207914 steps) |
| score from training start positions, last evaluation | 0.56746 |
| first reached 0.5 | 6314 steps (= epoch 150.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.98172 / 3.4437e-05 |
| validation loss, first / lowest / last | 0.94164 / 0.015883 / 0.1052 |
| action error of the sampling diagnostic, last | 15.209 |
| largest gradient norm | 4.381 |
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
| of which training steps | 8.4205 |
| of which rollouts | 2.3714 |
| of which validation | 0.34455 |
| of which sampling diagnostic | 0.81152 |
| of which checkpoints | 0.035488 |
| in no phase (start-up, pauses, restarts) | 1.655 |
| steps per second while training | 6.9275 |
| seconds per rollout | 85.372 |
| restarts from a checkpoint | 1 |
| restart times | 2026-11-17 22:23:09 UTC |
| attempts counted by the queue | 2 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_random_d30_s43 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_random_d30_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.99795 1.0051 1.0037 0.99539 0.99461 0.98891 0.98024 0.97915 0.97088 0.97331 |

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
| 14 | 0 | 0.12811 | 0.16296 |
| 2114 | 150 | 0.33618 | 0.20488 |
| 4214 | 300 | 0.49539 | 0.788 |
| 6314 | 450 | 0.53185 | 0.77984 |
| 8414 | 600 | 0.54021 | 0.76569 |
| 10514 | 750 | 0.49567 | 0.7332 |
| 12614 | 900 | 0.52786 | 0.83854 |
| 14714 | 1050 | 0.47804 | 0.92142 |
| 16814 | 1200 | 0.48265 | 0.663 |
| 18914 | 1350 | 0.52152 | 0.94818 |
| 21014 | 1500 | 0.54019 | 0.69521 |
| 23114 | 1650 | 0.54834 | 0.69832 |
| 25214 | 1800 | 0.56302 | 0.59849 |
| 27314 | 1950 | 0.5703 | 0.98469 |
| 29414 | 2100 | 0.59248 | 0.69357 |
| 31514 | 2250 | 0.58243 | 0.75093 |
| 33614 | 2400 | 0.56091 | 0.81735 |
| 35714 | 2550 | 0.58678 | 0.75425 |
| 37814 | 2700 | 0.56091 | 0.6957 |
| 39914 | 2850 | 0.57947 | 0.83088 |
| 42014 | 3000 | 0.57448 | 0.69912 |
| 44114 | 3150 | 0.59814 | 0.75371 |
| 46214 | 3300 | 0.59804 | 0.69927 |
| 48314 | 3450 | 0.64111 | 0.69594 |
| 50414 | 3600 | 0.60628 | 0.6895 |
| 52514 | 3750 | 0.57932 | 0.82794 |
| 54614 | 3900 | 0.58905 | 0.69808 |
| 56714 | 4050 | 0.62373 | 0.69749 |
| 58814 | 4200 | 0.57229 | 0.69467 |
| 60914 | 4350 | 0.6341 | 0.82941 |
| 63014 | 4500 | 0.61 | 0.69902 |
| 65114 | 4650 | 0.61188 | 0.69927 |
| 67214 | 4800 | 0.57499 | 0.67227 |
| 69314 | 4950 | 0.63152 | 0.69668 |
| 71414 | 5100 | 0.63033 | 0.83256 |
| 73514 | 5250 | 0.63528 | 0.69494 |
| 75614 | 5400 | 0.62473 | 0.68903 |
| 77714 | 5550 | 0.61758 | 0.69508 |
| 79814 | 5700 | 0.63366 | 0.69716 |
| 81914 | 5850 | 0.62911 | 0.69927 |
| 84014 | 6000 | 0.59427 | 0.69927 |
| 86114 | 6150 | 0.61069 | 0.69875 |
| 88214 | 6300 | 0.62997 | 0.69214 |
| 90314 | 6450 | 0.60563 | 0.61817 |
| 92414 | 6600 | 0.62653 | 0.69814 |
| 94514 | 6750 | 0.63293 | 0.69512 |
| 96614 | 6900 | 0.62652 | 0.69508 |
| 98714 | 7050 | 0.63784 | 0.69804 |
| 100814 | 7200 | 0.60184 | 0.68977 |
| 102914 | 7350 | 0.6087 | 0.69018 |
| 105014 | 7500 | 0.62996 | 0.69749 |
| 107114 | 7650 | 0.6143 | 0.69175 |
| 109214 | 7800 | 0.61796 | 0.6953 |
| 111314 | 7950 | 0.65285 | 0.69516 |
| 113414 | 8100 | 0.63386 | 0.78681 |
| 115514 | 8250 | 0.6234 | 0.69887 |
| 117614 | 8400 | 0.6207 | 0.6946 |
| 119714 | 8550 | 0.61049 | 0.69592 |
| 121814 | 8700 | 0.63368 | 0.69301 |
| 123914 | 8850 | 0.60468 | 0.69383 |
| 126014 | 9000 | 0.61398 | 0.69589 |
| 128114 | 9150 | 0.62446 | 0.69282 |
| 130214 | 9300 | 0.62137 | 0.69451 |
| 132314 | 9450 | 0.61969 | 0.6985 |
| 134414 | 9600 | 0.61529 | 0.67473 |
| 136514 | 9750 | 0.6177 | 0.78568 |
| 138614 | 9900 | 0.60288 | 0.69141 |
| 140714 | 10050 | 0.63598 | 0.70104 |
| 142814 | 10200 | 0.64444 | 0.6882 |
| 144914 | 10350 | 0.61505 | 0.72503 |
| 147014 | 10500 | 0.61374 | 0.69311 |
| 149114 | 10650 | 0.62034 | 0.69814 |
| 151214 | 10800 | 0.59044 | 0.68687 |
| 153314 | 10950 | 0.60388 | 0.6928 |
| 155414 | 11100 | 0.64068 | 0.69202 |
| 157514 | 11250 | 0.63369 | 0.69651 |
| 159614 | 11400 | 0.61169 | 0.69283 |
| 161714 | 11550 | 0.63426 | 0.66038 |
| 163814 | 11700 | 0.60478 | 0.78822 |
| 165914 | 11850 | 0.61831 | 0.69665 |
| 168014 | 12000 | 0.60413 | 0.69755 |
| 170114 | 12150 | 0.5972 | 0.70095 |
| 172214 | 12300 | 0.60814 | 0.79043 |
| 174314 | 12450 | 0.61348 | 0.70081 |
| 176414 | 12600 | 0.64541 | 0.69412 |
| 178514 | 12750 | 0.60562 | 0.69744 |
| 180614 | 12900 | 0.62307 | 0.6947 |
| 182714 | 13050 | 0.60432 | 0.66692 |
| 184814 | 13200 | 0.60659 | 0.64677 |
| 186914 | 13350 | 0.5902 | 0.5529 |
| 189014 | 13500 | 0.59986 | 0.78018 |
| 191114 | 13650 | 0.59993 | 0.69168 |
| 193214 | 13800 | 0.61239 | 0.69001 |
| 195314 | 13950 | 0.57171 | 0.65172 |
| 197414 | 14100 | 0.60415 | 0.68355 |
| 199514 | 14250 | 0.62083 | 0.57299 |
| 201614 | 14400 | 0.58735 | 0.56326 |
| 203714 | 14550 | 0.60931 | 0.56603 |
| 205814 | 14700 | 0.59375 | 0.5533 |
| 207914 | 14850 | 0.57596 | 0.56746 |

</details>
