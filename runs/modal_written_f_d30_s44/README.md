# modal_written_f_d30_s44

State: **completed**. Record made 2026-11-17 20:46:28 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/modal_written_f_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves (network written with 90-demo information, reused at this demo count) |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | f_pilot.md |
| reply file sha256 | f767629532aabd03775954f64df3a2395ccda6168448ae3f7e555d8aa80fc32c |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 688 / 1821 / 1803985 |
| written on top of | random_init |
| largest written value | 90 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11261 (after 14 steps) |
| best score | 0.62015 (after 4214 steps) |
| mean of the last 10 evaluations | 0.53347 |
| lowest of the last 10 evaluations | 0.51438 |
| last evaluation | 0.52249 (after 207914 steps) |
| score from training start positions, last evaluation | 0.71349 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.041766 / 2.0645e-05 |
| validation loss, first / lowest / last | 0.041526 / 0.014682 / 0.058768 |
| action error of the sampling diagnostic, last | 0.95994 |
| largest gradient norm | 4.7276 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | Modal A10G |
| host name | not recorded (this record was made from the run's files, fetched to another machine) |
| GPU | NVIDIA A10G 24 GB (one per run, not shared; 6 CPU cores, 16 GB memory) |
| note | Modal workspace modalworkspace3, launched with modal_wsw.py |
| torch / python | not recorded |
| started | 2026-11-17 15:50:27 UTC |
| ended | 2026-11-17 20:43:23 UTC |
| wall-clock time (hours) | 4.8824 |
| of which training steps | 3.503 |
| of which rollouts | 0.84758 |
| of which validation | 0.13629 |
| of which sampling diagnostic | 0.32725 |
| of which checkpoints | 0.057535 |
| in no phase (start-up, pauses, restarts) | 0.01069 |
| steps per second while training | 16.652 |
| seconds per rollout | 30.513 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | Modal volume wsw-run (workspace modalworkspace3): runs/modal_written_f_d30_s44 |
| final checkpoint on that machine | Modal volume wsw-run (workspace modalworkspace3): runs/modal_written_f_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
| training demonstrations (max_train_episodes) | 30 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 15000 |
| batch size | 256 |
| evaluation every (epochs) | 150 |
| checkpoint every (epochs) | 150 |
| keep the last checkpoint | yes |
| validation every (epochs) | 30 |
| sampling diagnostic every (epochs) | 15 |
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
| validation every | 420 steps (30 epochs of 14 steps) |
| validation passes (spacings that differ) | 500 / 0 |
| evaluation every | 2100 steps (150 epochs of 14 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (15 epochs of 14 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.043679 0.046185 0.041646 0.039885 0.042815 0.046342 0.035514 0.037697 0.042085 0.041161 |

## Overrides on the command line

```
- training.seed=44
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/vol/pusht_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- task.dataset.max_train_episodes=30
- training.num_epochs=15000
- training.rollout_every=150
- training.checkpoint_every=150
- training.val_every=30
- training.sample_every=15
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [f_pilot.md](f_pilot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.11261 | 0.19576 |
| 2114 | 150 | 0.60901 | 0.71534 |
| 4214 | 300 | 0.62015 | 0.76228 |
| 6314 | 450 | 0.5828 | 0.85873 |
| 8414 | 600 | 0.52572 | 0.67601 |
| 10514 | 750 | 0.56231 | 0.83056 |
| 12614 | 900 | 0.56381 | 0.85262 |
| 14714 | 1050 | 0.58658 | 0.678 |
| 16814 | 1200 | 0.5547 | 0.69308 |
| 18914 | 1350 | 0.543 | 0.69386 |
| 21014 | 1500 | 0.54454 | 0.67467 |
| 23114 | 1650 | 0.56078 | 0.82261 |
| 25214 | 1800 | 0.53309 | 0.83289 |
| 27314 | 1950 | 0.56121 | 0.82416 |
| 29414 | 2100 | 0.55224 | 0.81381 |
| 31514 | 2250 | 0.5482 | 0.83435 |
| 33614 | 2400 | 0.54741 | 0.83043 |
| 35714 | 2550 | 0.56377 | 0.67542 |
| 37814 | 2700 | 0.55136 | 0.83362 |
| 39914 | 2850 | 0.55649 | 0.81794 |
| 42014 | 3000 | 0.51901 | 0.72321 |
| 44114 | 3150 | 0.57191 | 0.81963 |
| 46214 | 3300 | 0.53279 | 0.81222 |
| 48314 | 3450 | 0.54907 | 0.82187 |
| 50414 | 3600 | 0.54275 | 0.81567 |
| 52514 | 3750 | 0.54048 | 0.82015 |
| 54614 | 3900 | 0.5655 | 0.82279 |
| 56714 | 4050 | 0.58885 | 0.70249 |
| 58814 | 4200 | 0.5997 | 0.81919 |
| 60914 | 4350 | 0.55637 | 0.77758 |
| 63014 | 4500 | 0.57939 | 0.82734 |
| 65114 | 4650 | 0.53813 | 0.82985 |
| 67214 | 4800 | 0.55439 | 0.68033 |
| 69314 | 4950 | 0.54726 | 0.81979 |
| 71414 | 5100 | 0.57729 | 0.91835 |
| 73514 | 5250 | 0.56908 | 0.98591 |
| 75614 | 5400 | 0.55629 | 0.84562 |
| 77714 | 5550 | 0.55233 | 0.6912 |
| 79814 | 5700 | 0.55734 | 0.84794 |
| 81914 | 5850 | 0.55277 | 0.76738 |
| 84014 | 6000 | 0.521 | 0.91261 |
| 86114 | 6150 | 0.53788 | 0.9202 |
| 88214 | 6300 | 0.59485 | 0.78963 |
| 90314 | 6450 | 0.55816 | 0.77605 |
| 92414 | 6600 | 0.56302 | 0.78506 |
| 94514 | 6750 | 0.56974 | 0.78171 |
| 96614 | 6900 | 0.54251 | 0.85811 |
| 98714 | 7050 | 0.54245 | 0.66618 |
| 100814 | 7200 | 0.54734 | 0.91528 |
| 102914 | 7350 | 0.55256 | 0.78266 |
| 105014 | 7500 | 0.55827 | 0.77696 |
| 107114 | 7650 | 0.54066 | 0.8393 |
| 109214 | 7800 | 0.5751 | 0.77339 |
| 111314 | 7950 | 0.571 | 0.77312 |
| 113414 | 8100 | 0.54721 | 0.81089 |
| 115514 | 8250 | 0.52355 | 0.78398 |
| 117614 | 8400 | 0.50459 | 0.77904 |
| 119714 | 8550 | 0.56112 | 0.7803 |
| 121814 | 8700 | 0.55482 | 0.78407 |
| 123914 | 8850 | 0.53912 | 0.77361 |
| 126014 | 9000 | 0.56098 | 0.77995 |
| 128114 | 9150 | 0.57868 | 0.92647 |
| 130214 | 9300 | 0.52387 | 0.78603 |
| 132314 | 9450 | 0.53217 | 0.78214 |
| 134414 | 9600 | 0.5406 | 0.78312 |
| 136514 | 9750 | 0.53508 | 0.71564 |
| 138614 | 9900 | 0.56689 | 0.77924 |
| 140714 | 10050 | 0.56087 | 0.78806 |
| 142814 | 10200 | 0.5355 | 0.77854 |
| 144914 | 10350 | 0.56631 | 0.71037 |
| 147014 | 10500 | 0.52541 | 0.77696 |
| 149114 | 10650 | 0.55715 | 0.71596 |
| 151214 | 10800 | 0.53337 | 0.77462 |
| 153314 | 10950 | 0.50496 | 0.7805 |
| 155414 | 11100 | 0.51518 | 0.7788 |
| 157514 | 11250 | 0.514 | 0.71142 |
| 159614 | 11400 | 0.53381 | 0.7794 |
| 161714 | 11550 | 0.52704 | 0.77941 |
| 163814 | 11700 | 0.54707 | 0.78834 |
| 165914 | 11850 | 0.53048 | 0.76324 |
| 168014 | 12000 | 0.54749 | 0.71431 |
| 170114 | 12150 | 0.53672 | 0.77993 |
| 172214 | 12300 | 0.54242 | 0.74546 |
| 174314 | 12450 | 0.54124 | 0.78552 |
| 176414 | 12600 | 0.56575 | 0.78381 |
| 178514 | 12750 | 0.5401 | 0.78024 |
| 180614 | 12900 | 0.53692 | 0.7731 |
| 182714 | 13050 | 0.55336 | 0.76095 |
| 184814 | 13200 | 0.53816 | 0.77348 |
| 186914 | 13350 | 0.52717 | 0.78439 |
| 189014 | 13500 | 0.5411 | 0.71182 |
| 191114 | 13650 | 0.53586 | 0.77166 |
| 193214 | 13800 | 0.54264 | 0.71008 |
| 195314 | 13950 | 0.52472 | 0.75699 |
| 197414 | 14100 | 0.52914 | 0.77314 |
| 199514 | 14250 | 0.54098 | 0.78144 |
| 201614 | 14400 | 0.55104 | 0.71078 |
| 203714 | 14550 | 0.51438 | 0.74181 |
| 205814 | 14700 | 0.53238 | 0.71507 |
| 207914 | 14850 | 0.52249 | 0.71349 |

</details>
