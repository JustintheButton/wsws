# ws17_w_written_c_d90_s43

State: **completed**. Record made 2026-11-20 04:37:09 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_c_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | c_d90_s43.md |
| reply file sha256 | f0679adbc377b5e4dcb86c58f8720f339f810b05cc72efa6c74216f0f02d4d7b |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 65 / 65 / 57006358 |
| written on top of | random_init |
| largest written value | 1.0625 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.13112 (after 42 steps) |
| best score | 0.95779 (after 77742 steps) |
| mean of the last 10 evaluations | 0.92161 |
| lowest of the last 10 evaluations | 0.91259 |
| last evaluation | 0.93392 (after 207942 steps) |
| score from training start positions, last evaluation | 0.88715 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.9 | 14742 steps (= epoch 351 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.88601 / 7.9056e-05 |
| validation loss, first / lowest / last | 0.88445 / 0.0092149 / 0.063308 |
| action error of the sampling diagnostic, last | 7.8571 |
| largest gradient norm | 1.7385 |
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
| started | 2026-11-19 13:33:26 UTC |
| ended | 2026-11-19 22:25:37 UTC |
| wall-clock time (hours) | 8.8696 |
| of which training steps | 5.2556 |
| of which rollouts | 1.3956 |
| of which validation | 1.5903 |
| of which sampling diagnostic | 0.5925 |
| of which checkpoints | 0.033654 |
| in no phase (start-up, pauses, restarts) | 0.0019863 |
| steps per second while training | 11.099 |
| seconds per rollout | 50.241 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_c_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_c_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.88289 0.88706 0.8917 0.88861 0.88943 0.88175 0.87912 0.88101 0.87941 0.88813 |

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
- [c_d90_s43.md](c_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.13112 | 0.15139 |
| 2142 | 50 | 0.6129 | 0.6592 |
| 4242 | 100 | 0.86817 | 0.96606 |
| 6342 | 150 | 0.89153 | 0.97009 |
| 8442 | 200 | 0.89541 | 0.99621 |
| 10542 | 250 | 0.87602 | 0.98436 |
| 12642 | 300 | 0.89299 | 0.99565 |
| 14742 | 350 | 0.94171 | 0.99997 |
| 16842 | 400 | 0.88587 | 0.99619 |
| 18942 | 450 | 0.87214 | 0.99741 |
| 21042 | 500 | 0.87892 | 0.99754 |
| 23142 | 550 | 0.88012 | 0.99484 |
| 25242 | 600 | 0.85552 | 0.99655 |
| 27342 | 650 | 0.91751 | 0.9996 |
| 29442 | 700 | 0.92761 | 0.99588 |
| 31542 | 750 | 0.91452 | 0.98859 |
| 33642 | 800 | 0.89378 | 0.99524 |
| 35742 | 850 | 0.9483 | 0.99794 |
| 37842 | 900 | 0.9098 | 0.9979 |
| 39942 | 950 | 0.90948 | 0.98716 |
| 42042 | 1000 | 0.92877 | 0.97935 |
| 44142 | 1050 | 0.92549 | 0.9947 |
| 46242 | 1100 | 0.91184 | 0.99221 |
| 48342 | 1150 | 0.9367 | 0.99562 |
| 50442 | 1200 | 0.94546 | 0.99517 |
| 52542 | 1250 | 0.94473 | 0.99744 |
| 54642 | 1300 | 0.93837 | 0.98619 |
| 56742 | 1350 | 0.95403 | 0.99325 |
| 58842 | 1400 | 0.93096 | 0.99815 |
| 60942 | 1450 | 0.94217 | 0.99796 |
| 63042 | 1500 | 0.95491 | 0.99945 |
| 65142 | 1550 | 0.91032 | 0.99586 |
| 67242 | 1600 | 0.91202 | 0.99396 |
| 69342 | 1650 | 0.91935 | 0.98743 |
| 71442 | 1700 | 0.914 | 1 |
| 73542 | 1750 | 0.92446 | 1 |
| 75642 | 1800 | 0.93336 | 0.93343 |
| 77742 | 1850 | 0.95779 | 1 |
| 79842 | 1900 | 0.93264 | 0.9943 |
| 81942 | 1950 | 0.9388 | 0.99836 |
| 84042 | 2000 | 0.92773 | 0.99262 |
| 86142 | 2050 | 0.93732 | 0.9997 |
| 88242 | 2100 | 0.92199 | 0.99282 |
| 90342 | 2150 | 0.90822 | 1 |
| 92442 | 2200 | 0.91721 | 0.99789 |
| 94542 | 2250 | 0.92588 | 0.99836 |
| 96642 | 2300 | 0.94979 | 0.99928 |
| 98742 | 2350 | 0.92734 | 0.99128 |
| 100842 | 2400 | 0.93613 | 0.99543 |
| 102942 | 2450 | 0.92624 | 0.99679 |
| 105042 | 2500 | 0.93205 | 0.99255 |
| 107142 | 2550 | 0.95029 | 0.99799 |
| 109242 | 2600 | 0.92349 | 0.93191 |
| 111342 | 2650 | 0.93585 | 0.9802 |
| 113442 | 2700 | 0.92602 | 0.92099 |
| 115542 | 2750 | 0.9238 | 0.99864 |
| 117642 | 2800 | 0.9263 | 0.97973 |
| 119742 | 2850 | 0.92513 | 0.90633 |
| 121842 | 2900 | 0.92491 | 0.91375 |
| 123942 | 2950 | 0.92884 | 0.90597 |
| 126042 | 3000 | 0.92696 | 0.92178 |
| 128142 | 3050 | 0.93456 | 0.91421 |
| 130242 | 3100 | 0.91897 | 0.91962 |
| 132342 | 3150 | 0.93281 | 0.89111 |
| 134442 | 3200 | 0.92493 | 0.90329 |
| 136542 | 3250 | 0.9233 | 0.9002 |
| 138642 | 3300 | 0.92565 | 0.92066 |
| 140742 | 3350 | 0.92376 | 0.91673 |
| 142842 | 3400 | 0.94377 | 0.90712 |
| 144942 | 3450 | 0.92513 | 0.90109 |
| 147042 | 3500 | 0.92484 | 0.90366 |
| 149142 | 3550 | 0.92625 | 0.89964 |
| 151242 | 3600 | 0.93115 | 0.90549 |
| 153342 | 3650 | 0.9117 | 0.90384 |
| 155442 | 3700 | 0.90779 | 0.89415 |
| 157542 | 3750 | 0.92277 | 0.90389 |
| 159642 | 3800 | 0.92589 | 0.90507 |
| 161742 | 3850 | 0.92542 | 0.90455 |
| 163842 | 3900 | 0.91759 | 0.89272 |
| 165942 | 3950 | 0.91604 | 0.90595 |
| 168042 | 4000 | 0.90937 | 0.89343 |
| 170142 | 4050 | 0.93124 | 0.90076 |
| 172242 | 4100 | 0.90652 | 0.89944 |
| 174342 | 4150 | 0.90506 | 0.89755 |
| 176442 | 4200 | 0.92408 | 0.8917 |
| 178542 | 4250 | 0.94582 | 0.89985 |
| 180642 | 4300 | 0.90838 | 0.89027 |
| 182742 | 4350 | 0.9074 | 0.8908 |
| 184842 | 4400 | 0.94107 | 0.88798 |
| 186942 | 4450 | 0.91682 | 0.89016 |
| 189042 | 4500 | 0.91669 | 0.88332 |
| 191142 | 4550 | 0.91536 | 0.88837 |
| 193242 | 4600 | 0.9318 | 0.89569 |
| 195342 | 4650 | 0.93364 | 0.88871 |
| 197442 | 4700 | 0.91259 | 0.89099 |
| 199542 | 4750 | 0.91328 | 0.89081 |
| 201642 | 4800 | 0.92273 | 0.88006 |
| 203742 | 4850 | 0.91789 | 0.88194 |
| 205842 | 4900 | 0.91823 | 0.87543 |
| 207942 | 4950 | 0.93392 | 0.88715 |

</details>
