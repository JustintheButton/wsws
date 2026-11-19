# a40_written_d_d90_s42

State: **completed**. Record made 2026-11-19 02:52:20 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_d_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | d_oneshot.md |
| reply file sha256 | a408f3ca90252a1574d5545b4a105c932a1d3227bc99ca8d67c7690378af2cef |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 324 / 324 / 181268 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10193 (after 42 steps) |
| best score | 0.97202 (after 16842 steps) |
| mean of the last 10 evaluations | 0.91154 |
| lowest of the last 10 evaluations | 0.89679 |
| last evaluation | 0.91849 (after 207942 steps) |
| score from training start positions, last evaluation | 0.83305 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.23482 / 7.3655e-05 |
| validation loss, first / lowest / last | 0.22045 / 0.0086466 / 0.056774 |
| action error of the sampling diagnostic, last | 1.2842 |
| largest gradient norm | 10.395 |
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
| started | 2026-11-17 06:11:51 UTC |
| ended | 2026-11-18 21:19:25 UTC |
| wall-clock time (hours) | 39.126 |
| of which training steps | 22.047 |
| of which rollouts | 7.7324 |
| of which validation | 6.767 |
| of which sampling diagnostic | 2.4506 |
| of which checkpoints | 0.12201 |
| in no phase (start-up, pauses, restarts) | 0.0072979 |
| steps per second while training | 2.6459 |
| seconds per rollout | 278.37 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_d_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_d_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.2425 0.22278 0.26099 0.25958 0.25031 0.21655 0.25118 0.24871 0.26619 0.24524 |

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
- [d_oneshot.md](d_oneshot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10193 | 0.10992 |
| 2142 | 50 | 0.38208 | 0.29068 |
| 4242 | 100 | 0.91208 | 0.9591 |
| 6342 | 150 | 0.91566 | 0.99412 |
| 8442 | 200 | 0.90271 | 0.99002 |
| 10542 | 250 | 0.93785 | 0.99346 |
| 12642 | 300 | 0.9153 | 0.8259 |
| 14742 | 350 | 0.93574 | 0.83362 |
| 16842 | 400 | 0.97202 | 0.82218 |
| 18942 | 450 | 0.93416 | 1 |
| 21042 | 500 | 0.93404 | 0.83312 |
| 23142 | 550 | 0.95256 | 0.82898 |
| 25242 | 600 | 0.93671 | 0.83556 |
| 27342 | 650 | 0.95589 | 0.83097 |
| 29442 | 700 | 0.91737 | 0.83171 |
| 31542 | 750 | 0.91714 | 0.83447 |
| 33642 | 800 | 0.89306 | 0.82824 |
| 35742 | 850 | 0.93902 | 0.83428 |
| 37842 | 900 | 0.93974 | 0.8332 |
| 39942 | 950 | 0.93089 | 0.83403 |
| 42042 | 1000 | 0.91843 | 0.83597 |
| 44142 | 1050 | 0.93676 | 0.8321 |
| 46242 | 1100 | 0.93068 | 0.8345 |
| 48342 | 1150 | 0.95261 | 0.83154 |
| 50442 | 1200 | 0.87827 | 0.82642 |
| 52542 | 1250 | 0.92613 | 0.83206 |
| 54642 | 1300 | 0.93784 | 0.83346 |
| 56742 | 1350 | 0.91737 | 0.8325 |
| 58842 | 1400 | 0.91792 | 0.83217 |
| 60942 | 1450 | 0.92 | 0.8345 |
| 63042 | 1500 | 0.94346 | 0.83528 |
| 65142 | 1550 | 0.93731 | 0.83428 |
| 67242 | 1600 | 0.93741 | 0.83441 |
| 69342 | 1650 | 0.93785 | 0.83341 |
| 71442 | 1700 | 0.93897 | 0.82822 |
| 73542 | 1750 | 0.93806 | 0.83676 |
| 75642 | 1800 | 0.91627 | 0.82862 |
| 77742 | 1850 | 0.96129 | 0.82937 |
| 79842 | 1900 | 0.93483 | 0.83397 |
| 81942 | 1950 | 0.92617 | 0.82886 |
| 84042 | 2000 | 0.89687 | 0.83408 |
| 86142 | 2050 | 0.91865 | 0.8341 |
| 88242 | 2100 | 0.95756 | 0.83375 |
| 90342 | 2150 | 0.91708 | 0.83426 |
| 92442 | 2200 | 0.95486 | 0.83418 |
| 94542 | 2250 | 0.93376 | 0.83512 |
| 96642 | 2300 | 0.91673 | 0.83402 |
| 98742 | 2350 | 0.92431 | 0.82491 |
| 100842 | 2400 | 0.93695 | 0.8342 |
| 102942 | 2450 | 0.9041 | 0.83439 |
| 105042 | 2500 | 0.93796 | 0.83419 |
| 107142 | 2550 | 0.93878 | 0.83427 |
| 109242 | 2600 | 0.91913 | 0.82955 |
| 111342 | 2650 | 0.91388 | 0.83007 |
| 113442 | 2700 | 0.91907 | 0.82841 |
| 115542 | 2750 | 0.91289 | 0.82963 |
| 117642 | 2800 | 0.92265 | 0.83382 |
| 119742 | 2850 | 0.90084 | 0.82883 |
| 121842 | 2900 | 0.93785 | 0.83397 |
| 123942 | 2950 | 0.91877 | 0.83454 |
| 126042 | 3000 | 0.91588 | 0.83269 |
| 128142 | 3050 | 0.93781 | 0.8339 |
| 130242 | 3100 | 0.95508 | 0.83391 |
| 132342 | 3150 | 0.9189 | 0.83404 |
| 134442 | 3200 | 0.92006 | 0.83389 |
| 136542 | 3250 | 0.93766 | 0.8295 |
| 138642 | 3300 | 0.91773 | 0.83396 |
| 140742 | 3350 | 0.93449 | 0.83282 |
| 142842 | 3400 | 0.91217 | 0.83398 |
| 144942 | 3450 | 0.91957 | 0.83388 |
| 147042 | 3500 | 0.92351 | 0.8315 |
| 149142 | 3550 | 0.93962 | 0.83076 |
| 151242 | 3600 | 0.93549 | 0.82815 |
| 153342 | 3650 | 0.91859 | 0.8324 |
| 155442 | 3700 | 0.91818 | 0.83287 |
| 157542 | 3750 | 0.90187 | 0.83397 |
| 159642 | 3800 | 0.91551 | 0.8328 |
| 161742 | 3850 | 0.94016 | 0.83096 |
| 163842 | 3900 | 0.89929 | 0.83398 |
| 165942 | 3950 | 0.91835 | 0.83108 |
| 168042 | 4000 | 0.91774 | 0.83203 |
| 170142 | 4050 | 0.91633 | 0.8295 |
| 172242 | 4100 | 0.91322 | 0.83389 |
| 174342 | 4150 | 0.91662 | 0.83046 |
| 176442 | 4200 | 0.89815 | 0.83391 |
| 178542 | 4250 | 0.908 | 0.83031 |
| 180642 | 4300 | 0.91822 | 0.83095 |
| 182742 | 4350 | 0.90504 | 0.82964 |
| 184842 | 4400 | 0.91823 | 0.82783 |
| 186942 | 4450 | 0.89843 | 0.83272 |
| 189042 | 4500 | 0.91638 | 0.83396 |
| 191142 | 4550 | 0.90367 | 0.83403 |
| 193242 | 4600 | 0.91881 | 0.83399 |
| 195342 | 4650 | 0.91637 | 0.8328 |
| 197442 | 4700 | 0.89679 | 0.83223 |
| 199542 | 4750 | 0.91797 | 0.83402 |
| 201642 | 4800 | 0.91552 | 0.83113 |
| 203742 | 4850 | 0.91429 | 0.83398 |
| 205842 | 4900 | 0.89716 | 0.82825 |
| 207942 | 4950 | 0.91849 | 0.83305 |

</details>
