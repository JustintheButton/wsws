# a40_written_a_d90_s42

State: **completed**. Record made 2026-11-19 09:08:48 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_a_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | a_all.md |
| reply file sha256 | d0d6f951e603441e8772975a995370dc425f2d61e1bc81ef4e65a9d74adbca8a |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 1725 / 1922 / 16700735 |
| written on top of | random_init |
| largest written value | 20000 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12005 (after 42 steps) |
| best score | 0.9586 (after 113442 steps) |
| mean of the last 10 evaluations | 0.94946 |
| lowest of the last 10 evaluations | 0.93202 |
| last evaluation | 0.95559 (after 207942 steps) |
| score from training start positions, last evaluation | 0.98738 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.058883 / 6.3738e-05 |
| validation loss, first / lowest / last | 0.056491 / 0.0084542 / 0.062008 |
| action error of the sampling diagnostic, last | 2.8323 |
| largest gradient norm | 6.6613 |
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
| started | 2026-11-17 10:14:28 UTC |
| ended | 2026-11-19 06:17:09 UTC |
| wall-clock time (hours) | 44.045 |
| of which training steps | 24.409 |
| of which rollouts | 9.2363 |
| of which validation | 7.5338 |
| of which sampling diagnostic | 2.7248 |
| of which checkpoints | 0.1318 |
| in no phase (start-up, pauses, restarts) | 0.0087178 |
| steps per second while training | 2.3898 |
| seconds per rollout | 332.51 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_a_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_a_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.063468 0.050868 0.067083 0.066917 0.059613 0.048585 0.063567 0.064369 0.070096 0.059505 |

## Overrides on the command line

```
- training.seed=42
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
- [a_all.md](a_all.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12005 | 0.19282 |
| 2142 | 50 | 0.87002 | 0.97105 |
| 4242 | 100 | 0.91441 | 0.97741 |
| 6342 | 150 | 0.91066 | 0.98794 |
| 8442 | 200 | 0.91505 | 0.99531 |
| 10542 | 250 | 0.89652 | 0.99297 |
| 12642 | 300 | 0.89194 | 1 |
| 14742 | 350 | 0.8939 | 0.9945 |
| 16842 | 400 | 0.91499 | 0.99359 |
| 18942 | 450 | 0.91689 | 0.9973 |
| 21042 | 500 | 0.93432 | 0.99565 |
| 23142 | 550 | 0.9344 | 0.99465 |
| 25242 | 600 | 0.9318 | 1 |
| 27342 | 650 | 0.92831 | 0.99972 |
| 29442 | 700 | 0.95485 | 0.99402 |
| 31542 | 750 | 0.93789 | 0.99821 |
| 33642 | 800 | 0.9434 | 0.99599 |
| 35742 | 850 | 0.91577 | 0.98541 |
| 37842 | 900 | 0.93451 | 0.99907 |
| 39942 | 950 | 0.95373 | 0.99607 |
| 42042 | 1000 | 0.93509 | 0.99098 |
| 44142 | 1050 | 0.91924 | 0.99295 |
| 46242 | 1100 | 0.95307 | 0.99934 |
| 48342 | 1150 | 0.9149 | 0.9909 |
| 50442 | 1200 | 0.93744 | 0.99544 |
| 52542 | 1250 | 0.9245 | 0.99321 |
| 54642 | 1300 | 0.93872 | 0.9965 |
| 56742 | 1350 | 0.94999 | 0.99616 |
| 58842 | 1400 | 0.9569 | 0.99661 |
| 60942 | 1450 | 0.94894 | 0.98994 |
| 63042 | 1500 | 0.93527 | 0.99862 |
| 65142 | 1550 | 0.93655 | 0.99345 |
| 67242 | 1600 | 0.9542 | 1 |
| 69342 | 1650 | 0.93507 | 0.99163 |
| 71442 | 1700 | 0.93374 | 0.99884 |
| 73542 | 1750 | 0.93277 | 1 |
| 75642 | 1800 | 0.9464 | 0.99218 |
| 77742 | 1850 | 0.93555 | 0.99173 |
| 79842 | 1900 | 0.95656 | 0.99907 |
| 81942 | 1950 | 0.93388 | 0.99706 |
| 84042 | 2000 | 0.91647 | 1 |
| 86142 | 2050 | 0.95301 | 1 |
| 88242 | 2100 | 0.95589 | 0.9995 |
| 90342 | 2150 | 0.95333 | 0.99594 |
| 92442 | 2200 | 0.95314 | 0.99804 |
| 94542 | 2250 | 0.95619 | 0.99947 |
| 96642 | 2300 | 0.95477 | 0.9952 |
| 98742 | 2350 | 0.95653 | 0.98527 |
| 100842 | 2400 | 0.93996 | 0.99546 |
| 102942 | 2450 | 0.93511 | 0.99672 |
| 105042 | 2500 | 0.94464 | 0.99998 |
| 107142 | 2550 | 0.9566 | 1 |
| 109242 | 2600 | 0.9353 | 0.98644 |
| 111342 | 2650 | 0.95605 | 1 |
| 113442 | 2700 | 0.9586 | 0.99914 |
| 115542 | 2750 | 0.94368 | 0.99801 |
| 117642 | 2800 | 0.95295 | 1 |
| 119742 | 2850 | 0.93571 | 0.99778 |
| 121842 | 2900 | 0.94412 | 0.9905 |
| 123942 | 2950 | 0.95542 | 0.99534 |
| 126042 | 3000 | 0.93339 | 0.99542 |
| 128142 | 3050 | 0.9435 | 0.99385 |
| 130242 | 3100 | 0.93317 | 0.99867 |
| 132342 | 3150 | 0.95795 | 0.98663 |
| 134442 | 3200 | 0.95672 | 0.99818 |
| 136542 | 3250 | 0.93998 | 0.99874 |
| 138642 | 3300 | 0.95721 | 0.99089 |
| 140742 | 3350 | 0.95587 | 0.98916 |
| 142842 | 3400 | 0.95598 | 0.99088 |
| 144942 | 3450 | 0.95418 | 0.99372 |
| 147042 | 3500 | 0.9449 | 0.99932 |
| 149142 | 3550 | 0.95417 | 0.98907 |
| 151242 | 3600 | 0.95749 | 1 |
| 153342 | 3650 | 0.94186 | 0.99617 |
| 155442 | 3700 | 0.95669 | 0.99723 |
| 157542 | 3750 | 0.95505 | 0.99652 |
| 159642 | 3800 | 0.93957 | 0.99171 |
| 161742 | 3850 | 0.94511 | 0.99324 |
| 163842 | 3900 | 0.94277 | 0.99651 |
| 165942 | 3950 | 0.95458 | 0.99883 |
| 168042 | 4000 | 0.94082 | 0.9999 |
| 170142 | 4050 | 0.95613 | 1 |
| 172242 | 4100 | 0.93745 | 0.997 |
| 174342 | 4150 | 0.95703 | 1 |
| 176442 | 4200 | 0.95599 | 0.98642 |
| 178542 | 4250 | 0.95492 | 0.9993 |
| 180642 | 4300 | 0.95782 | 0.99632 |
| 182742 | 4350 | 0.95398 | 1 |
| 184842 | 4400 | 0.95085 | 0.99899 |
| 186942 | 4450 | 0.95521 | 0.99208 |
| 189042 | 4500 | 0.95108 | 0.99414 |
| 191142 | 4550 | 0.95793 | 0.99979 |
| 193242 | 4600 | 0.93795 | 0.99295 |
| 195342 | 4650 | 0.95538 | 0.99519 |
| 197442 | 4700 | 0.95835 | 1 |
| 199542 | 4750 | 0.93202 | 0.99409 |
| 201642 | 4800 | 0.93673 | 0.99519 |
| 203742 | 4850 | 0.95391 | 0.99504 |
| 205842 | 4900 | 0.95564 | 0.99968 |
| 207942 | 4950 | 0.95559 | 0.98738 |

</details>
