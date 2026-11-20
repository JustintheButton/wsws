# ws17_written_sr_d90_s42

State: **completed**. Record made 2026-11-20 19:05:05 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_sr_d90_s42

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | sr_stats_d90.md |
| reply file sha256 | 097a567f58e2499e1a23953d4bcfe35865c52cc16bf73b64f0356328b1867bd1 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 804 / 2523 / 475135 |
| written on top of | random_init |
| largest written value | 1928.8 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11079 (after 42 steps) |
| best score | 0.96073 (after 29442 steps) |
| mean of the last 10 evaluations | 0.92251 |
| lowest of the last 10 evaluations | 0.90063 |
| last evaluation | 0.92342 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99016 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.089012 / 9.9017e-05 |
| validation loss, first / lowest / last | 0.086367 / 0.0083296 / 0.047476 |
| action error of the sampling diagnostic, last | 12.266 |
| largest gradient norm | 997.87 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | ws17 RTX A5000 |
| host name | iris-ws-17.stanford.edu |
| GPU | NVIDIA RTX A5000 24 GB (shared with another user job) |
| note | none |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-20 07:19:47 UTC |
| ended | 2026-11-20 18:25:36 UTC |
| wall-clock time (hours) | 11.097 |
| of which training steps | 6.3469 |
| of which rollouts | 1.9057 |
| of which validation | 2.0403 |
| of which sampling diagnostic | 0.76432 |
| of which checkpoints | 0.037838 |
| in no phase (start-up, pauses, restarts) | 0.0020092 |
| steps per second while training | 9.1908 |
| seconds per rollout | 68.607 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_sr_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_sr_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.086686 0.085029 0.096209 0.091908 0.091583 0.07593 0.089911 0.09626 0.099902 0.085706 |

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
- [sr_stats_d90.md](sr_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11079 | 0.11551 |
| 2142 | 50 | 0.83646 | 0.87515 |
| 4242 | 100 | 0.917 | 0.98163 |
| 6342 | 150 | 0.94203 | 0.96601 |
| 8442 | 200 | 0.92718 | 0.9881 |
| 10542 | 250 | 0.93128 | 0.99486 |
| 12642 | 300 | 0.91479 | 0.68056 |
| 14742 | 350 | 0.93418 | 0.82805 |
| 16842 | 400 | 0.94871 | 0.9994 |
| 18942 | 450 | 0.91672 | 0.98056 |
| 21042 | 500 | 0.9361 | 0.83274 |
| 23142 | 550 | 0.93629 | 0.83579 |
| 25242 | 600 | 0.923 | 0.83109 |
| 27342 | 650 | 0.93564 | 0.82708 |
| 29442 | 700 | 0.96073 | 0.83264 |
| 31542 | 750 | 0.91867 | 0.834 |
| 33642 | 800 | 0.90165 | 0.83369 |
| 35742 | 850 | 0.91855 | 0.83399 |
| 37842 | 900 | 0.92486 | 0.83264 |
| 39942 | 950 | 0.94619 | 0.8335 |
| 42042 | 1000 | 0.94656 | 0.83372 |
| 44142 | 1050 | 0.90109 | 0.83334 |
| 46242 | 1100 | 0.93873 | 0.83381 |
| 48342 | 1150 | 0.94103 | 0.83152 |
| 50442 | 1200 | 0.93942 | 0.82816 |
| 52542 | 1250 | 0.89459 | 0.83326 |
| 54642 | 1300 | 0.88201 | 0.82971 |
| 56742 | 1350 | 0.92524 | 0.99997 |
| 58842 | 1400 | 0.89913 | 0.83338 |
| 60942 | 1450 | 0.9186 | 0.83379 |
| 63042 | 1500 | 0.92461 | 0.9818 |
| 65142 | 1550 | 0.90872 | 0.83371 |
| 67242 | 1600 | 0.94181 | 0.8289 |
| 69342 | 1650 | 0.93937 | 0.91046 |
| 71442 | 1700 | 0.92013 | 0.83371 |
| 73542 | 1750 | 0.9207 | 0.83579 |
| 75642 | 1800 | 0.93893 | 0.82986 |
| 77742 | 1850 | 0.95701 | 0.83332 |
| 79842 | 1900 | 0.93877 | 0.83364 |
| 81942 | 1950 | 0.90193 | 0.82765 |
| 84042 | 2000 | 0.92044 | 0.83249 |
| 86142 | 2050 | 0.92155 | 0.83348 |
| 88242 | 2100 | 0.92598 | 0.99142 |
| 90342 | 2150 | 0.92342 | 0.90643 |
| 92442 | 2200 | 0.93614 | 0.99677 |
| 94542 | 2250 | 0.90878 | 0.99853 |
| 96642 | 2300 | 0.90699 | 0.99475 |
| 98742 | 2350 | 0.90682 | 0.83148 |
| 100842 | 2400 | 0.92508 | 0.842 |
| 102942 | 2450 | 0.92812 | 0.9126 |
| 105042 | 2500 | 0.93857 | 0.99726 |
| 107142 | 2550 | 0.92485 | 0.9983 |
| 109242 | 2600 | 0.92372 | 0.99706 |
| 111342 | 2650 | 0.92536 | 1 |
| 113442 | 2700 | 0.92133 | 0.90992 |
| 115542 | 2750 | 0.94192 | 0.99482 |
| 117642 | 2800 | 0.93686 | 0.99545 |
| 119742 | 2850 | 0.93415 | 0.99447 |
| 121842 | 2900 | 0.92052 | 1 |
| 123942 | 2950 | 0.91814 | 1 |
| 126042 | 3000 | 0.90176 | 0.99623 |
| 128142 | 3050 | 0.93929 | 1 |
| 130242 | 3100 | 0.9198 | 0.99856 |
| 132342 | 3150 | 0.90225 | 1 |
| 134442 | 3200 | 0.93973 | 0.98796 |
| 136542 | 3250 | 0.93995 | 0.99894 |
| 138642 | 3300 | 0.92069 | 0.99326 |
| 140742 | 3350 | 0.91775 | 0.99827 |
| 142842 | 3400 | 0.90215 | 1 |
| 144942 | 3450 | 0.91935 | 0.99149 |
| 147042 | 3500 | 0.91989 | 0.99463 |
| 149142 | 3550 | 0.91752 | 0.9951 |
| 151242 | 3600 | 0.91921 | 0.99569 |
| 153342 | 3650 | 0.91824 | 0.9921 |
| 155442 | 3700 | 0.91592 | 0.997 |
| 157542 | 3750 | 0.9376 | 0.99871 |
| 159642 | 3800 | 0.91845 | 0.98779 |
| 161742 | 3850 | 0.91808 | 0.98139 |
| 163842 | 3900 | 0.91929 | 0.99287 |
| 165942 | 3950 | 0.91809 | 0.99356 |
| 168042 | 4000 | 0.91884 | 0.99602 |
| 170142 | 4050 | 0.91926 | 0.99949 |
| 172242 | 4100 | 0.93088 | 0.99236 |
| 174342 | 4150 | 0.91897 | 0.99555 |
| 176442 | 4200 | 0.93875 | 0.98455 |
| 178542 | 4250 | 0.91936 | 0.9987 |
| 180642 | 4300 | 0.90144 | 0.9978 |
| 182742 | 4350 | 0.93338 | 1 |
| 184842 | 4400 | 0.91778 | 1 |
| 186942 | 4450 | 0.91938 | 0.99935 |
| 189042 | 4500 | 0.91892 | 0.98952 |
| 191142 | 4550 | 0.93981 | 0.99545 |
| 193242 | 4600 | 0.90958 | 1 |
| 195342 | 4650 | 0.91354 | 0.99835 |
| 197442 | 4700 | 0.9198 | 0.98252 |
| 199542 | 4750 | 0.93968 | 0.99887 |
| 201642 | 4800 | 0.90063 | 0.99441 |
| 203742 | 4850 | 0.91916 | 0.99858 |
| 205842 | 4900 | 0.94054 | 0.99434 |
| 207942 | 4950 | 0.92342 | 0.99016 |

</details>
