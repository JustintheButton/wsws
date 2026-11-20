# ws17_w_written_b_d90_s43

State: **completed**. Record made 2026-11-20 04:37:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_b_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | b_d90_s43.md |
| reply file sha256 | e0324f82f4321d5b6669213c25129eaa93d51c56ef348bbb55742838800cfc2b |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 908 / 996 / 5693245 |
| written on top of | random_init |
| largest written value | 414.78 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.14095 (after 42 steps) |
| best score | 0.97547 (after 18942 steps) |
| mean of the last 10 evaluations | 0.93929 |
| lowest of the last 10 evaluations | 0.91775 |
| last evaluation | 0.91775 (after 207942 steps) |
| score from training start positions, last evaluation | 0.85519 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.087566 / 5.0138e-05 |
| validation loss, first / lowest / last | 0.082769 / 0.0083169 / 0.067708 |
| action error of the sampling diagnostic, last | 0.59194 |
| largest gradient norm | 2.0009 |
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
| started | 2026-11-19 03:16:21 UTC |
| ended | 2026-11-19 12:09:09 UTC |
| wall-clock time (hours) | 8.8801 |
| of which training steps | 5.2396 |
| of which rollouts | 1.4029 |
| of which validation | 1.5953 |
| of which sampling diagnostic | 0.60694 |
| of which checkpoints | 0.033338 |
| in no phase (start-up, pauses, restarts) | 0.0020181 |
| steps per second while training | 11.133 |
| seconds per rollout | 50.504 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_b_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_b_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.069586 0.076002 0.094933 0.08177 0.089371 0.095702 0.10632 0.10886 0.07512 0.092027 |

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
- [b_d90_s43.md](b_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.14095 | 0.11706 |
| 2142 | 50 | 0.8515 | 0.94288 |
| 4242 | 100 | 0.88461 | 0.85759 |
| 6342 | 150 | 0.91267 | 0.99048 |
| 8442 | 200 | 0.91725 | 0.99219 |
| 10542 | 250 | 0.94397 | 0.99365 |
| 12642 | 300 | 0.95372 | 0.92207 |
| 14742 | 350 | 0.94513 | 0.9993 |
| 16842 | 400 | 0.91673 | 0.91945 |
| 18942 | 450 | 0.97547 | 0.98877 |
| 21042 | 500 | 0.93669 | 0.9991 |
| 23142 | 550 | 0.95828 | 0.99244 |
| 25242 | 600 | 0.95235 | 0.99456 |
| 27342 | 650 | 0.95785 | 0.99993 |
| 29442 | 700 | 0.95274 | 0.99764 |
| 31542 | 750 | 0.95854 | 0.98629 |
| 33642 | 800 | 0.94437 | 1 |
| 35742 | 850 | 0.95819 | 0.90599 |
| 37842 | 900 | 0.93862 | 0.9762 |
| 39942 | 950 | 0.9347 | 1 |
| 42042 | 1000 | 0.94807 | 0.98831 |
| 44142 | 1050 | 0.95284 | 1 |
| 46242 | 1100 | 0.9587 | 0.89731 |
| 48342 | 1150 | 0.95376 | 0.99711 |
| 50442 | 1200 | 0.93544 | 0.92433 |
| 52542 | 1250 | 0.95565 | 0.8708 |
| 54642 | 1300 | 0.95603 | 0.87079 |
| 56742 | 1350 | 0.95603 | 0.99154 |
| 58842 | 1400 | 0.95501 | 0.85838 |
| 60942 | 1450 | 0.95845 | 0.99912 |
| 63042 | 1500 | 0.92355 | 0.9923 |
| 65142 | 1550 | 0.95625 | 0.85396 |
| 67242 | 1600 | 0.93701 | 1 |
| 69342 | 1650 | 0.95863 | 0.99661 |
| 71442 | 1700 | 0.95609 | 0.92288 |
| 73542 | 1750 | 0.95865 | 0.99917 |
| 75642 | 1800 | 0.95532 | 0.85206 |
| 77742 | 1850 | 0.93935 | 0.97515 |
| 79842 | 1900 | 0.95838 | 1 |
| 81942 | 1950 | 0.95876 | 1 |
| 84042 | 2000 | 0.94537 | 0.99995 |
| 86142 | 2050 | 0.95474 | 0.85547 |
| 88242 | 2100 | 0.92559 | 1 |
| 90342 | 2150 | 0.92281 | 0.85677 |
| 92442 | 2200 | 0.93759 | 0.99963 |
| 94542 | 2250 | 0.94623 | 0.87689 |
| 96642 | 2300 | 0.95878 | 0.85366 |
| 98742 | 2350 | 0.93829 | 0.89594 |
| 100842 | 2400 | 0.95856 | 0.85426 |
| 102942 | 2450 | 0.94574 | 0.99886 |
| 105042 | 2500 | 0.93948 | 0.99995 |
| 107142 | 2550 | 0.95849 | 0.99895 |
| 109242 | 2600 | 0.93797 | 0.99995 |
| 111342 | 2650 | 0.95966 | 1 |
| 113442 | 2700 | 0.94087 | 0.85337 |
| 115542 | 2750 | 0.95896 | 0.9109 |
| 117642 | 2800 | 0.95623 | 0.87594 |
| 119742 | 2850 | 0.95914 | 0.99998 |
| 121842 | 2900 | 0.95684 | 0.9999 |
| 123942 | 2950 | 0.95712 | 0.85228 |
| 126042 | 3000 | 0.94775 | 0.86761 |
| 128142 | 3050 | 0.95914 | 0.99893 |
| 130242 | 3100 | 0.95788 | 0.98467 |
| 132342 | 3150 | 0.95609 | 1 |
| 134442 | 3200 | 0.95384 | 0.85682 |
| 136542 | 3250 | 0.95691 | 0.86774 |
| 138642 | 3300 | 0.95829 | 1 |
| 140742 | 3350 | 0.95963 | 0.88248 |
| 142842 | 3400 | 0.95893 | 1 |
| 144942 | 3450 | 0.95755 | 0.86942 |
| 147042 | 3500 | 0.95795 | 0.85221 |
| 149142 | 3550 | 0.95603 | 0.99855 |
| 151242 | 3600 | 0.95754 | 0.98858 |
| 153342 | 3650 | 0.95834 | 0.98871 |
| 155442 | 3700 | 0.95738 | 1 |
| 157542 | 3750 | 0.95867 | 0.87566 |
| 159642 | 3800 | 0.95844 | 0.98904 |
| 161742 | 3850 | 0.95604 | 0.98974 |
| 163842 | 3900 | 0.95713 | 0.91553 |
| 165942 | 3950 | 0.95889 | 0.98818 |
| 168042 | 4000 | 0.95908 | 0.88348 |
| 170142 | 4050 | 0.95749 | 0.97693 |
| 172242 | 4100 | 0.95894 | 0.85356 |
| 174342 | 4150 | 0.95641 | 0.98355 |
| 176442 | 4200 | 0.9377 | 0.96275 |
| 178542 | 4250 | 0.95731 | 0.86057 |
| 180642 | 4300 | 0.95809 | 0.88247 |
| 182742 | 4350 | 0.95864 | 0.96742 |
| 184842 | 4400 | 0.93854 | 0.88335 |
| 186942 | 4450 | 0.93753 | 0.84956 |
| 189042 | 4500 | 0.95669 | 0.87231 |
| 191142 | 4550 | 0.93727 | 1 |
| 193242 | 4600 | 0.93917 | 1 |
| 195342 | 4650 | 0.93751 | 0.86724 |
| 197442 | 4700 | 0.93675 | 0.86387 |
| 199542 | 4750 | 0.93802 | 0.85244 |
| 201642 | 4800 | 0.93712 | 0.85422 |
| 203742 | 4850 | 0.93639 | 0.85352 |
| 205842 | 4900 | 0.95625 | 0.87928 |
| 207942 | 4950 | 0.91775 | 0.85519 |

</details>
