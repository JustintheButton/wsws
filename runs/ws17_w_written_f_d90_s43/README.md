# ws17_w_written_f_d90_s43

State: **completed**. Record made 2026-11-26 02:13:12 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_f_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | f_d90_s43.md |
| reply file sha256 | 0dbf2c2481b5f80c2ccf015d7cb60ad13d72aa399ffc72c68d1e975d2af88638 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 971 / 1059 / 62693949 |
| written on top of | random_init |
| largest written value | 414.78 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.14782 (after 42 steps) |
| best score | 0.97619 (after 25242 steps) |
| mean of the last 10 evaluations | 0.93828 |
| lowest of the last 10 evaluations | 0.93524 |
| last evaluation | 0.93658 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99865 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.085661 / 4.7149e-05 |
| validation loss, first / lowest / last | 0.077887 / 0.0080676 / 0.057733 |
| action error of the sampling diagnostic, last | 0.49974 |
| largest gradient norm | 2.1318 |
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
| started | 2026-11-21 06:24:30 UTC |
| ended | 2026-11-21 10:50:13 UTC |
| wall-clock time (hours) | 4.4286 |
| of which training steps | 2.7492 |
| of which rollouts | 0.58935 |
| of which validation | 0.76747 |
| of which sampling diagnostic | 0.28759 |
| of which checkpoints | 0.032958 |
| in no phase (start-up, pauses, restarts) | 0.0020194 |
| steps per second while training | 21.218 |
| seconds per rollout | 21.216 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_f_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_f_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.069885 0.076701 0.095297 0.082283 0.089293 0.095204 0.10539 0.10843 0.074351 0.091085 |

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
- [f_d90_s43.md](f_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.14782 | 0.12687 |
| 2142 | 50 | 0.88548 | 0.9398 |
| 4242 | 100 | 0.92318 | 0.97656 |
| 6342 | 150 | 0.91768 | 0.93883 |
| 8442 | 200 | 0.88963 | 1 |
| 10542 | 250 | 0.90148 | 0.99707 |
| 12642 | 300 | 0.91919 | 0.99797 |
| 14742 | 350 | 0.93717 | 1 |
| 16842 | 400 | 0.91623 | 0.98994 |
| 18942 | 450 | 0.95549 | 0.99892 |
| 21042 | 500 | 0.93767 | 0.99331 |
| 23142 | 550 | 0.95741 | 1 |
| 25242 | 600 | 0.97619 | 0.99846 |
| 27342 | 650 | 0.89769 | 0.99433 |
| 29442 | 700 | 0.95748 | 0.99451 |
| 31542 | 750 | 0.957 | 0.99812 |
| 33642 | 800 | 0.94922 | 0.99629 |
| 35742 | 850 | 0.93767 | 1 |
| 37842 | 900 | 0.93656 | 0.99744 |
| 39942 | 950 | 0.93638 | 0.99604 |
| 42042 | 1000 | 0.93418 | 0.99863 |
| 44142 | 1050 | 0.9386 | 1 |
| 46242 | 1100 | 0.90872 | 0.99991 |
| 48342 | 1150 | 0.91718 | 0.99775 |
| 50442 | 1200 | 0.92415 | 0.99977 |
| 52542 | 1250 | 0.93045 | 1 |
| 54642 | 1300 | 0.93776 | 0.98873 |
| 56742 | 1350 | 0.939 | 1 |
| 58842 | 1400 | 0.93525 | 0.99842 |
| 60942 | 1450 | 0.95661 | 1 |
| 63042 | 1500 | 0.95856 | 1 |
| 65142 | 1550 | 0.93885 | 0.99591 |
| 67242 | 1600 | 0.94564 | 0.99894 |
| 69342 | 1650 | 0.93742 | 0.99298 |
| 71442 | 1700 | 0.91893 | 0.99559 |
| 73542 | 1750 | 0.94035 | 0.99941 |
| 75642 | 1800 | 0.93865 | 0.99069 |
| 77742 | 1850 | 0.95723 | 0.99822 |
| 79842 | 1900 | 0.92055 | 0.99929 |
| 81942 | 1950 | 0.93831 | 1 |
| 84042 | 2000 | 0.93788 | 0.99885 |
| 86142 | 2050 | 0.95891 | 0.99959 |
| 88242 | 2100 | 0.91924 | 1 |
| 90342 | 2150 | 0.94037 | 0.99972 |
| 92442 | 2200 | 0.95729 | 1 |
| 94542 | 2250 | 0.93807 | 0.99517 |
| 96642 | 2300 | 0.9391 | 0.99659 |
| 98742 | 2350 | 0.95773 | 0.99406 |
| 100842 | 2400 | 0.95758 | 0.99767 |
| 102942 | 2450 | 0.95906 | 0.98935 |
| 105042 | 2500 | 0.95875 | 0.9915 |
| 107142 | 2550 | 0.93979 | 1 |
| 109242 | 2600 | 0.95925 | 0.99584 |
| 111342 | 2650 | 0.95778 | 1 |
| 113442 | 2700 | 0.93968 | 1 |
| 115542 | 2750 | 0.9576 | 1 |
| 117642 | 2800 | 0.93841 | 0.99528 |
| 119742 | 2850 | 0.9388 | 0.9901 |
| 121842 | 2900 | 0.95841 | 0.99351 |
| 123942 | 2950 | 0.9575 | 0.99911 |
| 126042 | 3000 | 0.9598 | 1 |
| 128142 | 3050 | 0.94609 | 0.99618 |
| 130242 | 3100 | 0.95828 | 0.99823 |
| 132342 | 3150 | 0.95865 | 0.99823 |
| 134442 | 3200 | 0.95934 | 0.99905 |
| 136542 | 3250 | 0.95835 | 0.99697 |
| 138642 | 3300 | 0.95796 | 0.99975 |
| 140742 | 3350 | 0.95933 | 0.99989 |
| 142842 | 3400 | 0.95554 | 1 |
| 144942 | 3450 | 0.93964 | 0.99992 |
| 147042 | 3500 | 0.95983 | 1 |
| 149142 | 3550 | 0.95984 | 1 |
| 151242 | 3600 | 0.9589 | 1 |
| 153342 | 3650 | 0.95644 | 0.9986 |
| 155442 | 3700 | 0.93813 | 0.99839 |
| 157542 | 3750 | 0.93758 | 0.9989 |
| 159642 | 3800 | 0.93908 | 1 |
| 161742 | 3850 | 0.93977 | 0.99829 |
| 163842 | 3900 | 0.93921 | 1 |
| 165942 | 3950 | 0.93974 | 1 |
| 168042 | 4000 | 0.9388 | 0.99732 |
| 170142 | 4050 | 0.93909 | 0.99975 |
| 172242 | 4100 | 0.93747 | 1 |
| 174342 | 4150 | 0.93927 | 0.99325 |
| 176442 | 4200 | 0.93892 | 1 |
| 178542 | 4250 | 0.93592 | 0.99283 |
| 180642 | 4300 | 0.93925 | 1 |
| 182742 | 4350 | 0.93952 | 1 |
| 184842 | 4400 | 0.93747 | 0.99682 |
| 186942 | 4450 | 0.93863 | 0.99591 |
| 189042 | 4500 | 0.93524 | 0.99947 |
| 191142 | 4550 | 0.93857 | 0.9989 |
| 193242 | 4600 | 0.94015 | 1 |
| 195342 | 4650 | 0.93766 | 0.99566 |
| 197442 | 4700 | 0.93873 | 0.99938 |
| 199542 | 4750 | 0.93921 | 1 |
| 201642 | 4800 | 0.93867 | 1 |
| 203742 | 4850 | 0.93887 | 0.99835 |
| 205842 | 4900 | 0.93914 | 0.997 |
| 207942 | 4950 | 0.93658 | 0.99865 |

</details>
