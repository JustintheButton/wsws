# ws17_random_d90_s43

State: **completed**. Record made 2026-11-17 17:37:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_random_d90_s43

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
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
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10975 (after 42 steps) |
| best score | 0.95638 (after 14742 steps) |
| mean of the last 10 evaluations | 0.84624 |
| lowest of the last 10 evaluations | 0.83083 |
| last evaluation | 0.83083 (after 207942 steps) |
| score from training start positions, last evaluation | 0.82234 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 8442 steps (= epoch 201 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.93557 / 8.8866e-05 |
| validation loss, first / lowest / last | 0.89434 / 0.0094544 / 0.068189 |
| action error of the sampling diagnostic, last | 8.635 |
| largest gradient norm | 5.0283 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | ws17 RTX A5000 |
| host name | iris-ws-17.stanford.edu |
| GPU | NVIDIA RTX A5000 24 GB (shared with another user's job) |
| note | none |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-17 05:33:15 UTC |
| ended | 2026-11-17 17:17:32 UTC |
| wall-clock time (hours) | 11.738 |
| of which training steps | 7.123 |
| of which rollouts | 1.5375 |
| of which validation | 2.213 |
| of which sampling diagnostic | 0.82258 |
| of which checkpoints | 0.039499 |
| in no phase (start-up, pauses, restarts) | 0.0025052 |
| steps per second while training | 8.1895 |
| seconds per rollout | 55.349 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/random_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/random_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 5000 |
| batch size | 256 |
| evaluation every (epochs) | 50 |
| checkpoint every (epochs) | 50 |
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
| validation passes (spacings that differ) | 5000 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.99794 1.0052 1.0036 0.9953 0.99469 0.9889 0.9803 0.97929 0.97075 0.97348 |

## Overrides on the command line

```
- training.seed=43
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/iris/u/aneeshm/justin/data/pusht_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10975 | 0.13945 |
| 2142 | 50 | 0.25027 | 0.29005 |
| 4242 | 100 | 0.69924 | 0.67473 |
| 6342 | 150 | 0.80585 | 0.91807 |
| 8442 | 200 | 0.90503 | 0.98252 |
| 10542 | 250 | 0.8787 | 0.9926 |
| 12642 | 300 | 0.92647 | 0.79266 |
| 14742 | 350 | 0.95638 | 0.89572 |
| 16842 | 400 | 0.90319 | 0.9207 |
| 18942 | 450 | 0.91837 | 0.91304 |
| 21042 | 500 | 0.91641 | 0.99703 |
| 23142 | 550 | 0.92476 | 0.92667 |
| 25242 | 600 | 0.88576 | 0.83167 |
| 27342 | 650 | 0.894 | 0.994 |
| 29442 | 700 | 0.88717 | 0.97139 |
| 31542 | 750 | 0.89964 | 1 |
| 33642 | 800 | 0.87744 | 0.98745 |
| 35742 | 850 | 0.87251 | 0.82862 |
| 37842 | 900 | 0.87407 | 0.99149 |
| 39942 | 950 | 0.87548 | 0.9928 |
| 42042 | 1000 | 0.87624 | 0.83318 |
| 44142 | 1050 | 0.88679 | 1 |
| 46242 | 1100 | 0.87395 | 0.83108 |
| 48342 | 1150 | 0.89556 | 0.99816 |
| 50442 | 1200 | 0.86763 | 0.83546 |
| 52542 | 1250 | 0.87671 | 0.83411 |
| 54642 | 1300 | 0.87495 | 0.8276 |
| 56742 | 1350 | 0.87389 | 0.8346 |
| 58842 | 1400 | 0.87752 | 0.98977 |
| 60942 | 1450 | 0.866 | 1 |
| 63042 | 1500 | 0.87914 | 0.83255 |
| 65142 | 1550 | 0.86992 | 0.83657 |
| 67242 | 1600 | 0.86998 | 0.83503 |
| 69342 | 1650 | 0.87609 | 0.8342 |
| 71442 | 1700 | 0.86825 | 0.83453 |
| 73542 | 1750 | 0.87691 | 0.83767 |
| 75642 | 1800 | 0.89403 | 0.83627 |
| 77742 | 1850 | 0.86283 | 0.99584 |
| 79842 | 1900 | 0.87759 | 0.82793 |
| 81942 | 1950 | 0.87561 | 0.83081 |
| 84042 | 2000 | 0.87632 | 0.83489 |
| 86142 | 2050 | 0.86447 | 0.8328 |
| 88242 | 2100 | 0.87781 | 0.83069 |
| 90342 | 2150 | 0.87754 | 0.83407 |
| 92442 | 2200 | 0.85739 | 0.83659 |
| 94542 | 2250 | 0.87447 | 0.83311 |
| 96642 | 2300 | 0.87747 | 0.82603 |
| 98742 | 2350 | 0.87627 | 0.82221 |
| 100842 | 2400 | 0.86578 | 0.831 |
| 102942 | 2450 | 0.86481 | 1 |
| 105042 | 2500 | 0.87524 | 0.83555 |
| 107142 | 2550 | 0.87323 | 0.83409 |
| 109242 | 2600 | 0.87345 | 0.83671 |
| 111342 | 2650 | 0.86712 | 0.83469 |
| 113442 | 2700 | 0.87474 | 0.80299 |
| 115542 | 2750 | 0.87194 | 0.83519 |
| 117642 | 2800 | 0.87617 | 0.83575 |
| 119742 | 2850 | 0.87697 | 0.83539 |
| 121842 | 2900 | 0.87132 | 0.83465 |
| 123942 | 2950 | 0.89584 | 0.83444 |
| 126042 | 3000 | 0.86504 | 0.83568 |
| 128142 | 3050 | 0.88154 | 0.83356 |
| 130242 | 3100 | 0.87475 | 0.83406 |
| 132342 | 3150 | 0.85729 | 0.83159 |
| 134442 | 3200 | 0.87736 | 0.83445 |
| 136542 | 3250 | 0.86121 | 0.83374 |
| 138642 | 3300 | 0.86681 | 0.83503 |
| 140742 | 3350 | 0.86614 | 0.83304 |
| 142842 | 3400 | 0.87768 | 0.83445 |
| 144942 | 3450 | 0.85703 | 0.83424 |
| 147042 | 3500 | 0.87602 | 0.83108 |
| 149142 | 3550 | 0.86345 | 0.83415 |
| 151242 | 3600 | 0.85836 | 0.83447 |
| 153342 | 3650 | 0.8766 | 0.82885 |
| 155442 | 3700 | 0.87346 | 0.83381 |
| 157542 | 3750 | 0.87425 | 0.8313 |
| 159642 | 3800 | 0.86851 | 0.83451 |
| 161742 | 3850 | 0.86445 | 0.83434 |
| 163842 | 3900 | 0.84815 | 0.83468 |
| 165942 | 3950 | 0.86514 | 0.83434 |
| 168042 | 4000 | 0.8471 | 0.83411 |
| 170142 | 4050 | 0.86825 | 0.83255 |
| 172242 | 4100 | 0.86904 | 0.83435 |
| 174342 | 4150 | 0.84485 | 0.83044 |
| 176442 | 4200 | 0.86526 | 0.82838 |
| 178542 | 4250 | 0.86645 | 0.83447 |
| 180642 | 4300 | 0.84876 | 0.83422 |
| 182742 | 4350 | 0.86413 | 0.8344 |
| 184842 | 4400 | 0.84671 | 0.83172 |
| 186942 | 4450 | 0.84907 | 0.81434 |
| 189042 | 4500 | 0.8466 | 0.83437 |
| 191142 | 4550 | 0.84556 | 0.8339 |
| 193242 | 4600 | 0.84558 | 0.83065 |
| 195342 | 4650 | 0.84471 | 0.82984 |
| 197442 | 4700 | 0.84736 | 0.83389 |
| 199542 | 4750 | 0.84412 | 0.83253 |
| 201642 | 4800 | 0.86664 | 0.83262 |
| 203742 | 4850 | 0.84636 | 0.824 |
| 205842 | 4900 | 0.84461 | 0.83083 |
| 207942 | 4950 | 0.83083 | 0.82234 |

</details>
