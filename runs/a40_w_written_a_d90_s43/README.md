# a40_w_written_a_d90_s43

State: **completed**. Record made 2026-11-20 04:38:40 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_a_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | a_d90_s43.md |
| reply file sha256 | d35e6f91398e6f19800097ec9f02ff1c6be25d0f2d1ba8589f78cc7cefe0a304 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1812 / 1974 / 3189114 |
| written on top of | random_init |
| largest written value | 800 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.15605 (after 42 steps) |
| best score | 0.95479 (after 90342 steps) |
| mean of the last 10 evaluations | 0.90832 |
| lowest of the last 10 evaluations | 0.86788 |
| last evaluation | 0.92173 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99706 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.028956 / 4.0394e-05 |
| validation loss, first / lowest / last | 0.026385 / 0.0080737 / 0.056926 |
| action error of the sampling diagnostic, last | 0.47648 |
| largest gradient norm | 7.2843 |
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
| started | 2026-11-19 11:06:16 UTC |
| ended | 2026-11-20 00:39:12 UTC |
| wall-clock time (hours) | 13.549 |
| of which training steps | 7.8508 |
| of which rollouts | 2.3642 |
| of which validation | 2.3649 |
| of which sampling diagnostic | 0.87211 |
| of which checkpoints | 0.090994 |
| in no phase (start-up, pauses, restarts) | 0.0060398 |
| steps per second while training | 7.4302 |
| seconds per rollout | 85.111 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_a_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_a_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.020162 0.024148 0.031917 0.029095 0.034089 0.032558 0.037706 0.028235 0.026268 0.032044 |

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
- [a_d90_s43.md](a_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.15605 | 0.13322 |
| 2142 | 50 | 0.90845 | 0.97893 |
| 4242 | 100 | 0.92647 | 0.93291 |
| 6342 | 150 | 0.89473 | 0.98104 |
| 8442 | 200 | 0.91961 | 0.99884 |
| 10542 | 250 | 0.91868 | 0.99653 |
| 12642 | 300 | 0.91354 | 0.99874 |
| 14742 | 350 | 0.94122 | 0.99484 |
| 16842 | 400 | 0.9015 | 0.99322 |
| 18942 | 450 | 0.91407 | 0.99128 |
| 21042 | 500 | 0.8976 | 0.98295 |
| 23142 | 550 | 0.90507 | 0.99892 |
| 25242 | 600 | 0.95391 | 0.99147 |
| 27342 | 650 | 0.936 | 0.99598 |
| 29442 | 700 | 0.92955 | 0.99816 |
| 31542 | 750 | 0.92887 | 1 |
| 33642 | 800 | 0.91739 | 0.84606 |
| 35742 | 850 | 0.91454 | 0.99774 |
| 37842 | 900 | 0.89508 | 0.99987 |
| 39942 | 950 | 0.9378 | 0.99888 |
| 42042 | 1000 | 0.91478 | 0.98701 |
| 44142 | 1050 | 0.93732 | 0.99827 |
| 46242 | 1100 | 0.92213 | 0.99249 |
| 48342 | 1150 | 0.93637 | 0.99118 |
| 50442 | 1200 | 0.93686 | 0.99036 |
| 52542 | 1250 | 0.9174 | 0.99429 |
| 54642 | 1300 | 0.93542 | 0.86795 |
| 56742 | 1350 | 0.89608 | 0.98691 |
| 58842 | 1400 | 0.94114 | 0.99744 |
| 60942 | 1450 | 0.93584 | 0.99324 |
| 63042 | 1500 | 0.9309 | 0.99608 |
| 65142 | 1550 | 0.93691 | 0.99911 |
| 67242 | 1600 | 0.93814 | 0.99126 |
| 69342 | 1650 | 0.91535 | 0.99718 |
| 71442 | 1700 | 0.90572 | 0.99203 |
| 73542 | 1750 | 0.89208 | 0.8351 |
| 75642 | 1800 | 0.9106 | 0.99796 |
| 77742 | 1850 | 0.91389 | 0.99702 |
| 79842 | 1900 | 0.91598 | 0.99562 |
| 81942 | 1950 | 0.93545 | 1 |
| 84042 | 2000 | 0.93431 | 0.99412 |
| 86142 | 2050 | 0.91719 | 0.99312 |
| 88242 | 2100 | 0.91576 | 0.99904 |
| 90342 | 2150 | 0.95479 | 0.9986 |
| 92442 | 2200 | 0.91463 | 0.99238 |
| 94542 | 2250 | 0.93307 | 1 |
| 96642 | 2300 | 0.93421 | 1 |
| 98742 | 2350 | 0.91846 | 0.99258 |
| 100842 | 2400 | 0.92605 | 0.99423 |
| 102942 | 2450 | 0.91762 | 0.99852 |
| 105042 | 2500 | 0.91537 | 0.99893 |
| 107142 | 2550 | 0.9346 | 0.99923 |
| 109242 | 2600 | 0.9357 | 1 |
| 111342 | 2650 | 0.90388 | 0.99552 |
| 113442 | 2700 | 0.91797 | 0.99901 |
| 115542 | 2750 | 0.93251 | 0.99356 |
| 117642 | 2800 | 0.93561 | 0.99876 |
| 119742 | 2850 | 0.91819 | 0.99964 |
| 121842 | 2900 | 0.91659 | 0.84936 |
| 123942 | 2950 | 0.92797 | 1 |
| 126042 | 3000 | 0.91493 | 0.99914 |
| 128142 | 3050 | 0.91441 | 0.99061 |
| 130242 | 3100 | 0.93699 | 0.99919 |
| 132342 | 3150 | 0.93533 | 1 |
| 134442 | 3200 | 0.93811 | 0.99301 |
| 136542 | 3250 | 0.93753 | 0.99859 |
| 138642 | 3300 | 0.93286 | 0.994 |
| 140742 | 3350 | 0.91217 | 1 |
| 142842 | 3400 | 0.91365 | 0.99789 |
| 144942 | 3450 | 0.91686 | 0.9998 |
| 147042 | 3500 | 0.93324 | 1 |
| 149142 | 3550 | 0.93039 | 0.99956 |
| 151242 | 3600 | 0.93483 | 0.99907 |
| 153342 | 3650 | 0.92486 | 0.99565 |
| 155442 | 3700 | 0.93519 | 0.99732 |
| 157542 | 3750 | 0.93215 | 0.9986 |
| 159642 | 3800 | 0.9159 | 0.99441 |
| 161742 | 3850 | 0.9213 | 0.99228 |
| 163842 | 3900 | 0.92902 | 1 |
| 165942 | 3950 | 0.91605 | 0.99832 |
| 168042 | 4000 | 0.92608 | 0.99166 |
| 170142 | 4050 | 0.90479 | 1 |
| 172242 | 4100 | 0.90104 | 1 |
| 174342 | 4150 | 0.91509 | 0.99595 |
| 176442 | 4200 | 0.91886 | 0.9943 |
| 178542 | 4250 | 0.918 | 0.98878 |
| 180642 | 4300 | 0.91618 | 0.99555 |
| 182742 | 4350 | 0.93252 | 0.99781 |
| 184842 | 4400 | 0.91947 | 0.99496 |
| 186942 | 4450 | 0.89949 | 0.99597 |
| 189042 | 4500 | 0.89993 | 0.99232 |
| 191142 | 4550 | 0.91843 | 0.99511 |
| 193242 | 4600 | 0.91007 | 0.99988 |
| 195342 | 4650 | 0.86788 | 1 |
| 197442 | 4700 | 0.91646 | 1 |
| 199542 | 4750 | 0.91981 | 0.99179 |
| 201642 | 4800 | 0.92041 | 0.99111 |
| 203742 | 4850 | 0.90033 | 0.99086 |
| 205842 | 4900 | 0.90813 | 0.99759 |
| 207942 | 4950 | 0.92173 | 0.99706 |

</details>
