# a40_w_written_a_d90_s44

State: **completed**. Record made 2026-11-20 04:38:44 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_a_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | a_d90_s44.md |
| reply file sha256 | 139ccb446bd0b60a7780ebfcaefa87da19b827646f460776f7dc35a802677cf0 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1126 / 1326 / 1531389 |
| written on top of | random_init |
| largest written value | 414.78 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.41509 (after 42 steps) |
| best score | 0.9786 (after 67242 steps) |
| mean of the last 10 evaluations | 0.95149 |
| lowest of the last 10 evaluations | 0.93474 |
| last evaluation | 0.93474 (after 207942 steps) |
| score from training start positions, last evaluation | 1 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.079016 / 5.1088e-05 |
| validation loss, first / lowest / last | 0.073001 / 0.0084835 / 0.060992 |
| action error of the sampling diagnostic, last | 0.58125 |
| largest gradient norm | 17.513 |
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
| started | 2026-11-19 11:09:15 UTC |
| ended | 2026-11-20 00:41:23 UTC |
| wall-clock time (hours) | 13.536 |
| of which training steps | 7.8405 |
| of which rollouts | 2.3595 |
| of which validation | 2.3653 |
| of which sampling diagnostic | 0.87258 |
| of which checkpoints | 0.091746 |
| in no phase (start-up, pauses, restarts) | 0.0059109 |
| steps per second while training | 7.44 |
| seconds per rollout | 84.942 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_a_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_a_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.098768 0.10184 0.082931 0.085776 0.091635 0.089911 0.073164 0.084139 0.094407 0.071665 |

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
- [a_d90_s44.md](a_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.41509 | 0.505 |
| 2142 | 50 | 0.78603 | 0.72233 |
| 4242 | 100 | 0.9024 | 0.98842 |
| 6342 | 150 | 0.8932 | 0.98777 |
| 8442 | 200 | 0.95292 | 0.99943 |
| 10542 | 250 | 0.95312 | 0.99086 |
| 12642 | 300 | 0.91788 | 0.98105 |
| 14742 | 350 | 0.91954 | 0.99474 |
| 16842 | 400 | 0.93262 | 1 |
| 18942 | 450 | 0.94802 | 0.98753 |
| 21042 | 500 | 0.95394 | 0.99496 |
| 23142 | 550 | 0.95707 | 0.9915 |
| 25242 | 600 | 0.9763 | 1 |
| 27342 | 650 | 0.94378 | 1 |
| 29442 | 700 | 0.94102 | 0.99838 |
| 31542 | 750 | 0.95319 | 0.9993 |
| 33642 | 800 | 0.94094 | 0.97934 |
| 35742 | 850 | 0.91226 | 0.99846 |
| 37842 | 900 | 0.95105 | 1 |
| 39942 | 950 | 0.95865 | 0.99159 |
| 42042 | 1000 | 0.95397 | 0.98861 |
| 44142 | 1050 | 0.95472 | 0.99895 |
| 46242 | 1100 | 0.95578 | 0.99993 |
| 48342 | 1150 | 0.95753 | 0.99601 |
| 50442 | 1200 | 0.9552 | 1 |
| 52542 | 1250 | 0.97827 | 0.99955 |
| 54642 | 1300 | 0.97376 | 1 |
| 56742 | 1350 | 0.97703 | 0.98563 |
| 58842 | 1400 | 0.95807 | 1 |
| 60942 | 1450 | 0.97189 | 0.99959 |
| 63042 | 1500 | 0.97409 | 0.99331 |
| 65142 | 1550 | 0.97614 | 0.98898 |
| 67242 | 1600 | 0.9786 | 1 |
| 69342 | 1650 | 0.97522 | 0.99586 |
| 71442 | 1700 | 0.97728 | 1 |
| 73542 | 1750 | 0.97622 | 0.99823 |
| 75642 | 1800 | 0.97747 | 0.99935 |
| 77742 | 1850 | 0.95417 | 1 |
| 79842 | 1900 | 0.96701 | 0.9964 |
| 81942 | 1950 | 0.96923 | 0.98876 |
| 84042 | 2000 | 0.95523 | 0.99349 |
| 86142 | 2050 | 0.97671 | 1 |
| 88242 | 2100 | 0.94904 | 0.98875 |
| 90342 | 2150 | 0.95642 | 1 |
| 92442 | 2200 | 0.97636 | 0.98997 |
| 94542 | 2250 | 0.96868 | 0.99488 |
| 96642 | 2300 | 0.97759 | 0.99809 |
| 98742 | 2350 | 0.95465 | 1 |
| 100842 | 2400 | 0.9694 | 0.99811 |
| 102942 | 2450 | 0.9755 | 0.99722 |
| 105042 | 2500 | 0.95699 | 1 |
| 107142 | 2550 | 0.97538 | 1 |
| 109242 | 2600 | 0.97742 | 0.99717 |
| 111342 | 2650 | 0.95634 | 1 |
| 113442 | 2700 | 0.9768 | 0.99781 |
| 115542 | 2750 | 0.95542 | 0.99382 |
| 117642 | 2800 | 0.97533 | 1 |
| 119742 | 2850 | 0.95238 | 0.99054 |
| 121842 | 2900 | 0.97646 | 1 |
| 123942 | 2950 | 0.97749 | 0.99253 |
| 126042 | 3000 | 0.9551 | 1 |
| 128142 | 3050 | 0.97249 | 0.99794 |
| 130242 | 3100 | 0.93569 | 1 |
| 132342 | 3150 | 0.9565 | 1 |
| 134442 | 3200 | 0.97632 | 1 |
| 136542 | 3250 | 0.96075 | 0.99751 |
| 138642 | 3300 | 0.97514 | 0.99785 |
| 140742 | 3350 | 0.97835 | 0.99775 |
| 142842 | 3400 | 0.95618 | 0.99737 |
| 144942 | 3450 | 0.97231 | 0.99448 |
| 147042 | 3500 | 0.96823 | 0.99205 |
| 149142 | 3550 | 0.95741 | 0.99042 |
| 151242 | 3600 | 0.95585 | 0.99773 |
| 153342 | 3650 | 0.95464 | 1 |
| 155442 | 3700 | 0.95562 | 0.9992 |
| 157542 | 3750 | 0.95333 | 0.99696 |
| 159642 | 3800 | 0.95603 | 0.97893 |
| 161742 | 3850 | 0.95621 | 0.99696 |
| 163842 | 3900 | 0.95564 | 0.996 |
| 165942 | 3950 | 0.95255 | 0.99379 |
| 168042 | 4000 | 0.97207 | 1 |
| 170142 | 4050 | 0.95673 | 0.99784 |
| 172242 | 4100 | 0.93803 | 0.99766 |
| 174342 | 4150 | 0.95512 | 0.98684 |
| 176442 | 4200 | 0.95578 | 0.99966 |
| 178542 | 4250 | 0.93507 | 0.99582 |
| 180642 | 4300 | 0.95769 | 0.99848 |
| 182742 | 4350 | 0.95738 | 0.99632 |
| 184842 | 4400 | 0.95666 | 0.9949 |
| 186942 | 4450 | 0.9344 | 0.9957 |
| 189042 | 4500 | 0.97008 | 1 |
| 191142 | 4550 | 0.96297 | 0.99881 |
| 193242 | 4600 | 0.9366 | 0.99314 |
| 195342 | 4650 | 0.9563 | 0.99624 |
| 197442 | 4700 | 0.93475 | 0.99437 |
| 199542 | 4750 | 0.95154 | 0.99704 |
| 201642 | 4800 | 0.95927 | 0.98873 |
| 203742 | 4850 | 0.93589 | 0.99132 |
| 205842 | 4900 | 0.97272 | 0.99392 |
| 207942 | 4950 | 0.93474 | 1 |

</details>
