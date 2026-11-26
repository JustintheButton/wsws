# ws17_w_written_f_d90_s44

State: **completed**. Record made 2026-11-26 02:13:13 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_f_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | f_d90_s44.md |
| reply file sha256 | 31153824b3d00040e4803e3a2c6cadef2684c0dcde3704fce15f585b2b3fbb37 |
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
| score at the first evaluation | 0.42989 (after 42 steps) |
| best score | 0.97806 (after 21042 steps) |
| mean of the last 10 evaluations | 0.95138 |
| lowest of the last 10 evaluations | 0.92977 |
| last evaluation | 0.95738 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99874 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.9 | 8442 steps (= epoch 201 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.079016 / 5.1381e-05 |
| validation loss, first / lowest / last | 0.073002 / 0.0084712 / 0.061205 |
| action error of the sampling diagnostic, last | 0.59808 |
| largest gradient norm | 17.514 |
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
| started | 2026-11-21 10:50:49 UTC |
| ended | 2026-11-21 15:16:24 UTC |
| wall-clock time (hours) | 4.4264 |
| of which training steps | 2.748 |
| of which rollouts | 0.58872 |
| of which validation | 0.76741 |
| of which sampling diagnostic | 0.28773 |
| of which checkpoints | 0.032464 |
| in no phase (start-up, pauses, restarts) | 0.0020187 |
| steps per second while training | 21.227 |
| seconds per rollout | 21.194 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_f_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_f_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.098768 0.10184 0.082931 0.085775 0.091635 0.089912 0.073164 0.084139 0.094407 0.071665 |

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
- [f_d90_s44.md](f_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.42989 | 0.50464 |
| 2142 | 50 | 0.73461 | 0.74256 |
| 4242 | 100 | 0.89706 | 0.98711 |
| 6342 | 150 | 0.88095 | 0.99387 |
| 8442 | 200 | 0.95015 | 0.98707 |
| 10542 | 250 | 0.90938 | 0.91889 |
| 12642 | 300 | 0.9517 | 0.99034 |
| 14742 | 350 | 0.93522 | 0.98976 |
| 16842 | 400 | 0.95661 | 0.99822 |
| 18942 | 450 | 0.95425 | 0.98712 |
| 21042 | 500 | 0.97806 | 0.99992 |
| 23142 | 550 | 0.95621 | 0.99956 |
| 25242 | 600 | 0.95554 | 0.98869 |
| 27342 | 650 | 0.97359 | 0.99887 |
| 29442 | 700 | 0.97716 | 0.9964 |
| 31542 | 750 | 0.95296 | 0.99905 |
| 33642 | 800 | 0.95629 | 0.99668 |
| 35742 | 850 | 0.95837 | 0.99544 |
| 37842 | 900 | 0.97247 | 1 |
| 39942 | 950 | 0.95518 | 0.99798 |
| 42042 | 1000 | 0.95451 | 0.99882 |
| 44142 | 1050 | 0.9523 | 1 |
| 46242 | 1100 | 0.96107 | 1 |
| 48342 | 1150 | 0.943 | 1 |
| 50442 | 1200 | 0.91481 | 0.99846 |
| 52542 | 1250 | 0.95512 | 0.99036 |
| 54642 | 1300 | 0.9762 | 1 |
| 56742 | 1350 | 0.94931 | 0.994 |
| 58842 | 1400 | 0.95595 | 1 |
| 60942 | 1450 | 0.95669 | 1 |
| 63042 | 1500 | 0.96639 | 0.99487 |
| 65142 | 1550 | 0.93724 | 0.99173 |
| 67242 | 1600 | 0.9684 | 1 |
| 69342 | 1650 | 0.97778 | 0.99697 |
| 71442 | 1700 | 0.95875 | 0.99922 |
| 73542 | 1750 | 0.96935 | 0.99813 |
| 75642 | 1800 | 0.97674 | 0.99984 |
| 77742 | 1850 | 0.95784 | 0.99586 |
| 79842 | 1900 | 0.97623 | 0.99871 |
| 81942 | 1950 | 0.97072 | 0.99495 |
| 84042 | 2000 | 0.95675 | 1 |
| 86142 | 2050 | 0.9171 | 0.99589 |
| 88242 | 2100 | 0.93635 | 0.99846 |
| 90342 | 2150 | 0.95514 | 0.99529 |
| 92442 | 2200 | 0.95752 | 1 |
| 94542 | 2250 | 0.97751 | 0.99933 |
| 96642 | 2300 | 0.9434 | 0.99817 |
| 98742 | 2350 | 0.97085 | 0.99579 |
| 100842 | 2400 | 0.93666 | 0.99937 |
| 102942 | 2450 | 0.94639 | 0.99081 |
| 105042 | 2500 | 0.94833 | 1 |
| 107142 | 2550 | 0.94876 | 0.99851 |
| 109242 | 2600 | 0.95561 | 0.9982 |
| 111342 | 2650 | 0.97666 | 0.99952 |
| 113442 | 2700 | 0.95718 | 0.99704 |
| 115542 | 2750 | 0.95702 | 0.99307 |
| 117642 | 2800 | 0.96917 | 0.9947 |
| 119742 | 2850 | 0.93432 | 0.99993 |
| 121842 | 2900 | 0.93171 | 0.99982 |
| 123942 | 2950 | 0.95761 | 0.99926 |
| 126042 | 3000 | 0.95163 | 0.99617 |
| 128142 | 3050 | 0.97761 | 1 |
| 130242 | 3100 | 0.95585 | 1 |
| 132342 | 3150 | 0.95707 | 0.99816 |
| 134442 | 3200 | 0.93672 | 0.99953 |
| 136542 | 3250 | 0.95754 | 0.99857 |
| 138642 | 3300 | 0.95015 | 0.9995 |
| 140742 | 3350 | 0.95127 | 0.99774 |
| 142842 | 3400 | 0.93654 | 1 |
| 144942 | 3450 | 0.95001 | 0.99914 |
| 147042 | 3500 | 0.95393 | 0.99914 |
| 149142 | 3550 | 0.95786 | 1 |
| 151242 | 3600 | 0.95 | 0.99857 |
| 153342 | 3650 | 0.95653 | 0.99925 |
| 155442 | 3700 | 0.95442 | 0.9991 |
| 157542 | 3750 | 0.95668 | 0.9902 |
| 159642 | 3800 | 0.95489 | 0.99941 |
| 161742 | 3850 | 0.95734 | 1 |
| 163842 | 3900 | 0.95753 | 0.99969 |
| 165942 | 3950 | 0.94686 | 0.99734 |
| 168042 | 4000 | 0.95009 | 0.99439 |
| 170142 | 4050 | 0.95847 | 0.99765 |
| 172242 | 4100 | 0.95047 | 0.99957 |
| 174342 | 4150 | 0.9563 | 1 |
| 176442 | 4200 | 0.95613 | 0.99366 |
| 178542 | 4250 | 0.95733 | 0.99427 |
| 180642 | 4300 | 0.95602 | 0.99895 |
| 182742 | 4350 | 0.95822 | 0.99765 |
| 184842 | 4400 | 0.95773 | 1 |
| 186942 | 4450 | 0.95382 | 0.99634 |
| 189042 | 4500 | 0.9562 | 1 |
| 191142 | 4550 | 0.95637 | 0.99953 |
| 193242 | 4600 | 0.95763 | 1 |
| 195342 | 4650 | 0.93134 | 0.99937 |
| 197442 | 4700 | 0.95777 | 0.98997 |
| 199542 | 4750 | 0.92977 | 0.99683 |
| 201642 | 4800 | 0.95628 | 1 |
| 203742 | 4850 | 0.95633 | 1 |
| 205842 | 4900 | 0.95473 | 0.99887 |
| 207942 | 4950 | 0.95738 | 0.99874 |

</details>
