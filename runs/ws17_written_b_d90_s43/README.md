# ws17_written_b_d90_s43

State: **completed**. Record made 2026-11-18 03:05:13 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_b_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | b_checkpoints.md |
| reply file sha256 | e5237ea0df45ded375938a1bf557d107a3a090f448d62f8328a89255f18f7817 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 676 / 1809 / 1800262 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12761 (after 42 steps) |
| best score | 0.95785 (after 107142 steps) |
| mean of the last 10 evaluations | 0.91992 |
| lowest of the last 10 evaluations | 0.91779 |
| last evaluation | 0.92223 (after 207942 steps) |
| score from training start positions, last evaluation | 1 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 10542 steps (= epoch 251 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.04019 / 6.1477e-05 |
| validation loss, first / lowest / last | 0.038595 / 0.008737 / 0.042546 |
| action error of the sampling diagnostic, last | 8.5642 |
| largest gradient norm | 10.7 |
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
| started | 2026-11-17 17:21:46 UTC |
| ended | 2026-11-18 03:03:33 UTC |
| wall-clock time (hours) | 9.6965 |
| of which training steps | 5.9375 |
| of which rollouts | 1.2071 |
| of which validation | 1.8215 |
| of which sampling diagnostic | 0.69164 |
| of which checkpoints | 0.036854 |
| in no phase (start-up, pauses, restarts) | 0.0019812 |
| steps per second while training | 9.8246 |
| seconds per rollout | 43.455 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_b_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_b_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.02991 0.034885 0.044565 0.039953 0.043243 0.042282 0.046213 0.043654 0.037389 0.043286 |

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
- [b_checkpoints.md](b_checkpoints.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12761 | 0.12706 |
| 2142 | 50 | 0.87223 | 0.85357 |
| 4242 | 100 | 0.85979 | 0.92359 |
| 6342 | 150 | 0.89126 | 0.9935 |
| 8442 | 200 | 0.89548 | 0.99317 |
| 10542 | 250 | 0.91251 | 0.88758 |
| 12642 | 300 | 0.93327 | 0.99499 |
| 14742 | 350 | 0.89365 | 0.97525 |
| 16842 | 400 | 0.93201 | 0.99969 |
| 18942 | 450 | 0.93509 | 0.98939 |
| 21042 | 500 | 0.91407 | 0.99656 |
| 23142 | 550 | 0.89581 | 0.99058 |
| 25242 | 600 | 0.95178 | 0.86512 |
| 27342 | 650 | 0.93081 | 0.99102 |
| 29442 | 700 | 0.89218 | 0.89577 |
| 31542 | 750 | 0.89587 | 0.89884 |
| 33642 | 800 | 0.90276 | 1 |
| 35742 | 850 | 0.92513 | 0.85517 |
| 37842 | 900 | 0.93257 | 0.97317 |
| 39942 | 950 | 0.91795 | 0.9968 |
| 42042 | 1000 | 0.93672 | 0.85401 |
| 44142 | 1050 | 0.918 | 0.9997 |
| 46242 | 1100 | 0.89631 | 0.91889 |
| 48342 | 1150 | 0.91811 | 0.98737 |
| 50442 | 1200 | 0.90928 | 0.9967 |
| 52542 | 1250 | 0.93814 | 1 |
| 54642 | 1300 | 0.91492 | 0.99926 |
| 56742 | 1350 | 0.91905 | 0.99796 |
| 58842 | 1400 | 0.91517 | 0.8532 |
| 60942 | 1450 | 0.91917 | 0.99877 |
| 63042 | 1500 | 0.93878 | 1 |
| 65142 | 1550 | 0.93513 | 0.99871 |
| 67242 | 1600 | 0.93737 | 0.99955 |
| 69342 | 1650 | 0.91779 | 0.99061 |
| 71442 | 1700 | 0.91785 | 0.85322 |
| 73542 | 1750 | 0.90502 | 0.99934 |
| 75642 | 1800 | 0.92255 | 0.99816 |
| 77742 | 1850 | 0.94568 | 0.99251 |
| 79842 | 1900 | 0.92432 | 0.99993 |
| 81942 | 1950 | 0.95309 | 0.99451 |
| 84042 | 2000 | 0.9354 | 1 |
| 86142 | 2050 | 0.91685 | 0.99689 |
| 88242 | 2100 | 0.93558 | 1 |
| 90342 | 2150 | 0.91979 | 1 |
| 92442 | 2200 | 0.95397 | 1 |
| 94542 | 2250 | 0.93821 | 0.99668 |
| 96642 | 2300 | 0.93823 | 0.99241 |
| 98742 | 2350 | 0.93376 | 1 |
| 100842 | 2400 | 0.93835 | 0.99991 |
| 102942 | 2450 | 0.9217 | 1 |
| 105042 | 2500 | 0.93509 | 0.99834 |
| 107142 | 2550 | 0.95785 | 0.99842 |
| 109242 | 2600 | 0.92078 | 0.99912 |
| 111342 | 2650 | 0.93789 | 1 |
| 113442 | 2700 | 0.90252 | 0.99672 |
| 115542 | 2750 | 0.94174 | 1 |
| 117642 | 2800 | 0.90714 | 0.99525 |
| 119742 | 2850 | 0.92811 | 0.99774 |
| 121842 | 2900 | 0.93762 | 0.99622 |
| 123942 | 2950 | 0.9389 | 1 |
| 126042 | 3000 | 0.93657 | 0.99964 |
| 128142 | 3050 | 0.93777 | 0.99646 |
| 130242 | 3100 | 0.9213 | 1 |
| 132342 | 3150 | 0.95747 | 1 |
| 134442 | 3200 | 0.91974 | 0.99926 |
| 136542 | 3250 | 0.95676 | 0.99953 |
| 138642 | 3300 | 0.91981 | 0.99772 |
| 140742 | 3350 | 0.9573 | 1 |
| 142842 | 3400 | 0.89921 | 0.99978 |
| 144942 | 3450 | 0.92093 | 0.99848 |
| 147042 | 3500 | 0.91839 | 0.9978 |
| 149142 | 3550 | 0.90095 | 0.99913 |
| 151242 | 3600 | 0.93926 | 0.99998 |
| 153342 | 3650 | 0.89991 | 1 |
| 155442 | 3700 | 0.91857 | 0.99856 |
| 157542 | 3750 | 0.90598 | 1 |
| 159642 | 3800 | 0.91918 | 1 |
| 161742 | 3850 | 0.90093 | 0.99294 |
| 163842 | 3900 | 0.90213 | 1 |
| 165942 | 3950 | 0.92091 | 0.99725 |
| 168042 | 4000 | 0.92082 | 0.99484 |
| 170142 | 4050 | 0.92189 | 1 |
| 172242 | 4100 | 0.90077 | 0.99892 |
| 174342 | 4150 | 0.91898 | 0.9967 |
| 176442 | 4200 | 0.90551 | 0.99842 |
| 178542 | 4250 | 0.91982 | 0.99935 |
| 180642 | 4300 | 0.91921 | 1 |
| 182742 | 4350 | 0.91776 | 0.99966 |
| 184842 | 4400 | 0.92146 | 0.99413 |
| 186942 | 4450 | 0.91853 | 1 |
| 189042 | 4500 | 0.91779 | 1 |
| 191142 | 4550 | 0.91996 | 0.99719 |
| 193242 | 4600 | 0.9193 | 1 |
| 195342 | 4650 | 0.92106 | 1 |
| 197442 | 4700 | 0.92207 | 0.99891 |
| 199542 | 4750 | 0.91924 | 0.99939 |
| 201642 | 4800 | 0.91915 | 1 |
| 203742 | 4850 | 0.92018 | 0.99475 |
| 205842 | 4900 | 0.91821 | 1 |
| 207942 | 4950 | 0.92223 | 1 |

</details>
