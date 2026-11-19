# ws17_w_written_d_d90_s44

State: **completed**. Record made 2026-11-19 09:08:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_d_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | d_d90_s44.md |
| reply file sha256 | 4f5355f5baf1805233e5f4c565d6c84760f4990035b3c058b9c8f94786b584d8 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 308 / 484 / 201748 |
| written on top of | random_init |
| largest written value | 1 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1138 (after 42 steps) |
| best score | 0.94135 (after 14742 steps) |
| mean of the last 10 evaluations | 0.90079 |
| lowest of the last 10 evaluations | 0.89109 |
| last evaluation | 0.90706 (after 207942 steps) |
| score from training start positions, last evaluation | 0.9019 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 8442 steps (= epoch 201 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.17053 / 5.7563e-05 |
| validation loss, first / lowest / last | 0.16314 / 0.0094127 / 0.060544 |
| action error of the sampling diagnostic, last | 15.586 |
| largest gradient norm | 1.7826 |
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
| started | 2026-11-18 19:47:42 UTC |
| ended | 2026-11-19 04:39:12 UTC |
| wall-clock time (hours) | 8.8581 |
| of which training steps | 5.2075 |
| of which rollouts | 1.4523 |
| of which validation | 1.5749 |
| of which sampling diagnostic | 0.58747 |
| of which checkpoints | 0.033835 |
| in no phase (start-up, pauses, restarts) | 0.0020383 |
| steps per second while training | 11.202 |
| seconds per rollout | 52.284 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_d_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_d_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.18538 0.18413 0.17506 0.1817 0.18551 0.18279 0.16526 0.17137 0.17348 0.17265 |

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
- [d_d90_s44.md](d_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1138 | 0.11068 |
| 2142 | 50 | 0.83296 | 0.88165 |
| 4242 | 100 | 0.89264 | 0.97114 |
| 6342 | 150 | 0.86855 | 0.8715 |
| 8442 | 200 | 0.90812 | 0.99424 |
| 10542 | 250 | 0.88098 | 0.84716 |
| 12642 | 300 | 0.90205 | 0.99974 |
| 14742 | 350 | 0.94135 | 0.99938 |
| 16842 | 400 | 0.91094 | 0.99397 |
| 18942 | 450 | 0.92161 | 0.81775 |
| 21042 | 500 | 0.89166 | 0.82975 |
| 23142 | 550 | 0.89146 | 0.98954 |
| 25242 | 600 | 0.91899 | 0.99098 |
| 27342 | 650 | 0.87326 | 0.99035 |
| 29442 | 700 | 0.89032 | 0.99547 |
| 31542 | 750 | 0.89979 | 0.99828 |
| 33642 | 800 | 0.91089 | 0.99581 |
| 35742 | 850 | 0.88963 | 0.85198 |
| 37842 | 900 | 0.89249 | 0.85136 |
| 39942 | 950 | 0.87578 | 0.99602 |
| 42042 | 1000 | 0.90273 | 0.99977 |
| 44142 | 1050 | 0.89392 | 0.99395 |
| 46242 | 1100 | 0.87569 | 0.98633 |
| 48342 | 1150 | 0.87013 | 0.99836 |
| 50442 | 1200 | 0.90629 | 0.84901 |
| 52542 | 1250 | 0.86023 | 0.68861 |
| 54642 | 1300 | 0.8576 | 0.99854 |
| 56742 | 1350 | 0.89296 | 0.85315 |
| 58842 | 1400 | 0.86456 | 0.99146 |
| 60942 | 1450 | 0.91677 | 0.9985 |
| 63042 | 1500 | 0.88714 | 0.99028 |
| 65142 | 1550 | 0.87396 | 0.99829 |
| 67242 | 1600 | 0.9154 | 1 |
| 69342 | 1650 | 0.89499 | 1 |
| 71442 | 1700 | 0.88478 | 0.98395 |
| 73542 | 1750 | 0.91467 | 0.99406 |
| 75642 | 1800 | 0.89708 | 0.99751 |
| 77742 | 1850 | 0.91376 | 0.99553 |
| 79842 | 1900 | 0.89304 | 0.99739 |
| 81942 | 1950 | 0.87452 | 0.99973 |
| 84042 | 2000 | 0.87766 | 0.99806 |
| 86142 | 2050 | 0.8981 | 0.99945 |
| 88242 | 2100 | 0.88958 | 0.99664 |
| 90342 | 2150 | 0.93617 | 0.99464 |
| 92442 | 2200 | 0.8963 | 0.99855 |
| 94542 | 2250 | 0.91663 | 0.99161 |
| 96642 | 2300 | 0.89467 | 0.99215 |
| 98742 | 2350 | 0.89562 | 0.9962 |
| 100842 | 2400 | 0.8791 | 0.99724 |
| 102942 | 2450 | 0.91836 | 0.98896 |
| 105042 | 2500 | 0.91264 | 0.99896 |
| 107142 | 2550 | 0.89587 | 0.99837 |
| 109242 | 2600 | 0.89645 | 0.99522 |
| 111342 | 2650 | 0.87682 | 0.9958 |
| 113442 | 2700 | 0.88598 | 0.99952 |
| 115542 | 2750 | 0.89162 | 0.99972 |
| 117642 | 2800 | 0.87519 | 1 |
| 119742 | 2850 | 0.87645 | 0.99888 |
| 121842 | 2900 | 0.87933 | 1 |
| 123942 | 2950 | 0.88606 | 0.99877 |
| 126042 | 3000 | 0.87417 | 0.99699 |
| 128142 | 3050 | 0.89367 | 0.99034 |
| 130242 | 3100 | 0.89763 | 0.9963 |
| 132342 | 3150 | 0.91152 | 0.99595 |
| 134442 | 3200 | 0.89372 | 0.99729 |
| 136542 | 3250 | 0.89233 | 0.99892 |
| 138642 | 3300 | 0.91238 | 0.92103 |
| 140742 | 3350 | 0.89226 | 0.99232 |
| 142842 | 3400 | 0.87749 | 0.98542 |
| 144942 | 3450 | 0.86376 | 0.99864 |
| 147042 | 3500 | 0.87832 | 0.98624 |
| 149142 | 3550 | 0.902 | 0.99497 |
| 151242 | 3600 | 0.87471 | 1 |
| 153342 | 3650 | 0.90099 | 0.99244 |
| 155442 | 3700 | 0.87908 | 0.99957 |
| 157542 | 3750 | 0.89705 | 0.99946 |
| 159642 | 3800 | 0.89906 | 1 |
| 161742 | 3850 | 0.9157 | 1 |
| 163842 | 3900 | 0.91292 | 0.97441 |
| 165942 | 3950 | 0.87567 | 0.91637 |
| 168042 | 4000 | 0.89032 | 1 |
| 170142 | 4050 | 0.91274 | 0.91941 |
| 172242 | 4100 | 0.90441 | 1 |
| 174342 | 4150 | 0.9117 | 0.99006 |
| 176442 | 4200 | 0.90792 | 0.9122 |
| 178542 | 4250 | 0.9158 | 0.99459 |
| 180642 | 4300 | 0.90951 | 0.99766 |
| 182742 | 4350 | 0.89912 | 0.90395 |
| 184842 | 4400 | 0.89792 | 0.91827 |
| 186942 | 4450 | 0.9029 | 0.91291 |
| 189042 | 4500 | 0.90438 | 0.91097 |
| 191142 | 4550 | 0.89579 | 0.91696 |
| 193242 | 4600 | 0.90479 | 0.91062 |
| 195342 | 4650 | 0.90107 | 0.90669 |
| 197442 | 4700 | 0.89109 | 0.90125 |
| 199542 | 4750 | 0.90076 | 0.90364 |
| 201642 | 4800 | 0.89824 | 0.90087 |
| 203742 | 4850 | 0.90141 | 0.90574 |
| 205842 | 4900 | 0.90333 | 0.90439 |
| 207942 | 4950 | 0.90706 | 0.9019 |

</details>
