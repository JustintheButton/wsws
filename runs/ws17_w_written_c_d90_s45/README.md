# ws17_w_written_c_d90_s45

State: **completed**. Record made 2026-11-20 11:47:23 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_c_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | c_d90_s45.md |
| reply file sha256 | 6fd04cd6ac1fcf5a365980c90f7d7561ff639cf2500199f83bae8912928188af |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 773 / 1223 / 58529247 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11331 (after 42 steps) |
| best score | 0.97609 (after 58842 steps) |
| mean of the last 10 evaluations | 0.92385 |
| lowest of the last 10 evaluations | 0.91797 |
| last evaluation | 0.92488 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99973 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.038496 / 9.2566e-05 |
| validation loss, first / lowest / last | 0.033068 / 0.0077922 / 0.046421 |
| action error of the sampling diagnostic, last | 0.8811 |
| largest gradient norm | 12.894 |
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
| started | 2026-11-19 21:01:56 UTC |
| ended | 2026-11-20 05:53:25 UTC |
| wall-clock time (hours) | 8.8581 |
| of which training steps | 5.3565 |
| of which rollouts | 1.2327 |
| of which validation | 1.6165 |
| of which sampling diagnostic | 0.61684 |
| of which checkpoints | 0.03365 |
| in no phase (start-up, pauses, restarts) | 0.0019504 |
| steps per second while training | 10.89 |
| seconds per rollout | 44.376 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_c_d90_s45 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_c_d90_s45/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 0.043863 0.042075 0.040273 0.038251 0.044285 0.050703 0.044853 0.039619 0.04875 0.040262 |

## Overrides on the command line

```
- training.seed=45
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
- [c_d90_s45.md](c_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11331 | 0.14277 |
| 2142 | 50 | 0.82072 | 0.83898 |
| 4242 | 100 | 0.92556 | 0.98005 |
| 6342 | 150 | 0.90776 | 0.96326 |
| 8442 | 200 | 0.92943 | 0.98787 |
| 10542 | 250 | 0.92503 | 0.99204 |
| 12642 | 300 | 0.93579 | 0.99165 |
| 14742 | 350 | 0.95657 | 0.98825 |
| 16842 | 400 | 0.9383 | 0.99943 |
| 18942 | 450 | 0.93596 | 0.99431 |
| 21042 | 500 | 0.95337 | 0.99456 |
| 23142 | 550 | 0.92643 | 0.99949 |
| 25242 | 600 | 0.94895 | 0.99858 |
| 27342 | 650 | 0.94691 | 0.9994 |
| 29442 | 700 | 0.93551 | 0.99941 |
| 31542 | 750 | 0.94517 | 0.99808 |
| 33642 | 800 | 0.95492 | 1 |
| 35742 | 850 | 0.91375 | 0.99675 |
| 37842 | 900 | 0.93797 | 1 |
| 39942 | 950 | 0.93793 | 0.9989 |
| 42042 | 1000 | 0.95144 | 1 |
| 44142 | 1050 | 0.95612 | 0.99702 |
| 46242 | 1100 | 0.93227 | 0.99548 |
| 48342 | 1150 | 0.92684 | 0.99841 |
| 50442 | 1200 | 0.93883 | 0.99749 |
| 52542 | 1250 | 0.95226 | 0.99848 |
| 54642 | 1300 | 0.95818 | 0.99862 |
| 56742 | 1350 | 0.94476 | 1 |
| 58842 | 1400 | 0.97609 | 0.99888 |
| 60942 | 1450 | 0.97427 | 0.9994 |
| 63042 | 1500 | 0.95857 | 0.99746 |
| 65142 | 1550 | 0.95346 | 0.99927 |
| 67242 | 1600 | 0.95768 | 0.99692 |
| 69342 | 1650 | 0.95708 | 0.99358 |
| 71442 | 1700 | 0.93644 | 0.99986 |
| 73542 | 1750 | 0.93354 | 0.99435 |
| 75642 | 1800 | 0.93736 | 0.99963 |
| 77742 | 1850 | 0.93774 | 0.99358 |
| 79842 | 1900 | 0.94639 | 0.99906 |
| 81942 | 1950 | 0.95523 | 0.99762 |
| 84042 | 2000 | 0.93431 | 1 |
| 86142 | 2050 | 0.9583 | 0.99421 |
| 88242 | 2100 | 0.95413 | 0.99923 |
| 90342 | 2150 | 0.96223 | 0.99835 |
| 92442 | 2200 | 0.95572 | 0.99829 |
| 94542 | 2250 | 0.95767 | 0.99182 |
| 96642 | 2300 | 0.93682 | 0.99349 |
| 98742 | 2350 | 0.91746 | 0.99537 |
| 100842 | 2400 | 0.93435 | 0.99417 |
| 102942 | 2450 | 0.94096 | 0.99735 |
| 105042 | 2500 | 0.9359 | 0.99939 |
| 107142 | 2550 | 0.93587 | 0.99894 |
| 109242 | 2600 | 0.93468 | 0.99774 |
| 111342 | 2650 | 0.92805 | 0.99317 |
| 113442 | 2700 | 0.94618 | 0.99967 |
| 115542 | 2750 | 0.94351 | 0.99835 |
| 117642 | 2800 | 0.93643 | 0.99817 |
| 119742 | 2850 | 0.93728 | 0.99921 |
| 121842 | 2900 | 0.96897 | 0.99582 |
| 123942 | 2950 | 0.93881 | 0.99904 |
| 126042 | 3000 | 0.93737 | 0.99204 |
| 128142 | 3050 | 0.93495 | 0.99379 |
| 130242 | 3100 | 0.9377 | 0.9917 |
| 132342 | 3150 | 0.9231 | 0.99523 |
| 134442 | 3200 | 0.94229 | 0.99665 |
| 136542 | 3250 | 0.9553 | 0.99385 |
| 138642 | 3300 | 0.92654 | 0.99041 |
| 140742 | 3350 | 0.93852 | 0.99674 |
| 142842 | 3400 | 0.95549 | 1 |
| 144942 | 3450 | 0.93715 | 0.99904 |
| 147042 | 3500 | 0.93688 | 0.9962 |
| 149142 | 3550 | 0.92603 | 0.99442 |
| 151242 | 3600 | 0.91628 | 0.99323 |
| 153342 | 3650 | 0.90451 | 0.99553 |
| 155442 | 3700 | 0.93543 | 1 |
| 157542 | 3750 | 0.92154 | 0.99959 |
| 159642 | 3800 | 0.91664 | 0.99537 |
| 161742 | 3850 | 0.91766 | 1 |
| 163842 | 3900 | 0.91858 | 0.99971 |
| 165942 | 3950 | 0.91817 | 1 |
| 168042 | 4000 | 0.91698 | 0.99412 |
| 170142 | 4050 | 0.91801 | 1 |
| 172242 | 4100 | 0.92555 | 0.99362 |
| 174342 | 4150 | 0.91798 | 0.992 |
| 176442 | 4200 | 0.91609 | 1 |
| 178542 | 4250 | 0.91823 | 0.99799 |
| 180642 | 4300 | 0.9177 | 0.98673 |
| 182742 | 4350 | 0.9173 | 0.99926 |
| 184842 | 4400 | 0.91782 | 0.99552 |
| 186942 | 4450 | 0.92711 | 0.99706 |
| 189042 | 4500 | 0.92039 | 1 |
| 191142 | 4550 | 0.92444 | 0.99456 |
| 193242 | 4600 | 0.91829 | 0.99596 |
| 195342 | 4650 | 0.9381 | 0.99582 |
| 197442 | 4700 | 0.91863 | 0.99501 |
| 199542 | 4750 | 0.92608 | 0.99556 |
| 201642 | 4800 | 0.92418 | 0.99395 |
| 203742 | 4850 | 0.91797 | 0.99002 |
| 205842 | 4900 | 0.92551 | 0.99767 |
| 207942 | 4950 | 0.92488 | 0.99973 |

</details>
