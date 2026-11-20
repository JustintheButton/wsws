# pc_w_written_d_d30_s43

State: **completed**. Record made 2026-11-20 22:24:53 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_d_d30_s43

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 30 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | d_d30_s43.md |
| reply file sha256 | 55df01c11adc10db1bfddd4ebdebdfa65fe390d1fb116a4481a3e334db194896 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 317 / 317 / 202560 |
| written on top of | random_init |
| largest written value | 4 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10019 (after 14 steps) |
| best score | 0.71114 (after 37814 steps) |
| mean of the last 10 evaluations | 0.59892 |
| lowest of the last 10 evaluations | 0.56078 |
| last evaluation | 0.61538 (after 207914 steps) |
| score from training start positions, last evaluation | 0.69924 |
| first reached 0.5 | 4214 steps (= epoch 100.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.26015 / 2.1713e-05 |
| validation loss, first / lowest / last | 0.26127 / 0.015866 / 0.097606 |
| action error of the sampling diagnostic, last | 14.59 |
| largest gradient norm | 13.183 |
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
| started | 2026-11-20 09:00:53 UTC |
| ended | 2026-11-20 21:34:17 UTC |
| wall-clock time (hours) | 12.557 |
| of which training steps | 8.1052 |
| of which rollouts | 3.2367 |
| of which validation | 0.35504 |
| of which sampling diagnostic | 0.8152 |
| of which checkpoints | 0.036821 |
| in no phase (start-up, pauses, restarts) | 0.0076225 |
| steps per second while training | 7.197 |
| seconds per rollout | 116.52 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_d_d30_s43 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_d_d30_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.23117 0.24281 0.26742 0.25434 0.26351 0.26762 0.30104 0.28368 0.23477 0.26001 |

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
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [d_d30_s43.md](d_d30_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.10019 | 0.1488 |
| 2114 | 150 | 0.34895 | 0.43078 |
| 4214 | 300 | 0.58783 | 0.75458 |
| 6314 | 450 | 0.63112 | 0.73731 |
| 8414 | 600 | 0.66869 | 0.83391 |
| 10514 | 750 | 0.62096 | 0.84048 |
| 12614 | 900 | 0.65272 | 0.83067 |
| 14714 | 1050 | 0.64675 | 0.83765 |
| 16814 | 1200 | 0.66701 | 0.84012 |
| 18914 | 1350 | 0.6897 | 0.71593 |
| 21014 | 1500 | 0.57448 | 0.83665 |
| 23114 | 1650 | 0.64759 | 0.84699 |
| 25214 | 1800 | 0.62085 | 0.67021 |
| 27314 | 1950 | 0.62835 | 0.70682 |
| 29414 | 2100 | 0.59375 | 0.69278 |
| 31514 | 2250 | 0.64868 | 0.57501 |
| 33614 | 2400 | 0.61689 | 0.68738 |
| 35714 | 2550 | 0.64178 | 0.99323 |
| 37814 | 2700 | 0.71114 | 0.83045 |
| 39914 | 2850 | 0.67385 | 0.7462 |
| 42014 | 3000 | 0.64444 | 0.8637 |
| 44114 | 3150 | 0.60513 | 0.86602 |
| 46214 | 3300 | 0.67103 | 0.88103 |
| 48314 | 3450 | 0.63932 | 0.75663 |
| 50414 | 3600 | 0.63544 | 0.89546 |
| 52514 | 3750 | 0.61219 | 0.83526 |
| 54614 | 3900 | 0.66917 | 0.82767 |
| 56714 | 4050 | 0.60282 | 0.83551 |
| 58814 | 4200 | 0.65954 | 0.84169 |
| 60914 | 4350 | 0.61958 | 0.83749 |
| 63014 | 4500 | 0.60109 | 0.74329 |
| 65114 | 4650 | 0.60921 | 0.75577 |
| 67214 | 4800 | 0.655 | 0.82379 |
| 69314 | 4950 | 0.60895 | 0.83927 |
| 71414 | 5100 | 0.62163 | 0.81044 |
| 73514 | 5250 | 0.63499 | 0.94879 |
| 75614 | 5400 | 0.60303 | 0.88262 |
| 77714 | 5550 | 0.6076 | 0.83461 |
| 79814 | 5700 | 0.61646 | 0.84753 |
| 81914 | 5850 | 0.58614 | 0.85781 |
| 84014 | 6000 | 0.64121 | 0.87733 |
| 86114 | 6150 | 0.64251 | 0.99795 |
| 88214 | 6300 | 0.62245 | 0.84089 |
| 90314 | 6450 | 0.63513 | 0.82969 |
| 92414 | 6600 | 0.58926 | 0.8367 |
| 94514 | 6750 | 0.61235 | 0.85178 |
| 96614 | 6900 | 0.60487 | 0.83811 |
| 98714 | 7050 | 0.64507 | 0.82773 |
| 100814 | 7200 | 0.59084 | 0.98663 |
| 102914 | 7350 | 0.62531 | 0.92001 |
| 105014 | 7500 | 0.60268 | 0.85249 |
| 107114 | 7650 | 0.62724 | 0.82864 |
| 109214 | 7800 | 0.56601 | 0.9759 |
| 111314 | 7950 | 0.60851 | 0.804 |
| 113414 | 8100 | 0.601 | 0.87138 |
| 115514 | 8250 | 0.64236 | 0.83166 |
| 117614 | 8400 | 0.59974 | 0.82128 |
| 119714 | 8550 | 0.63906 | 0.9025 |
| 121814 | 8700 | 0.56442 | 0.83573 |
| 123914 | 8850 | 0.62253 | 0.81725 |
| 126014 | 9000 | 0.60981 | 0.84145 |
| 128114 | 9150 | 0.63899 | 0.82984 |
| 130214 | 9300 | 0.60145 | 0.82992 |
| 132314 | 9450 | 0.58034 | 0.80605 |
| 134414 | 9600 | 0.63195 | 0.83179 |
| 136514 | 9750 | 0.60943 | 0.83869 |
| 138614 | 9900 | 0.62162 | 0.81313 |
| 140714 | 10050 | 0.60638 | 0.81861 |
| 142814 | 10200 | 0.62866 | 0.90126 |
| 144914 | 10350 | 0.61045 | 0.82491 |
| 147014 | 10500 | 0.62632 | 0.81287 |
| 149114 | 10650 | 0.59965 | 0.80569 |
| 151214 | 10800 | 0.58442 | 0.81786 |
| 153314 | 10950 | 0.60246 | 0.79783 |
| 155414 | 11100 | 0.61918 | 0.82499 |
| 157514 | 11250 | 0.61797 | 0.82234 |
| 159614 | 11400 | 0.59857 | 0.82769 |
| 161714 | 11550 | 0.62394 | 0.81192 |
| 163814 | 11700 | 0.57491 | 0.80048 |
| 165914 | 11850 | 0.62464 | 0.82521 |
| 168014 | 12000 | 0.6255 | 0.82911 |
| 170114 | 12150 | 0.61069 | 0.81776 |
| 172214 | 12300 | 0.62477 | 0.83416 |
| 174314 | 12450 | 0.65104 | 0.82919 |
| 176414 | 12600 | 0.62535 | 0.8114 |
| 178514 | 12750 | 0.61563 | 0.83464 |
| 180614 | 12900 | 0.57207 | 0.80966 |
| 182714 | 13050 | 0.62671 | 0.80425 |
| 184814 | 13200 | 0.59716 | 0.82897 |
| 186914 | 13350 | 0.61826 | 0.80413 |
| 189014 | 13500 | 0.60559 | 0.82951 |
| 191114 | 13650 | 0.6415 | 0.82997 |
| 193214 | 13800 | 0.5633 | 0.83418 |
| 195314 | 13950 | 0.56078 | 0.71455 |
| 197414 | 14100 | 0.62189 | 0.83433 |
| 199514 | 14250 | 0.5956 | 0.83293 |
| 201614 | 14400 | 0.59617 | 0.83543 |
| 203714 | 14550 | 0.58221 | 0.69531 |
| 205814 | 14700 | 0.60678 | 0.70041 |
| 207914 | 14850 | 0.61538 | 0.69924 |

</details>
