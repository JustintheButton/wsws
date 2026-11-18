# ws17_written_c_d90_s43

State: **completed**. Record made 2026-11-18 21:10:07 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_c_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | c_probe.md |
| reply file sha256 | 2972199435be51f923dffb2b66e306ae6362391a2da7b9598bc27fd624191974 |
| sha256 taken from | the file the run was started with |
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
| score at the first evaluation | 0.13588 (after 42 steps) |
| best score | 0.95442 (after 88242 steps) |
| mean of the last 10 evaluations | 0.90043 |
| lowest of the last 10 evaluations | 0.88317 |
| last evaluation | 0.90647 (after 207942 steps) |
| score from training start positions, last evaluation | 0.98738 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 8442 steps (= epoch 201 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.090045 / 5.3619e-05 |
| validation loss, first / lowest / last | 0.084183 / 0.0086996 / 0.052542 |
| action error of the sampling diagnostic, last | 0.6351 |
| largest gradient norm | 18.283 |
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
| started | 2026-11-18 03:04:07 UTC |
| ended | 2026-11-18 12:23:27 UTC |
| wall-clock time (hours) | 9.3223 |
| of which training steps | 5.4348 |
| of which rollouts | 1.5328 |
| of which validation | 1.6871 |
| of which sampling diagnostic | 0.63108 |
| of which checkpoints | 0.0346 |
| in no phase (start-up, pauses, restarts) | 0.0020177 |
| steps per second while training | 10.733 |
| seconds per rollout | 55.181 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_c_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_c_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.063242 0.071823 0.098946 0.087662 0.088529 0.10001 0.10789 0.10611 0.085743 0.098776 |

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
- [c_probe.md](c_probe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.13588 | 0.20097 |
| 2142 | 50 | 0.81935 | 0.93781 |
| 4242 | 100 | 0.8903 | 0.98604 |
| 6342 | 150 | 0.89042 | 0.87756 |
| 8442 | 200 | 0.90749 | 0.97504 |
| 10542 | 250 | 0.89737 | 0.91613 |
| 12642 | 300 | 0.91018 | 0.83137 |
| 14742 | 350 | 0.92619 | 0.99707 |
| 16842 | 400 | 0.90785 | 0.99411 |
| 18942 | 450 | 0.92663 | 0.88602 |
| 21042 | 500 | 0.93765 | 0.99553 |
| 23142 | 550 | 0.89044 | 0.84745 |
| 25242 | 600 | 0.90864 | 0.83675 |
| 27342 | 650 | 0.9118 | 0.99109 |
| 29442 | 700 | 0.94384 | 0.99385 |
| 31542 | 750 | 0.91028 | 0.98247 |
| 33642 | 800 | 0.90246 | 1 |
| 35742 | 850 | 0.89638 | 0.88033 |
| 37842 | 900 | 0.94787 | 1 |
| 39942 | 950 | 0.91801 | 1 |
| 42042 | 1000 | 0.90847 | 0.86354 |
| 44142 | 1050 | 0.90848 | 0.99568 |
| 46242 | 1100 | 0.91822 | 0.89149 |
| 48342 | 1150 | 0.89006 | 0.85262 |
| 50442 | 1200 | 0.89059 | 0.84188 |
| 52542 | 1250 | 0.9328 | 0.88348 |
| 54642 | 1300 | 0.92239 | 0.88673 |
| 56742 | 1350 | 0.9312 | 0.87674 |
| 58842 | 1400 | 0.91813 | 0.98892 |
| 60942 | 1450 | 0.92055 | 1 |
| 63042 | 1500 | 0.92041 | 0.86699 |
| 65142 | 1550 | 0.94324 | 0.99476 |
| 67242 | 1600 | 0.92706 | 0.90583 |
| 69342 | 1650 | 0.91754 | 0.98674 |
| 71442 | 1700 | 0.88751 | 1 |
| 73542 | 1750 | 0.9348 | 1 |
| 75642 | 1800 | 0.94716 | 0.8949 |
| 77742 | 1850 | 0.92566 | 1 |
| 79842 | 1900 | 0.94608 | 0.99961 |
| 81942 | 1950 | 0.95239 | 0.99992 |
| 84042 | 2000 | 0.90898 | 0.88234 |
| 86142 | 2050 | 0.92108 | 0.99941 |
| 88242 | 2100 | 0.95442 | 0.98729 |
| 90342 | 2150 | 0.90075 | 1 |
| 92442 | 2200 | 0.90876 | 0.99655 |
| 94542 | 2250 | 0.92244 | 0.99485 |
| 96642 | 2300 | 0.94358 | 1 |
| 98742 | 2350 | 0.91153 | 0.99894 |
| 100842 | 2400 | 0.92521 | 0.98559 |
| 102942 | 2450 | 0.91619 | 0.99889 |
| 105042 | 2500 | 0.91074 | 0.99526 |
| 107142 | 2550 | 0.93453 | 0.99948 |
| 109242 | 2600 | 0.90503 | 0.9995 |
| 111342 | 2650 | 0.93835 | 1 |
| 113442 | 2700 | 0.93044 | 0.89841 |
| 115542 | 2750 | 0.92744 | 0.99569 |
| 117642 | 2800 | 0.93366 | 1 |
| 119742 | 2850 | 0.92053 | 0.8978 |
| 121842 | 2900 | 0.93186 | 0.91736 |
| 123942 | 2950 | 0.89081 | 0.8864 |
| 126042 | 3000 | 0.91967 | 0.90909 |
| 128142 | 3050 | 0.91667 | 0.99885 |
| 130242 | 3100 | 0.88465 | 0.99519 |
| 132342 | 3150 | 0.92212 | 0.88411 |
| 134442 | 3200 | 0.89965 | 0.86922 |
| 136542 | 3250 | 0.90225 | 0.99815 |
| 138642 | 3300 | 0.90016 | 1 |
| 140742 | 3350 | 0.88103 | 0.9922 |
| 142842 | 3400 | 0.90601 | 0.99296 |
| 144942 | 3450 | 0.88355 | 0.98658 |
| 147042 | 3500 | 0.9051 | 0.97905 |
| 149142 | 3550 | 0.91899 | 0.89609 |
| 151242 | 3600 | 0.91425 | 0.92674 |
| 153342 | 3650 | 0.92432 | 0.99065 |
| 155442 | 3700 | 0.9031 | 0.98776 |
| 157542 | 3750 | 0.92442 | 0.9987 |
| 159642 | 3800 | 0.89661 | 1 |
| 161742 | 3850 | 0.90145 | 0.99835 |
| 163842 | 3900 | 0.88509 | 0.99185 |
| 165942 | 3950 | 0.92733 | 1 |
| 168042 | 4000 | 0.90433 | 0.99431 |
| 170142 | 4050 | 0.88553 | 1 |
| 172242 | 4100 | 0.90106 | 0.98517 |
| 174342 | 4150 | 0.88876 | 1 |
| 176442 | 4200 | 0.90668 | 1 |
| 178542 | 4250 | 0.90516 | 1 |
| 180642 | 4300 | 0.90559 | 1 |
| 182742 | 4350 | 0.88733 | 0.99052 |
| 184842 | 4400 | 0.9027 | 0.99141 |
| 186942 | 4450 | 0.90925 | 0.99058 |
| 189042 | 4500 | 0.90484 | 0.98999 |
| 191142 | 4550 | 0.90476 | 0.99373 |
| 193242 | 4600 | 0.89968 | 0.97886 |
| 195342 | 4650 | 0.88317 | 0.9005 |
| 197442 | 4700 | 0.90124 | 0.99918 |
| 199542 | 4750 | 0.89898 | 0.9952 |
| 201642 | 4800 | 0.89256 | 0.99112 |
| 203742 | 4850 | 0.90378 | 1 |
| 205842 | 4900 | 0.90885 | 1 |
| 207942 | 4950 | 0.90647 | 0.98738 |

</details>
