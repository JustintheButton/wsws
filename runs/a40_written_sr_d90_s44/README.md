# a40_written_sr_d90_s44

State: **completed**. Record made 2026-11-21 00:39:49 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_sr_d90_s44

## What was run

|  |  |
|---|---|
| condition | statistics start (baseline, no language model): the same construction on the usual random network, only the channels it uses cleared |
| training demonstrations | 90 |
| training seed | 44 |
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
| score at the first evaluation | 0.10545 (after 42 steps) |
| best score | 0.95924 (after 189042 steps) |
| mean of the last 10 evaluations | 0.95416 |
| lowest of the last 10 evaluations | 0.94299 |
| last evaluation | 0.95737 (after 207942 steps) |
| score from training start positions, last evaluation | 0.84643 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.087091 / 8.2626e-05 |
| validation loss, first / lowest / last | 0.090318 / 0.0082534 / 0.048449 |
| action error of the sampling diagnostic, last | 8.992 |
| largest gradient norm | 893.23 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 1 of 2, not under MPS) |
| note | 3 training runs at once on GPU 1, 6 CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-20 19:25:17 UTC |
| ended | 2026-11-21 00:28:13 UTC |
| wall-clock time (hours) | 5.0489 |
| of which training steps | 3.0347 |
| of which rollouts | 0.87219 |
| of which validation | 0.80857 |
| of which sampling diagnostic | 0.25809 |
| of which checkpoints | 0.072135 |
| in no phase (start-up, pauses, restarts) | 0.0032287 |
| steps per second while training | 19.222 |
| seconds per rollout | 31.399 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_sr_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_sr_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.094373 0.092491 0.084818 0.086087 0.089368 0.088775 0.081456 0.083754 0.083615 0.082871 |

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
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [sr_stats_d90.md](sr_stats_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10545 | 0.12151 |
| 2142 | 50 | 0.8203 | 0.92795 |
| 4242 | 100 | 0.90299 | 0.9862 |
| 6342 | 150 | 0.92378 | 0.98875 |
| 8442 | 200 | 0.93459 | 0.991 |
| 10542 | 250 | 0.92083 | 0.99454 |
| 12642 | 300 | 0.89818 | 0.99558 |
| 14742 | 350 | 0.92799 | 0.9867 |
| 16842 | 400 | 0.91535 | 0.9289 |
| 18942 | 450 | 0.91786 | 0.8973 |
| 21042 | 500 | 0.91569 | 0.80126 |
| 23142 | 550 | 0.91504 | 0.99947 |
| 25242 | 600 | 0.90908 | 0.93164 |
| 27342 | 650 | 0.90138 | 0.8562 |
| 29442 | 700 | 0.91371 | 0.93621 |
| 31542 | 750 | 0.90649 | 0.9138 |
| 33642 | 800 | 0.91756 | 0.85333 |
| 35742 | 850 | 0.92025 | 0.9122 |
| 37842 | 900 | 0.91635 | 0.96009 |
| 39942 | 950 | 0.91537 | 0.83658 |
| 42042 | 1000 | 0.91738 | 0.83045 |
| 44142 | 1050 | 0.9334 | 0.83196 |
| 46242 | 1100 | 0.92261 | 0.80918 |
| 48342 | 1150 | 0.91765 | 0.85278 |
| 50442 | 1200 | 0.92124 | 0.87911 |
| 52542 | 1250 | 0.89775 | 0.78078 |
| 54642 | 1300 | 0.91761 | 0.83637 |
| 56742 | 1350 | 0.93019 | 0.80719 |
| 58842 | 1400 | 0.93848 | 0.8334 |
| 60942 | 1450 | 0.92522 | 0.82693 |
| 63042 | 1500 | 0.91874 | 0.83576 |
| 65142 | 1550 | 0.94927 | 0.83511 |
| 67242 | 1600 | 0.92724 | 0.82226 |
| 69342 | 1650 | 0.93582 | 0.77819 |
| 71442 | 1700 | 0.94243 | 0.89842 |
| 73542 | 1750 | 0.93905 | 0.84059 |
| 75642 | 1800 | 0.957 | 0.75015 |
| 77742 | 1850 | 0.91226 | 0.77666 |
| 79842 | 1900 | 0.93667 | 0.88971 |
| 81942 | 1950 | 0.95138 | 0.99966 |
| 84042 | 2000 | 0.95126 | 0.88929 |
| 86142 | 2050 | 0.9493 | 0.91538 |
| 88242 | 2100 | 0.94883 | 0.87304 |
| 90342 | 2150 | 0.94266 | 0.83639 |
| 92442 | 2200 | 0.94938 | 0.99644 |
| 94542 | 2250 | 0.94827 | 0.7543 |
| 96642 | 2300 | 0.94096 | 0.88423 |
| 98742 | 2350 | 0.94959 | 0.88144 |
| 100842 | 2400 | 0.94255 | 0.88515 |
| 102942 | 2450 | 0.94412 | 0.86353 |
| 105042 | 2500 | 0.95351 | 0.84029 |
| 107142 | 2550 | 0.95809 | 0.87773 |
| 109242 | 2600 | 0.9497 | 0.85884 |
| 111342 | 2650 | 0.95212 | 0.86811 |
| 113442 | 2700 | 0.95007 | 0.87956 |
| 115542 | 2750 | 0.95012 | 0.88131 |
| 117642 | 2800 | 0.95456 | 0.8492 |
| 119742 | 2850 | 0.95688 | 0.86422 |
| 121842 | 2900 | 0.95823 | 0.8457 |
| 123942 | 2950 | 0.95531 | 0.84165 |
| 126042 | 3000 | 0.95854 | 0.97565 |
| 128142 | 3050 | 0.95496 | 0.88432 |
| 130242 | 3100 | 0.95748 | 0.89098 |
| 132342 | 3150 | 0.95478 | 0.8429 |
| 134442 | 3200 | 0.95661 | 0.84014 |
| 136542 | 3250 | 0.95851 | 0.84203 |
| 138642 | 3300 | 0.95531 | 0.84507 |
| 140742 | 3350 | 0.95274 | 0.83527 |
| 142842 | 3400 | 0.95452 | 0.79611 |
| 144942 | 3450 | 0.95424 | 0.84595 |
| 147042 | 3500 | 0.95637 | 0.83979 |
| 149142 | 3550 | 0.95667 | 0.84666 |
| 151242 | 3600 | 0.95718 | 0.83976 |
| 153342 | 3650 | 0.95705 | 0.83101 |
| 155442 | 3700 | 0.95648 | 0.839 |
| 157542 | 3750 | 0.95621 | 0.84015 |
| 159642 | 3800 | 0.95691 | 0.84213 |
| 161742 | 3850 | 0.95914 | 0.84073 |
| 163842 | 3900 | 0.95802 | 0.83867 |
| 165942 | 3950 | 0.9568 | 0.83207 |
| 168042 | 4000 | 0.95505 | 0.84318 |
| 170142 | 4050 | 0.95499 | 0.83706 |
| 172242 | 4100 | 0.95786 | 0.83313 |
| 174342 | 4150 | 0.95746 | 0.84259 |
| 176442 | 4200 | 0.95657 | 0.83832 |
| 178542 | 4250 | 0.95872 | 0.84806 |
| 180642 | 4300 | 0.95788 | 0.84688 |
| 182742 | 4350 | 0.95028 | 0.83998 |
| 184842 | 4400 | 0.95709 | 0.83942 |
| 186942 | 4450 | 0.93938 | 0.84239 |
| 189042 | 4500 | 0.95924 | 0.79675 |
| 191142 | 4550 | 0.94955 | 0.83806 |
| 193242 | 4600 | 0.9587 | 0.73707 |
| 195342 | 4650 | 0.95523 | 0.83313 |
| 197442 | 4700 | 0.95799 | 0.83407 |
| 199542 | 4750 | 0.95504 | 0.81205 |
| 201642 | 4800 | 0.94299 | 0.84497 |
| 203742 | 4850 | 0.95719 | 0.84603 |
| 205842 | 4900 | 0.94826 | 0.84674 |
| 207942 | 4950 | 0.95737 | 0.84643 |

</details>
