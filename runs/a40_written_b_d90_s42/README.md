# a40_written_b_d90_s42

State: **completed**. Record made 2026-11-19 02:52:13 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_b_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | b_checkpoints.md |
| reply file sha256 | e5237ea0df45ded375938a1bf557d107a3a090f448d62f8328a89255f18f7817 |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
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
| score at the first evaluation | 0.12347 (after 42 steps) |
| best score | 0.95303 (after 73542 steps) |
| mean of the last 10 evaluations | 0.8901 |
| lowest of the last 10 evaluations | 0.872 |
| last evaluation | 0.89291 (after 207942 steps) |
| score from training start positions, last evaluation | 1 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 10542 steps (= epoch 251 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.040299 / 6.2416e-05 |
| validation loss, first / lowest / last | 0.039728 / 0.0086739 / 0.043524 |
| action error of the sampling diagnostic, last | 5.3505 |
| largest gradient norm | 8.7417 |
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
| started | 2026-11-17 07:15:11 UTC |
| ended | 2026-11-19 00:14:22 UTC |
| wall-clock time (hours) | 40.986 |
| of which training steps | 22.292 |
| of which rollouts | 9.1928 |
| of which validation | 6.8769 |
| of which sampling diagnostic | 2.4924 |
| of which checkpoints | 0.12432 |
| in no phase (start-up, pauses, restarts) | 0.0077503 |
| steps per second while training | 2.6168 |
| seconds per rollout | 330.94 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_b_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_b_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.043593 0.035101 0.044899 0.046215 0.042464 0.032614 0.041196 0.041401 0.049224 0.038067 |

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
- [b_checkpoints.md](b_checkpoints.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12347 | 0.18576 |
| 2142 | 50 | 0.8785 | 0.97123 |
| 4242 | 100 | 0.88581 | 0.96835 |
| 6342 | 150 | 0.8834 | 0.98793 |
| 8442 | 200 | 0.89227 | 0.99875 |
| 10542 | 250 | 0.91245 | 0.99414 |
| 12642 | 300 | 0.91536 | 0.99824 |
| 14742 | 350 | 0.91869 | 0.99329 |
| 16842 | 400 | 0.91849 | 0.99864 |
| 18942 | 450 | 0.91855 | 0.99679 |
| 21042 | 500 | 0.91893 | 0.99794 |
| 23142 | 550 | 0.91539 | 0.99917 |
| 25242 | 600 | 0.92067 | 0.99113 |
| 27342 | 650 | 0.94049 | 1 |
| 29442 | 700 | 0.93384 | 0.99382 |
| 31542 | 750 | 0.91849 | 0.99895 |
| 33642 | 800 | 0.93017 | 0.84992 |
| 35742 | 850 | 0.92006 | 0.9946 |
| 37842 | 900 | 0.91497 | 0.99478 |
| 39942 | 950 | 0.92756 | 0.99962 |
| 42042 | 1000 | 0.93479 | 1 |
| 44142 | 1050 | 0.93685 | 0.99016 |
| 46242 | 1100 | 0.93952 | 0.84636 |
| 48342 | 1150 | 0.91878 | 0.99494 |
| 50442 | 1200 | 0.93124 | 0.96575 |
| 52542 | 1250 | 0.90389 | 1 |
| 54642 | 1300 | 0.93625 | 0.99667 |
| 56742 | 1350 | 0.93176 | 0.99835 |
| 58842 | 1400 | 0.93799 | 1 |
| 60942 | 1450 | 0.90981 | 0.99784 |
| 63042 | 1500 | 0.93828 | 1 |
| 65142 | 1550 | 0.90948 | 0.99618 |
| 67242 | 1600 | 0.92036 | 0.99893 |
| 69342 | 1650 | 0.9265 | 1 |
| 71442 | 1700 | 0.94074 | 0.89058 |
| 73542 | 1750 | 0.95303 | 1 |
| 75642 | 1800 | 0.93817 | 0.99752 |
| 77742 | 1850 | 0.95185 | 0.99092 |
| 79842 | 1900 | 0.93175 | 0.99793 |
| 81942 | 1950 | 0.91152 | 0.99952 |
| 84042 | 2000 | 0.9325 | 0.99519 |
| 86142 | 2050 | 0.9295 | 1 |
| 88242 | 2100 | 0.95217 | 0.99773 |
| 90342 | 2150 | 0.93259 | 0.99834 |
| 92442 | 2200 | 0.92888 | 0.9999 |
| 94542 | 2250 | 0.93136 | 0.99941 |
| 96642 | 2300 | 0.91097 | 1 |
| 98742 | 2350 | 0.92808 | 1 |
| 100842 | 2400 | 0.90847 | 1 |
| 102942 | 2450 | 0.91982 | 0.99782 |
| 105042 | 2500 | 0.92977 | 1 |
| 107142 | 2550 | 0.9295 | 1 |
| 109242 | 2600 | 0.93151 | 0.99959 |
| 111342 | 2650 | 0.93069 | 1 |
| 113442 | 2700 | 0.9297 | 0.99934 |
| 115542 | 2750 | 0.93039 | 1 |
| 117642 | 2800 | 0.92944 | 1 |
| 119742 | 2850 | 0.93197 | 0.99662 |
| 121842 | 2900 | 0.93108 | 0.88714 |
| 123942 | 2950 | 0.93125 | 1 |
| 126042 | 3000 | 0.91045 | 0.98757 |
| 128142 | 3050 | 0.92798 | 0.99167 |
| 130242 | 3100 | 0.92873 | 1 |
| 132342 | 3150 | 0.93021 | 1 |
| 134442 | 3200 | 0.92981 | 0.99779 |
| 136542 | 3250 | 0.92867 | 0.99687 |
| 138642 | 3300 | 0.92804 | 0.99494 |
| 140742 | 3350 | 0.92286 | 0.99944 |
| 142842 | 3400 | 0.90633 | 0.99969 |
| 144942 | 3450 | 0.92843 | 1 |
| 147042 | 3500 | 0.90555 | 1 |
| 149142 | 3550 | 0.90192 | 0.99761 |
| 151242 | 3600 | 0.92178 | 1 |
| 153342 | 3650 | 0.90741 | 1 |
| 155442 | 3700 | 0.90298 | 0.99947 |
| 157542 | 3750 | 0.90555 | 1 |
| 159642 | 3800 | 0.90501 | 0.99656 |
| 161742 | 3850 | 0.90668 | 0.99923 |
| 163842 | 3900 | 0.90646 | 0.99574 |
| 165942 | 3950 | 0.88567 | 1 |
| 168042 | 4000 | 0.88787 | 1 |
| 170142 | 4050 | 0.89096 | 0.99954 |
| 172242 | 4100 | 0.88951 | 1 |
| 174342 | 4150 | 0.88514 | 0.98998 |
| 176442 | 4200 | 0.88995 | 1 |
| 178542 | 4250 | 0.88778 | 1 |
| 180642 | 4300 | 0.87865 | 0.99996 |
| 182742 | 4350 | 0.87977 | 0.99935 |
| 184842 | 4400 | 0.88611 | 1 |
| 186942 | 4450 | 0.88022 | 0.99843 |
| 189042 | 4500 | 0.90571 | 0.99307 |
| 191142 | 4550 | 0.872 | 0.99756 |
| 193242 | 4600 | 0.90429 | 1 |
| 195342 | 4650 | 0.88352 | 0.99933 |
| 197442 | 4700 | 0.88428 | 0.99647 |
| 199542 | 4750 | 0.88376 | 0.9978 |
| 201642 | 4800 | 0.89664 | 0.99935 |
| 203742 | 4850 | 0.89678 | 0.99855 |
| 205842 | 4900 | 0.88115 | 0.9946 |
| 207942 | 4950 | 0.89291 | 1 |

</details>
