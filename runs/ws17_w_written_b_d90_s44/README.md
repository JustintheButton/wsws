# ws17_w_written_b_d90_s44

State: **completed**. Record made 2026-11-20 04:37:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_b_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | b_d90_s44.md |
| reply file sha256 | d079f57b5f5c648c413894d83b27bb1e163a1be33741f999ffcc0a0382d64fde |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 738 / 900 / 5216146 |
| written on top of | random_init |
| largest written value | 440 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.18075 (after 42 steps) |
| best score | 0.95762 (after 163842 steps) |
| mean of the last 10 evaluations | 0.92049 |
| lowest of the last 10 evaluations | 0.90067 |
| last evaluation | 0.91187 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99511 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.091383 / 0.00011478 |
| validation loss, first / lowest / last | 0.090394 / 0.0080755 / 0.05244 |
| action error of the sampling diagnostic, last | 13.766 |
| largest gradient norm | 1.9636 |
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
| started | 2026-11-19 04:39:51 UTC |
| ended | 2026-11-19 13:32:59 UTC |
| wall-clock time (hours) | 8.8855 |
| of which training steps | 5.2509 |
| of which rollouts | 1.4259 |
| of which validation | 1.5847 |
| of which sampling diagnostic | 0.5887 |
| of which checkpoints | 0.033396 |
| in no phase (start-up, pauses, restarts) | 0.0019694 |
| steps per second while training | 11.109 |
| seconds per rollout | 51.331 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_b_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_b_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.1064 0.10877 0.094216 0.098465 0.099758 0.094321 0.083212 0.088474 0.10375 0.085495 |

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
- [b_d90_s44.md](b_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.18075 | 0.15579 |
| 2142 | 50 | 0.89724 | 0.88694 |
| 4242 | 100 | 0.89543 | 0.93388 |
| 6342 | 150 | 0.91738 | 0.99287 |
| 8442 | 200 | 0.90657 | 0.9089 |
| 10542 | 250 | 0.90428 | 0.99062 |
| 12642 | 300 | 0.90003 | 0.99952 |
| 14742 | 350 | 0.88095 | 0.99998 |
| 16842 | 400 | 0.9273 | 0.97273 |
| 18942 | 450 | 0.8986 | 0.98768 |
| 21042 | 500 | 0.91615 | 0.99891 |
| 23142 | 550 | 0.91133 | 0.99654 |
| 25242 | 600 | 0.89305 | 0.99864 |
| 27342 | 650 | 0.91735 | 0.99519 |
| 29442 | 700 | 0.89658 | 0.99821 |
| 31542 | 750 | 0.91833 | 0.99701 |
| 33642 | 800 | 0.91274 | 0.99971 |
| 35742 | 850 | 0.89637 | 0.99472 |
| 37842 | 900 | 0.95526 | 0.99185 |
| 39942 | 950 | 0.91106 | 0.9994 |
| 42042 | 1000 | 0.93288 | 0.99989 |
| 44142 | 1050 | 0.90821 | 0.99446 |
| 46242 | 1100 | 0.9126 | 1 |
| 48342 | 1150 | 0.93448 | 0.99505 |
| 50442 | 1200 | 0.91408 | 0.99482 |
| 52542 | 1250 | 0.93662 | 0.9963 |
| 54642 | 1300 | 0.93221 | 0.99539 |
| 56742 | 1350 | 0.93088 | 1 |
| 58842 | 1400 | 0.9118 | 0.99507 |
| 60942 | 1450 | 0.95395 | 0.99854 |
| 63042 | 1500 | 0.93041 | 0.99299 |
| 65142 | 1550 | 0.93702 | 0.99826 |
| 67242 | 1600 | 0.9313 | 0.98387 |
| 69342 | 1650 | 0.93242 | 0.99954 |
| 71442 | 1700 | 0.8886 | 0.99043 |
| 73542 | 1750 | 0.9372 | 1 |
| 75642 | 1800 | 0.91469 | 0.99524 |
| 77742 | 1850 | 0.95553 | 0.9853 |
| 79842 | 1900 | 0.93106 | 0.99879 |
| 81942 | 1950 | 0.93348 | 0.9957 |
| 84042 | 2000 | 0.91547 | 0.99049 |
| 86142 | 2050 | 0.91451 | 0.99836 |
| 88242 | 2100 | 0.90085 | 0.99595 |
| 90342 | 2150 | 0.94958 | 0.99297 |
| 92442 | 2200 | 0.93607 | 0.99707 |
| 94542 | 2250 | 0.93334 | 0.99821 |
| 96642 | 2300 | 0.94497 | 0.99722 |
| 98742 | 2350 | 0.95448 | 0.99415 |
| 100842 | 2400 | 0.9175 | 1 |
| 102942 | 2450 | 0.93075 | 0.9881 |
| 105042 | 2500 | 0.9331 | 1 |
| 107142 | 2550 | 0.93595 | 0.99651 |
| 109242 | 2600 | 0.94483 | 1 |
| 111342 | 2650 | 0.89768 | 1 |
| 113442 | 2700 | 0.9046 | 0.9968 |
| 115542 | 2750 | 0.95346 | 0.99831 |
| 117642 | 2800 | 0.91706 | 0.99942 |
| 119742 | 2850 | 0.94542 | 1 |
| 121842 | 2900 | 0.93674 | 0.99835 |
| 123942 | 2950 | 0.93193 | 0.9978 |
| 126042 | 3000 | 0.95174 | 0.92812 |
| 128142 | 3050 | 0.93017 | 1 |
| 130242 | 3100 | 0.95231 | 0.99497 |
| 132342 | 3150 | 0.95305 | 1 |
| 134442 | 3200 | 0.93335 | 1 |
| 136542 | 3250 | 0.93426 | 0.99386 |
| 138642 | 3300 | 0.93833 | 0.99988 |
| 140742 | 3350 | 0.93386 | 1 |
| 142842 | 3400 | 0.94973 | 0.99783 |
| 144942 | 3450 | 0.92673 | 0.99497 |
| 147042 | 3500 | 0.93063 | 0.99526 |
| 149142 | 3550 | 0.93944 | 0.99231 |
| 151242 | 3600 | 0.94498 | 1 |
| 153342 | 3650 | 0.94405 | 0.99124 |
| 155442 | 3700 | 0.94009 | 0.9983 |
| 157542 | 3750 | 0.94104 | 0.99817 |
| 159642 | 3800 | 0.93876 | 0.99574 |
| 161742 | 3850 | 0.92855 | 0.99644 |
| 163842 | 3900 | 0.95762 | 1 |
| 165942 | 3950 | 0.93968 | 0.99694 |
| 168042 | 4000 | 0.93456 | 0.99705 |
| 170142 | 4050 | 0.92324 | 0.99286 |
| 172242 | 4100 | 0.94597 | 0.99391 |
| 174342 | 4150 | 0.93293 | 0.99758 |
| 176442 | 4200 | 0.92657 | 0.99952 |
| 178542 | 4250 | 0.92883 | 0.99712 |
| 180642 | 4300 | 0.92025 | 0.9966 |
| 182742 | 4350 | 0.91422 | 0.99632 |
| 184842 | 4400 | 0.92054 | 0.99554 |
| 186942 | 4450 | 0.91864 | 0.99367 |
| 189042 | 4500 | 0.91391 | 0.99908 |
| 191142 | 4550 | 0.91788 | 0.9992 |
| 193242 | 4600 | 0.92003 | 0.99834 |
| 195342 | 4650 | 0.93453 | 0.99942 |
| 197442 | 4700 | 0.90067 | 0.98326 |
| 199542 | 4750 | 0.93356 | 1 |
| 201642 | 4800 | 0.92186 | 0.99953 |
| 203742 | 4850 | 0.93473 | 0.99796 |
| 205842 | 4900 | 0.91583 | 0.99893 |
| 207942 | 4950 | 0.91187 | 0.99511 |

</details>
