# a40_random_d90_s42

State: **completed**. Record made 2026-11-18 21:10:37 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d90_s42

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 42 |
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
| score at the first evaluation | 0.11567 (after 42 steps) |
| best score | 0.9325 (after 44142 steps) |
| mean of the last 10 evaluations | 0.89382 |
| lowest of the last 10 evaluations | 0.88354 |
| last evaluation | 0.89254 (after 207942 steps) |
| score from training start positions, last evaluation | 0.88448 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 14742 steps (= epoch 351 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.95429 / 8.6751e-05 |
| validation loss, first / lowest / last | 0.89718 / 0.0093419 / 0.069829 |
| action error of the sampling diagnostic, last | 16.851 |
| largest gradient norm | 4.3237 |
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
| started | 2026-11-17 05:49:38 UTC |
| ended | 2026-11-18 20:12:18 UTC |
| wall-clock time (hours) | 38.378 |
| of which training steps | 21.629 |
| of which rollouts | 7.5832 |
| of which validation | 6.6471 |
| of which sampling diagnostic | 2.3922 |
| of which checkpoints | 0.11953 |
| in no phase (start-up, pauses, restarts) | 0.0070766 |
| steps per second while training | 2.697 |
| seconds per rollout | 272.99 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 1.0517 1.0478 1.0508 1.058 1.0519 1.0439 1.036 1.0295 1.0229 1.0084 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11567 | 0.12011 |
| 2142 | 50 | 0.26815 | 0.30027 |
| 4242 | 100 | 0.72677 | 0.89378 |
| 6342 | 150 | 0.87148 | 0.91438 |
| 8442 | 200 | 0.89098 | 0.97561 |
| 10542 | 250 | 0.87781 | 0.99008 |
| 12642 | 300 | 0.88837 | 0.98563 |
| 14742 | 350 | 0.91064 | 0.99699 |
| 16842 | 400 | 0.88803 | 0.98447 |
| 18942 | 450 | 0.87949 | 0.98951 |
| 21042 | 500 | 0.91337 | 0.99291 |
| 23142 | 550 | 0.87685 | 0.98432 |
| 25242 | 600 | 0.89476 | 0.99991 |
| 27342 | 650 | 0.85707 | 0.99137 |
| 29442 | 700 | 0.88825 | 1 |
| 31542 | 750 | 0.92021 | 0.9911 |
| 33642 | 800 | 0.91864 | 0.99262 |
| 35742 | 850 | 0.89584 | 0.98233 |
| 37842 | 900 | 0.87757 | 0.99824 |
| 39942 | 950 | 0.87508 | 0.90827 |
| 42042 | 1000 | 0.88597 | 0.99819 |
| 44142 | 1050 | 0.9325 | 0.98838 |
| 46242 | 1100 | 0.91729 | 0.97426 |
| 48342 | 1150 | 0.84834 | 0.99585 |
| 50442 | 1200 | 0.89813 | 0.98478 |
| 52542 | 1250 | 0.915 | 0.89986 |
| 54642 | 1300 | 0.8947 | 0.82904 |
| 56742 | 1350 | 0.8567 | 1 |
| 58842 | 1400 | 0.87459 | 0.81599 |
| 60942 | 1450 | 0.92813 | 0.90041 |
| 63042 | 1500 | 0.91497 | 0.89608 |
| 65142 | 1550 | 0.91762 | 1 |
| 67242 | 1600 | 0.89631 | 0.89826 |
| 69342 | 1650 | 0.89702 | 1 |
| 71442 | 1700 | 0.91207 | 0.8978 |
| 73542 | 1750 | 0.89674 | 1 |
| 75642 | 1800 | 0.86894 | 0.91767 |
| 77742 | 1850 | 0.89762 | 0.87421 |
| 79842 | 1900 | 0.88799 | 0.92159 |
| 81942 | 1950 | 0.90043 | 1 |
| 84042 | 2000 | 0.88822 | 1 |
| 86142 | 2050 | 0.88067 | 0.88752 |
| 88242 | 2100 | 0.92506 | 0.89805 |
| 90342 | 2150 | 0.89076 | 0.9997 |
| 92442 | 2200 | 0.88296 | 0.99396 |
| 94542 | 2250 | 0.89149 | 0.90177 |
| 96642 | 2300 | 0.8903 | 0.89287 |
| 98742 | 2350 | 0.88732 | 0.89821 |
| 100842 | 2400 | 0.86931 | 0.90021 |
| 102942 | 2450 | 0.89832 | 0.901 |
| 105042 | 2500 | 0.90712 | 0.90001 |
| 107142 | 2550 | 0.90585 | 0.99919 |
| 109242 | 2600 | 0.91243 | 0.89061 |
| 111342 | 2650 | 0.89371 | 0.89723 |
| 113442 | 2700 | 0.91137 | 0.89882 |
| 115542 | 2750 | 0.88267 | 0.89917 |
| 117642 | 2800 | 0.87983 | 0.89138 |
| 119742 | 2850 | 0.92762 | 1 |
| 121842 | 2900 | 0.89269 | 0.88501 |
| 123942 | 2950 | 0.90895 | 0.89627 |
| 126042 | 3000 | 0.90821 | 1 |
| 128142 | 3050 | 0.8759 | 0.89343 |
| 130242 | 3100 | 0.89264 | 0.89806 |
| 132342 | 3150 | 0.88832 | 0.89378 |
| 134442 | 3200 | 0.89427 | 0.8996 |
| 136542 | 3250 | 0.89416 | 0.99623 |
| 138642 | 3300 | 0.88658 | 0.99211 |
| 140742 | 3350 | 0.88537 | 0.88549 |
| 142842 | 3400 | 0.89313 | 0.87078 |
| 144942 | 3450 | 0.89558 | 0.89502 |
| 147042 | 3500 | 0.88549 | 0.97491 |
| 149142 | 3550 | 0.89588 | 0.99935 |
| 151242 | 3600 | 0.88892 | 0.89894 |
| 153342 | 3650 | 0.90885 | 0.88171 |
| 155442 | 3700 | 0.90799 | 0.89737 |
| 157542 | 3750 | 0.89415 | 0.88707 |
| 159642 | 3800 | 0.90001 | 0.90079 |
| 161742 | 3850 | 0.89643 | 0.89395 |
| 163842 | 3900 | 0.89616 | 0.89601 |
| 165942 | 3950 | 0.90203 | 0.81682 |
| 168042 | 4000 | 0.88816 | 0.99507 |
| 170142 | 4050 | 0.89205 | 0.89195 |
| 172242 | 4100 | 0.89698 | 0.88583 |
| 174342 | 4150 | 0.89948 | 0.88322 |
| 176442 | 4200 | 0.90201 | 0.89158 |
| 178542 | 4250 | 0.89373 | 0.89302 |
| 180642 | 4300 | 0.90173 | 0.88883 |
| 182742 | 4350 | 0.89775 | 0.88557 |
| 184842 | 4400 | 0.90724 | 0.89385 |
| 186942 | 4450 | 0.89137 | 0.90642 |
| 189042 | 4500 | 0.88354 | 0.89635 |
| 191142 | 4550 | 0.8921 | 0.8929 |
| 193242 | 4600 | 0.90086 | 0.89048 |
| 195342 | 4650 | 0.88832 | 0.87278 |
| 197442 | 4700 | 0.90174 | 0.89189 |
| 199542 | 4750 | 0.88748 | 0.90056 |
| 201642 | 4800 | 0.89811 | 0.8915 |
| 203742 | 4850 | 0.90421 | 0.89319 |
| 205842 | 4900 | 0.88926 | 0.89197 |
| 207942 | 4950 | 0.89254 | 0.88448 |

</details>
