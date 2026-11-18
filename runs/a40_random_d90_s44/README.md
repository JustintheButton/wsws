# a40_random_d90_s44

State: **completed**. Record made 2026-11-18 21:10:40 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d90_s44

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 44 |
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
| score at the first evaluation | 0.12441 (after 42 steps) |
| best score | 0.93953 (after 102942 steps) |
| mean of the last 10 evaluations | 0.89274 |
| lowest of the last 10 evaluations | 0.87214 |
| last evaluation | 0.89086 (after 207942 steps) |
| score from training start positions, last evaluation | 0.90323 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 12642 steps (= epoch 301 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.94867 / 8.5272e-05 |
| validation loss, first / lowest / last | 0.89664 / 0.0095534 / 0.070666 |
| action error of the sampling diagnostic, last | 21.621 |
| largest gradient norm | 4.2771 |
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
| started | 2026-11-17 05:49:34 UTC |
| ended | 2026-11-18 20:16:26 UTC |
| wall-clock time (hours) | 38.448 |
| of which training steps | 21.414 |
| of which rollouts | 7.9113 |
| of which validation | 6.612 |
| of which sampling diagnostic | 2.3843 |
| of which checkpoints | 0.11949 |
| in no phase (start-up, pauses, restarts) | 0.0067751 |
| steps per second while training | 2.7241 |
| seconds per rollout | 284.81 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 1.0232 1.0324 1.032 1.0346 1.0264 1.0228 1.0171 1.0062 0.99764 0.98723 |

## Overrides on the command line

```
- training.seed=44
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
| 42 | 0 | 0.12441 | 0.11798 |
| 2142 | 50 | 0.30465 | 0.37075 |
| 4242 | 100 | 0.71714 | 0.66902 |
| 6342 | 150 | 0.89209 | 0.93284 |
| 8442 | 200 | 0.89939 | 0.97456 |
| 10542 | 250 | 0.89577 | 0.97796 |
| 12642 | 300 | 0.90703 | 0.98216 |
| 14742 | 350 | 0.91694 | 0.96857 |
| 16842 | 400 | 0.90063 | 0.98875 |
| 18942 | 450 | 0.90313 | 0.82936 |
| 21042 | 500 | 0.89804 | 0.83359 |
| 23142 | 550 | 0.90556 | 0.99044 |
| 25242 | 600 | 0.88488 | 0.99943 |
| 27342 | 650 | 0.89106 | 0.75208 |
| 29442 | 700 | 0.91285 | 0.99615 |
| 31542 | 750 | 0.92641 | 0.92911 |
| 33642 | 800 | 0.89205 | 0.98191 |
| 35742 | 850 | 0.91249 | 0.83827 |
| 37842 | 900 | 0.87795 | 1 |
| 39942 | 950 | 0.93181 | 0.99964 |
| 42042 | 1000 | 0.93148 | 0.92041 |
| 44142 | 1050 | 0.93479 | 0.83422 |
| 46242 | 1100 | 0.88223 | 0.81661 |
| 48342 | 1150 | 0.91555 | 0.8373 |
| 50442 | 1200 | 0.93705 | 1 |
| 52542 | 1250 | 0.91093 | 0.82071 |
| 54642 | 1300 | 0.93401 | 0.9978 |
| 56742 | 1350 | 0.9152 | 0.99169 |
| 58842 | 1400 | 0.93113 | 0.95615 |
| 60942 | 1450 | 0.87514 | 0.96463 |
| 63042 | 1500 | 0.93427 | 0.83417 |
| 65142 | 1550 | 0.91681 | 0.83351 |
| 67242 | 1600 | 0.89698 | 0.83159 |
| 69342 | 1650 | 0.91568 | 0.83381 |
| 71442 | 1700 | 0.92068 | 0.99035 |
| 73542 | 1750 | 0.91756 | 0.83547 |
| 75642 | 1800 | 0.91116 | 1 |
| 77742 | 1850 | 0.93553 | 0.99962 |
| 79842 | 1900 | 0.93271 | 0.83469 |
| 81942 | 1950 | 0.90963 | 1 |
| 84042 | 2000 | 0.91092 | 0.9971 |
| 86142 | 2050 | 0.93218 | 0.99116 |
| 88242 | 2100 | 0.91496 | 0.99981 |
| 90342 | 2150 | 0.91556 | 0.95308 |
| 92442 | 2200 | 0.90996 | 0.9932 |
| 94542 | 2250 | 0.90049 | 0.92116 |
| 96642 | 2300 | 0.9119 | 1 |
| 98742 | 2350 | 0.89413 | 0.93537 |
| 100842 | 2400 | 0.9112 | 1 |
| 102942 | 2450 | 0.93953 | 1 |
| 105042 | 2500 | 0.90165 | 0.97507 |
| 107142 | 2550 | 0.91778 | 0.99704 |
| 109242 | 2600 | 0.90299 | 0.99501 |
| 111342 | 2650 | 0.8923 | 1 |
| 113442 | 2700 | 0.91954 | 1 |
| 115542 | 2750 | 0.91735 | 1 |
| 117642 | 2800 | 0.92315 | 0.99893 |
| 119742 | 2850 | 0.91108 | 1 |
| 121842 | 2900 | 0.93457 | 0.99926 |
| 123942 | 2950 | 0.91155 | 0.98929 |
| 126042 | 3000 | 0.91341 | 1 |
| 128142 | 3050 | 0.91228 | 1 |
| 130242 | 3100 | 0.9133 | 0.99483 |
| 132342 | 3150 | 0.91296 | 0.99827 |
| 134442 | 3200 | 0.93825 | 0.9985 |
| 136542 | 3250 | 0.88959 | 1 |
| 138642 | 3300 | 0.889 | 0.99277 |
| 140742 | 3350 | 0.91167 | 0.86507 |
| 142842 | 3400 | 0.89827 | 1 |
| 144942 | 3450 | 0.89312 | 0.99266 |
| 147042 | 3500 | 0.89237 | 0.9988 |
| 149142 | 3550 | 0.9005 | 0.99741 |
| 151242 | 3600 | 0.89855 | 0.99869 |
| 153342 | 3650 | 0.91873 | 1 |
| 155442 | 3700 | 0.91276 | 0.99359 |
| 157542 | 3750 | 0.90185 | 0.99452 |
| 159642 | 3800 | 0.89401 | 0.9987 |
| 161742 | 3850 | 0.90587 | 1 |
| 163842 | 3900 | 0.90143 | 0.96942 |
| 165942 | 3950 | 0.92235 | 0.9243 |
| 168042 | 4000 | 0.91698 | 0.92336 |
| 170142 | 4050 | 0.87289 | 0.98524 |
| 172242 | 4100 | 0.90002 | 0.92736 |
| 174342 | 4150 | 0.91235 | 0.91955 |
| 176442 | 4200 | 0.8981 | 0.92574 |
| 178542 | 4250 | 0.89083 | 0.92542 |
| 180642 | 4300 | 0.93059 | 0.92609 |
| 182742 | 4350 | 0.91747 | 0.92202 |
| 184842 | 4400 | 0.88116 | 0.92729 |
| 186942 | 4450 | 0.90013 | 0.9237 |
| 189042 | 4500 | 0.89744 | 0.92234 |
| 191142 | 4550 | 0.89757 | 0.91633 |
| 193242 | 4600 | 0.88595 | 0.91862 |
| 195342 | 4650 | 0.90022 | 0.91289 |
| 197442 | 4700 | 0.88118 | 0.91706 |
| 199542 | 4750 | 0.87214 | 0.9071 |
| 201642 | 4800 | 0.90081 | 0.91182 |
| 203742 | 4850 | 0.89609 | 0.91329 |
| 205842 | 4900 | 0.90512 | 0.90409 |
| 207942 | 4950 | 0.89086 | 0.90323 |

</details>
