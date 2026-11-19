# a40_written_c_d90_s42

State: **completed**. Record made 2026-11-19 09:08:56 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_c_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | c_probe.md |
| reply file sha256 | 2972199435be51f923dffb2b66e306ae6362391a2da7b9598bc27fd624191974 |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 478 / 486 / 1305553 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1245 (after 42 steps) |
| best score | 0.94507 (after 31542 steps) |
| mean of the last 10 evaluations | 0.90197 |
| lowest of the last 10 evaluations | 0.89391 |
| last evaluation | 0.90571 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99894 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.091494 / 5.5727e-05 |
| validation loss, first / lowest / last | 0.086755 / 0.0084113 / 0.050194 |
| action error of the sampling diagnostic, last | 1.3185 |
| largest gradient norm | 22.255 |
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
| started | 2026-11-17 09:57:20 UTC |
| ended | 2026-11-19 05:55:23 UTC |
| wall-clock time (hours) | 43.968 |
| of which training steps | 23.922 |
| of which rollouts | 9.9043 |
| of which validation | 7.3637 |
| of which sampling diagnostic | 2.6358 |
| of which checkpoints | 0.13375 |
| in no phase (start-up, pauses, restarts) | 0.008366 |
| steps per second while training | 2.4385 |
| seconds per rollout | 356.55 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_c_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_c_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.095374 0.07026 0.11672 0.11996 0.09696 0.076123 0.097883 0.097197 0.1232 0.087414 |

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
- [c_probe.md](c_probe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1245 | 0.14469 |
| 2142 | 50 | 0.80566 | 0.85349 |
| 4242 | 100 | 0.88844 | 0.983 |
| 6342 | 150 | 0.91743 | 0.94833 |
| 8442 | 200 | 0.91564 | 0.99427 |
| 10542 | 250 | 0.92922 | 0.97771 |
| 12642 | 300 | 0.92053 | 0.98982 |
| 14742 | 350 | 0.93339 | 0.83348 |
| 16842 | 400 | 0.93808 | 0.99639 |
| 18942 | 450 | 0.92675 | 0.99366 |
| 21042 | 500 | 0.89156 | 0.99128 |
| 23142 | 550 | 0.90157 | 1 |
| 25242 | 600 | 0.87261 | 0.99268 |
| 27342 | 650 | 0.90561 | 1 |
| 29442 | 700 | 0.88613 | 0.99504 |
| 31542 | 750 | 0.94507 | 0.8403 |
| 33642 | 800 | 0.89689 | 0.99918 |
| 35742 | 850 | 0.91237 | 0.99931 |
| 37842 | 900 | 0.92243 | 0.83766 |
| 39942 | 950 | 0.91644 | 0.83372 |
| 42042 | 1000 | 0.87114 | 1 |
| 44142 | 1050 | 0.92925 | 0.83354 |
| 46242 | 1100 | 0.92931 | 0.93071 |
| 48342 | 1150 | 0.92347 | 0.98822 |
| 50442 | 1200 | 0.91076 | 0.87666 |
| 52542 | 1250 | 0.86892 | 0.86827 |
| 54642 | 1300 | 0.89982 | 0.82858 |
| 56742 | 1350 | 0.90156 | 0.99146 |
| 58842 | 1400 | 0.88352 | 0.88506 |
| 60942 | 1450 | 0.90335 | 0.99732 |
| 63042 | 1500 | 0.85837 | 1 |
| 65142 | 1550 | 0.8961 | 1 |
| 67242 | 1600 | 0.89958 | 0.9957 |
| 69342 | 1650 | 0.92883 | 0.99791 |
| 71442 | 1700 | 0.9024 | 0.941 |
| 73542 | 1750 | 0.89632 | 0.99462 |
| 75642 | 1800 | 0.90557 | 0.93037 |
| 77742 | 1850 | 0.9211 | 0.90195 |
| 79842 | 1900 | 0.93562 | 0.99836 |
| 81942 | 1950 | 0.93847 | 1 |
| 84042 | 2000 | 0.87889 | 0.99475 |
| 86142 | 2050 | 0.90345 | 0.99578 |
| 88242 | 2100 | 0.90385 | 0.98645 |
| 90342 | 2150 | 0.90042 | 1 |
| 92442 | 2200 | 0.89749 | 1 |
| 94542 | 2250 | 0.89624 | 0.99416 |
| 96642 | 2300 | 0.88862 | 1 |
| 98742 | 2350 | 0.8998 | 0.86745 |
| 100842 | 2400 | 0.9 | 0.99204 |
| 102942 | 2450 | 0.89637 | 0.99964 |
| 105042 | 2500 | 0.89805 | 0.99755 |
| 107142 | 2550 | 0.88663 | 0.99775 |
| 109242 | 2600 | 0.9038 | 0.99558 |
| 111342 | 2650 | 0.89983 | 0.99838 |
| 113442 | 2700 | 0.89013 | 1 |
| 115542 | 2750 | 0.89321 | 0.99326 |
| 117642 | 2800 | 0.92109 | 0.91665 |
| 119742 | 2850 | 0.92194 | 0.89915 |
| 121842 | 2900 | 0.91393 | 1 |
| 123942 | 2950 | 0.89019 | 0.99903 |
| 126042 | 3000 | 0.90314 | 0.99908 |
| 128142 | 3050 | 0.90931 | 0.98768 |
| 130242 | 3100 | 0.92488 | 1 |
| 132342 | 3150 | 0.90225 | 1 |
| 134442 | 3200 | 0.90851 | 1 |
| 136542 | 3250 | 0.9118 | 0.99922 |
| 138642 | 3300 | 0.90239 | 0.99759 |
| 140742 | 3350 | 0.8911 | 0.99921 |
| 142842 | 3400 | 0.89812 | 0.99915 |
| 144942 | 3450 | 0.9096 | 0.99636 |
| 147042 | 3500 | 0.91305 | 0.9944 |
| 149142 | 3550 | 0.88653 | 0.99789 |
| 151242 | 3600 | 0.91064 | 0.99836 |
| 153342 | 3650 | 0.91423 | 1 |
| 155442 | 3700 | 0.91048 | 1 |
| 157542 | 3750 | 0.89632 | 1 |
| 159642 | 3800 | 0.89851 | 1 |
| 161742 | 3850 | 0.90054 | 0.99823 |
| 163842 | 3900 | 0.89392 | 0.99672 |
| 165942 | 3950 | 0.91303 | 0.99841 |
| 168042 | 4000 | 0.90569 | 0.99872 |
| 170142 | 4050 | 0.91042 | 1 |
| 172242 | 4100 | 0.90719 | 0.99897 |
| 174342 | 4150 | 0.90077 | 0.99959 |
| 176442 | 4200 | 0.90931 | 0.99714 |
| 178542 | 4250 | 0.91359 | 1 |
| 180642 | 4300 | 0.9108 | 1 |
| 182742 | 4350 | 0.9313 | 1 |
| 184842 | 4400 | 0.90933 | 0.99919 |
| 186942 | 4450 | 0.89707 | 1 |
| 189042 | 4500 | 0.89534 | 0.99546 |
| 191142 | 4550 | 0.90694 | 0.99591 |
| 193242 | 4600 | 0.89887 | 0.99197 |
| 195342 | 4650 | 0.89391 | 0.99831 |
| 197442 | 4700 | 0.9131 | 1 |
| 199542 | 4750 | 0.905 | 0.99984 |
| 201642 | 4800 | 0.89516 | 1 |
| 203742 | 4850 | 0.90252 | 0.99498 |
| 205842 | 4900 | 0.9032 | 0.99219 |
| 207942 | 4950 | 0.90571 | 0.99894 |

</details>
