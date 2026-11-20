# a40_w_written_p_d90_s44

State: **completed**. Record made 2026-11-20 19:05:45 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_p_d90_s44

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | p_d90_s44.md |
| reply file sha256 | a21efeba30991fc1096a22c1bf32342215a3f6f4ca855463ea189d02f79250a9 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 241 / 702 / 949 |
| written on top of | zero |
| largest written value | 2.049e+05 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11201 (after 42 steps) |
| best score | 0.13063 (after 2142 steps) |
| mean of the last 10 evaluations | 0.10538 |
| lowest of the last 10 evaluations | 0.085939 |
| last evaluation | 0.099004 (after 207942 steps) |
| score from training start positions, last evaluation | 0.17265 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 43.117 / 0.79904 |
| validation loss, first / lowest / last | 40.865 / 0.7975 / 0.79831 |
| action error of the sampling diagnostic, last | 11432 |
| largest gradient norm | 1.2014e+06 |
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
| started | 2026-11-19 04:21:21 UTC |
| ended | 2026-11-20 15:16:07 UTC |
| wall-clock time (hours) | 34.913 |
| of which training steps | 19.671 |
| of which rollouts | 6.882 |
| of which validation | 6.0542 |
| of which sampling diagnostic | 2.1713 |
| of which checkpoints | 0.12546 |
| in no phase (start-up, pauses, restarts) | 0.0088915 |
| steps per second while training | 2.9654 |
| seconds per rollout | 247.75 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 41.326 42.125 44.751 46.836 43.954 44.592 44.151 42.76 43.865 42.333 |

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
- [p_d90_s44.md](p_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11201 | 0.20533 |
| 2142 | 50 | 0.13063 | 0.14476 |
| 4242 | 100 | 0.11018 | 0.2034 |
| 6342 | 150 | 0.12489 | 0.15475 |
| 8442 | 200 | 0.10841 | 0.14704 |
| 10542 | 250 | 0.10449 | 0.13281 |
| 12642 | 300 | 0.1205 | 0.16176 |
| 14742 | 350 | 0.099038 | 0.13471 |
| 16842 | 400 | 0.096826 | 0.15456 |
| 18942 | 450 | 0.091404 | 0.13594 |
| 21042 | 500 | 0.091124 | 0.13611 |
| 23142 | 550 | 0.094678 | 0.20699 |
| 25242 | 600 | 0.092525 | 0.11143 |
| 27342 | 650 | 0.094726 | 0.13593 |
| 29442 | 700 | 0.087128 | 0.17306 |
| 31542 | 750 | 0.1032 | 0.15038 |
| 33642 | 800 | 0.085692 | 0.14243 |
| 35742 | 850 | 0.11509 | 0.10073 |
| 37842 | 900 | 0.096215 | 0.15298 |
| 39942 | 950 | 0.09312 | 0.1875 |
| 42042 | 1000 | 0.1043 | 0.14484 |
| 44142 | 1050 | 0.099704 | 0.15512 |
| 46242 | 1100 | 0.088111 | 0.085859 |
| 48342 | 1150 | 0.096184 | 0.15117 |
| 50442 | 1200 | 0.10771 | 0.14738 |
| 52542 | 1250 | 0.086412 | 0.13881 |
| 54642 | 1300 | 0.10188 | 0.15141 |
| 56742 | 1350 | 0.09061 | 0.16508 |
| 58842 | 1400 | 0.099492 | 0.14306 |
| 60942 | 1450 | 0.085329 | 0.12801 |
| 63042 | 1500 | 0.096139 | 0.15806 |
| 65142 | 1550 | 0.097221 | 0.22542 |
| 67242 | 1600 | 0.11267 | 0.13296 |
| 69342 | 1650 | 0.11997 | 0.17937 |
| 71442 | 1700 | 0.092059 | 0.13979 |
| 73542 | 1750 | 0.096606 | 0.16193 |
| 75642 | 1800 | 0.10677 | 0.21157 |
| 77742 | 1850 | 0.11156 | 0.15696 |
| 79842 | 1900 | 0.094035 | 0.14108 |
| 81942 | 1950 | 0.12023 | 0.16767 |
| 84042 | 2000 | 0.10596 | 0.20667 |
| 86142 | 2050 | 0.084156 | 0.19799 |
| 88242 | 2100 | 0.10756 | 0.14488 |
| 90342 | 2150 | 0.086061 | 0.11671 |
| 92442 | 2200 | 0.083725 | 0.13228 |
| 94542 | 2250 | 0.12197 | 0.16051 |
| 96642 | 2300 | 0.11337 | 0.24063 |
| 98742 | 2350 | 0.10613 | 0.22026 |
| 100842 | 2400 | 0.085809 | 0.12124 |
| 102942 | 2450 | 0.10904 | 0.15262 |
| 105042 | 2500 | 0.099926 | 0.085042 |
| 107142 | 2550 | 0.11123 | 0.12974 |
| 109242 | 2600 | 0.10792 | 0.12654 |
| 111342 | 2650 | 0.099937 | 0.23096 |
| 113442 | 2700 | 0.10257 | 0.14581 |
| 115542 | 2750 | 0.11242 | 0.11251 |
| 117642 | 2800 | 0.11122 | 0.16408 |
| 119742 | 2850 | 0.11918 | 0.12223 |
| 121842 | 2900 | 0.11022 | 0.14367 |
| 123942 | 2950 | 0.1035 | 0.14382 |
| 126042 | 3000 | 0.10094 | 0.16683 |
| 128142 | 3050 | 0.12668 | 0.18191 |
| 130242 | 3100 | 0.11296 | 0.23131 |
| 132342 | 3150 | 0.10822 | 0.21582 |
| 134442 | 3200 | 0.10838 | 0.2118 |
| 136542 | 3250 | 0.11515 | 0.12263 |
| 138642 | 3300 | 0.12784 | 0.078512 |
| 140742 | 3350 | 0.10863 | 0.15762 |
| 142842 | 3400 | 0.11128 | 0.15549 |
| 144942 | 3450 | 0.12519 | 0.14219 |
| 147042 | 3500 | 0.095165 | 0.10367 |
| 149142 | 3550 | 0.11343 | 0.21242 |
| 151242 | 3600 | 0.12162 | 0.14171 |
| 153342 | 3650 | 0.10716 | 0.17882 |
| 155442 | 3700 | 0.10978 | 0.1543 |
| 157542 | 3750 | 0.10272 | 0.24257 |
| 159642 | 3800 | 0.1066 | 0.1431 |
| 161742 | 3850 | 0.092208 | 0.19191 |
| 163842 | 3900 | 0.090312 | 0.18698 |
| 165942 | 3950 | 0.10812 | 0.15735 |
| 168042 | 4000 | 0.10606 | 0.14133 |
| 170142 | 4050 | 0.10112 | 0.13718 |
| 172242 | 4100 | 0.10267 | 0.17342 |
| 174342 | 4150 | 0.12889 | 0.15747 |
| 176442 | 4200 | 0.10562 | 0.16021 |
| 178542 | 4250 | 0.091288 | 0.14592 |
| 180642 | 4300 | 0.096746 | 0.165 |
| 182742 | 4350 | 0.1137 | 0.13779 |
| 184842 | 4400 | 0.10281 | 0.20402 |
| 186942 | 4450 | 0.11244 | 0.13628 |
| 189042 | 4500 | 0.1255 | 0.12952 |
| 191142 | 4550 | 0.096792 | 0.13904 |
| 193242 | 4600 | 0.12506 | 0.14875 |
| 195342 | 4650 | 0.097968 | 0.1692 |
| 197442 | 4700 | 0.11283 | 0.21215 |
| 199542 | 4750 | 0.10897 | 0.23152 |
| 201642 | 4800 | 0.085939 | 0.12949 |
| 203742 | 4850 | 0.11062 | 0.16891 |
| 205842 | 4900 | 0.091134 | 0.14846 |
| 207942 | 4950 | 0.099004 | 0.17265 |

</details>
