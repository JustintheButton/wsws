# ws17_written_sr_d90_s43

State: **completed**. Record made 2026-11-21 00:40:05 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_sr_d90_s43

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 43 |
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
| score at the first evaluation | 0.093031 (after 42 steps) |
| best score | 0.97645 (after 21042 steps) |
| mean of the last 10 evaluations | 0.93513 |
| lowest of the last 10 evaluations | 0.91885 |
| last evaluation | 0.91885 (after 207942 steps) |
| score from training start positions, last evaluation | 0.98518 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.088106 / 0.00011445 |
| validation loss, first / lowest / last | 0.08655 / 0.0083498 / 0.045688 |
| action error of the sampling diagnostic, last | 5.181 |
| largest gradient norm | 1225.4 |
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
| started | 2026-11-20 18:28:21 UTC |
| ended | 2026-11-20 22:55:35 UTC |
| wall-clock time (hours) | 4.4538 |
| of which training steps | 2.7639 |
| of which rollouts | 0.59259 |
| of which validation | 0.77275 |
| of which sampling diagnostic | 0.2896 |
| of which checkpoints | 0.033023 |
| in no phase (start-up, pauses, restarts) | 0.0019924 |
| steps per second while training | 21.106 |
| seconds per rollout | 21.333 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_sr_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_sr_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.075704 0.079458 0.085934 0.086208 0.08544 0.09296 0.099718 0.10165 0.084132 0.092494 |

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
- [sr_stats_d90.md](sr_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.093031 | 0.13141 |
| 2142 | 50 | 0.83094 | 0.9575 |
| 4242 | 100 | 0.91449 | 0.97322 |
| 6342 | 150 | 0.93055 | 0.96819 |
| 8442 | 200 | 0.95284 | 0.99477 |
| 10542 | 250 | 0.92838 | 0.99481 |
| 12642 | 300 | 0.91394 | 0.70135 |
| 14742 | 350 | 0.97164 | 0.98744 |
| 16842 | 400 | 0.9291 | 0.87277 |
| 18942 | 450 | 0.91202 | 0.99439 |
| 21042 | 500 | 0.97645 | 0.99694 |
| 23142 | 550 | 0.93626 | 1 |
| 25242 | 600 | 0.93339 | 0.83348 |
| 27342 | 650 | 0.97469 | 1 |
| 29442 | 700 | 0.90419 | 0.83218 |
| 31542 | 750 | 0.91919 | 1 |
| 33642 | 800 | 0.9344 | 0.85495 |
| 35742 | 850 | 0.93262 | 0.83168 |
| 37842 | 900 | 0.9403 | 1 |
| 39942 | 950 | 0.93292 | 0.99885 |
| 42042 | 1000 | 0.91915 | 0.81136 |
| 44142 | 1050 | 0.93716 | 1 |
| 46242 | 1100 | 0.93364 | 0.83449 |
| 48342 | 1150 | 0.93714 | 0.84241 |
| 50442 | 1200 | 0.93884 | 0.75428 |
| 52542 | 1250 | 0.93757 | 0.82863 |
| 54642 | 1300 | 0.93735 | 0.83311 |
| 56742 | 1350 | 0.95718 | 0.83337 |
| 58842 | 1400 | 0.95227 | 0.99693 |
| 60942 | 1450 | 0.95774 | 0.89567 |
| 63042 | 1500 | 0.93652 | 0.72152 |
| 65142 | 1550 | 0.95439 | 0.82426 |
| 67242 | 1600 | 0.95329 | 0.72677 |
| 69342 | 1650 | 0.93554 | 0.83337 |
| 71442 | 1700 | 0.97526 | 0.83447 |
| 73542 | 1750 | 0.91538 | 0.89997 |
| 75642 | 1800 | 0.91728 | 0.9146 |
| 77742 | 1850 | 0.9432 | 0.99063 |
| 79842 | 1900 | 0.938 | 0.83462 |
| 81942 | 1950 | 0.93799 | 0.74554 |
| 84042 | 2000 | 0.95347 | 0.83408 |
| 86142 | 2050 | 0.91213 | 0.82259 |
| 88242 | 2100 | 0.93792 | 0.83155 |
| 90342 | 2150 | 0.90903 | 0.82578 |
| 92442 | 2200 | 0.9377 | 0.73173 |
| 94542 | 2250 | 0.93501 | 0.83341 |
| 96642 | 2300 | 0.93109 | 0.74643 |
| 98742 | 2350 | 0.94651 | 0.83365 |
| 100842 | 2400 | 0.95638 | 0.81376 |
| 102942 | 2450 | 0.94422 | 0.92807 |
| 105042 | 2500 | 0.95547 | 0.79031 |
| 107142 | 2550 | 0.92686 | 0.79984 |
| 109242 | 2600 | 0.92542 | 0.90881 |
| 111342 | 2650 | 0.92851 | 0.83394 |
| 113442 | 2700 | 0.92766 | 0.83397 |
| 115542 | 2750 | 0.95375 | 0.83063 |
| 117642 | 2800 | 0.89854 | 0.77103 |
| 119742 | 2850 | 0.91763 | 0.83513 |
| 121842 | 2900 | 0.91901 | 0.8315 |
| 123942 | 2950 | 0.93103 | 0.82687 |
| 126042 | 3000 | 0.93145 | 0.82706 |
| 128142 | 3050 | 0.91786 | 0.89377 |
| 130242 | 3100 | 0.92811 | 0.83387 |
| 132342 | 3150 | 0.93913 | 0.83356 |
| 134442 | 3200 | 0.91881 | 0.83128 |
| 136542 | 3250 | 0.94753 | 0.83163 |
| 138642 | 3300 | 0.93255 | 0.82989 |
| 140742 | 3350 | 0.93038 | 0.8317 |
| 142842 | 3400 | 0.92716 | 0.83404 |
| 144942 | 3450 | 0.92869 | 0.83365 |
| 147042 | 3500 | 0.92804 | 0.83404 |
| 149142 | 3550 | 0.92871 | 0.80557 |
| 151242 | 3600 | 0.93239 | 0.97372 |
| 153342 | 3650 | 0.92926 | 0.82923 |
| 155442 | 3700 | 0.9383 | 0.7361 |
| 157542 | 3750 | 0.91887 | 0.69213 |
| 159642 | 3800 | 0.93181 | 0.75889 |
| 161742 | 3850 | 0.92932 | 0.72038 |
| 163842 | 3900 | 0.91843 | 0.91313 |
| 165942 | 3950 | 0.91928 | 0.8873 |
| 168042 | 4000 | 0.91723 | 0.98937 |
| 170142 | 4050 | 0.92592 | 0.98921 |
| 172242 | 4100 | 0.92974 | 0.98762 |
| 174342 | 4150 | 0.93022 | 0.98967 |
| 176442 | 4200 | 0.92604 | 0.89165 |
| 178542 | 4250 | 0.93886 | 0.98864 |
| 180642 | 4300 | 0.93912 | 0.99696 |
| 182742 | 4350 | 0.91726 | 0.9623 |
| 184842 | 4400 | 0.94739 | 0.98852 |
| 186942 | 4450 | 0.94799 | 0.94906 |
| 189042 | 4500 | 0.93969 | 0.9966 |
| 191142 | 4550 | 0.93177 | 0.98281 |
| 193242 | 4600 | 0.93874 | 0.99176 |
| 195342 | 4650 | 0.93905 | 0.89659 |
| 197442 | 4700 | 0.93724 | 0.94738 |
| 199542 | 4750 | 0.93651 | 0.95507 |
| 201642 | 4800 | 0.93668 | 1 |
| 203742 | 4850 | 0.93783 | 0.89056 |
| 205842 | 4900 | 0.93493 | 0.99484 |
| 207942 | 4950 | 0.91885 | 0.98518 |

</details>
