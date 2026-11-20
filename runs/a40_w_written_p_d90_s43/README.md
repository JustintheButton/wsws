# a40_w_written_p_d90_s43

State: **completed**. Record made 2026-11-20 19:05:43 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_p_d90_s43

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | p_d90_s43.md |
| reply file sha256 | 32ace47795eb0f7f7808539d5136b6262a57f1eb4e6b4206b4e632155dc495ba |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 195 / 228 / 284 |
| written on top of | zero |
| largest written value | 16000 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.45822 (after 42 steps) |
| best score | 0.45822 (after 42 steps) |
| mean of the last 10 evaluations | 0.10619 |
| lowest of the last 10 evaluations | 0.090375 |
| last evaluation | 0.10973 (after 207942 steps) |
| score from training start positions, last evaluation | 0.17578 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 83.689 / 0.81453 |
| validation loss, first / lowest / last | 84.151 / 0.8117 / 0.81407 |
| action error of the sampling diagnostic, last | 14266 |
| largest gradient norm | 519.34 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 0 of 2, shared under MPS) |
| note | up to 14 training runs at once, 10 pinned CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-19 00:16:07 UTC |
| ended | 2026-11-20 13:04:22 UTC |
| wall-clock time (hours) | 36.804 |
| of which training steps | 20.479 |
| of which rollouts | 7.5587 |
| of which validation | 6.3306 |
| of which sampling diagnostic | 2.2933 |
| of which checkpoints | 0.13308 |
| in no phase (start-up, pauses, restarts) | 0.0094041 |
| steps per second while training | 2.8484 |
| seconds per rollout | 272.11 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| keep the last checkpoint | yes |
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
| first 10 training losses | 88.161 86.882 85.814 84.966 84.88 80.213 76.328 80.281 87.504 82.871 |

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
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [p_d90_s43.md](p_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.45822 | 0.47973 |
| 2142 | 50 | 0.26053 | 0.32285 |
| 4242 | 100 | 0.15252 | 0.10728 |
| 6342 | 150 | 0.1014 | 0.095316 |
| 8442 | 200 | 0.097127 | 0.30433 |
| 10542 | 250 | 0.12531 | 0.15129 |
| 12642 | 300 | 0.098723 | 0.1008 |
| 14742 | 350 | 0.10411 | 0.15745 |
| 16842 | 400 | 0.11752 | 0.18977 |
| 18942 | 450 | 0.10477 | 0.14624 |
| 21042 | 500 | 0.089641 | 0.15461 |
| 23142 | 550 | 0.098053 | 0.24662 |
| 25242 | 600 | 0.083298 | 0.14952 |
| 27342 | 650 | 0.084264 | 0.16464 |
| 29442 | 700 | 0.10289 | 0.18892 |
| 31542 | 750 | 0.10325 | 0.12289 |
| 33642 | 800 | 0.12025 | 0.1238 |
| 35742 | 850 | 0.091571 | 0.11499 |
| 37842 | 900 | 0.096212 | 0.19392 |
| 39942 | 950 | 0.096057 | 0.11633 |
| 42042 | 1000 | 0.10371 | 0.19886 |
| 44142 | 1050 | 0.094667 | 0.22855 |
| 46242 | 1100 | 0.097296 | 0.16485 |
| 48342 | 1150 | 0.094628 | 0.11659 |
| 50442 | 1200 | 0.11214 | 0.15538 |
| 52542 | 1250 | 0.091994 | 0.12534 |
| 54642 | 1300 | 0.09911 | 0.20718 |
| 56742 | 1350 | 0.094989 | 0.14994 |
| 58842 | 1400 | 0.11329 | 0.21498 |
| 60942 | 1450 | 0.096792 | 0.072775 |
| 63042 | 1500 | 0.09755 | 0.1242 |
| 65142 | 1550 | 0.10377 | 0.14643 |
| 67242 | 1600 | 0.096834 | 0.19123 |
| 69342 | 1650 | 0.11132 | 0.13318 |
| 71442 | 1700 | 0.097076 | 0.14881 |
| 73542 | 1750 | 0.096522 | 0.16309 |
| 75642 | 1800 | 0.10041 | 0.15264 |
| 77742 | 1850 | 0.098258 | 0.18204 |
| 79842 | 1900 | 0.11527 | 0.09696 |
| 81942 | 1950 | 0.088455 | 0.19706 |
| 84042 | 2000 | 0.093329 | 0.074324 |
| 86142 | 2050 | 0.11044 | 0.12653 |
| 88242 | 2100 | 0.10274 | 0.21526 |
| 90342 | 2150 | 0.10634 | 0.10724 |
| 92442 | 2200 | 0.10211 | 0.14016 |
| 94542 | 2250 | 0.10854 | 0.17699 |
| 96642 | 2300 | 0.11561 | 0.13063 |
| 98742 | 2350 | 0.11023 | 0.12439 |
| 100842 | 2400 | 0.10978 | 0.1462 |
| 102942 | 2450 | 0.11601 | 0.092999 |
| 105042 | 2500 | 0.10977 | 0.17873 |
| 107142 | 2550 | 0.098751 | 0.14777 |
| 109242 | 2600 | 0.12436 | 0.11449 |
| 111342 | 2650 | 0.11433 | 0.22298 |
| 113442 | 2700 | 0.11917 | 0.19256 |
| 115542 | 2750 | 0.10785 | 0.11621 |
| 117642 | 2800 | 0.10345 | 0.18913 |
| 119742 | 2850 | 0.10754 | 0.17833 |
| 121842 | 2900 | 0.084205 | 0.084047 |
| 123942 | 2950 | 0.11164 | 0.090214 |
| 126042 | 3000 | 0.097482 | 0.17635 |
| 128142 | 3050 | 0.11184 | 0.13802 |
| 130242 | 3100 | 0.10358 | 0.097323 |
| 132342 | 3150 | 0.13016 | 0.17865 |
| 134442 | 3200 | 0.11289 | 0.14704 |
| 136542 | 3250 | 0.11205 | 0.1236 |
| 138642 | 3300 | 0.11254 | 0.070112 |
| 140742 | 3350 | 0.10385 | 0.11562 |
| 142842 | 3400 | 0.12094 | 0.14596 |
| 144942 | 3450 | 0.10951 | 0.1532 |
| 147042 | 3500 | 0.094682 | 0.11241 |
| 149142 | 3550 | 0.090404 | 0.15669 |
| 151242 | 3600 | 0.10328 | 0.13839 |
| 153342 | 3650 | 0.11753 | 0.1966 |
| 155442 | 3700 | 0.10904 | 0.15087 |
| 157542 | 3750 | 0.099219 | 0.16182 |
| 159642 | 3800 | 0.10325 | 0.14454 |
| 161742 | 3850 | 0.10277 | 0.1794 |
| 163842 | 3900 | 0.11422 | 0.073767 |
| 165942 | 3950 | 0.0954 | 0.11012 |
| 168042 | 4000 | 0.093525 | 0.24065 |
| 170142 | 4050 | 0.10011 | 0.094102 |
| 172242 | 4100 | 0.11559 | 0.13228 |
| 174342 | 4150 | 0.10211 | 0.12391 |
| 176442 | 4200 | 0.1192 | 0.20774 |
| 178542 | 4250 | 0.091298 | 0.16265 |
| 180642 | 4300 | 0.12807 | 0.19 |
| 182742 | 4350 | 0.095246 | 0.10924 |
| 184842 | 4400 | 0.093003 | 0.14546 |
| 186942 | 4450 | 0.10168 | 0.093506 |
| 189042 | 4500 | 0.092374 | 0.1636 |
| 191142 | 4550 | 0.12892 | 0.098861 |
| 193242 | 4600 | 0.1053 | 0.14077 |
| 195342 | 4650 | 0.090375 | 0.083128 |
| 197442 | 4700 | 0.11906 | 0.16003 |
| 199542 | 4750 | 0.10421 | 0.12858 |
| 201642 | 4800 | 0.11289 | 0.11816 |
| 203742 | 4850 | 0.095944 | 0.13647 |
| 205842 | 4900 | 0.10314 | 0.10163 |
| 207942 | 4950 | 0.10973 | 0.17578 |

</details>
