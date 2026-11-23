# pc_w_written_am_d10_s43

State: **completed**. Record made 2026-11-23 12:52:00 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_am_d10_s43

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | am_d10_s43.md |
| reply file sha256 | 04c801a89f35dc1ff14a890b5f715981fe8108724287fc8c635cf4795e75f730 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1274 / 1412 / 15730932 |
| written on top of | random_init |
| largest written value | 20000 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.23775 (after 5 steps) |
| best score | 0.53137 (after 2105 steps) |
| mean of the last 10 evaluations | 0.33164 |
| lowest of the last 10 evaluations | 0.32341 |
| last evaluation | 0.33574 (after 207905 steps) |
| score from training start positions, last evaluation | 0.45371 |
| first reached 0.5 | 2105 steps (= epoch 50.119 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.082842 / 8.407e-06 |
| validation loss, first / lowest / last | 0.10144 / 0.034257 / 0.14941 |
| action error of the sampling diagnostic, last | 0.17216 |
| largest gradient norm | 89.53 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | PC RTX 5070 Ti |
| host name | DESKTOP-OJLBDBK |
| GPU | NVIDIA GeForce RTX 5070 Ti, 16303 MiB, 610.88 |
| note | up to 3 runs shared the GPU; no MPS; paused while Valorant is open |
| torch / python | 2.7.1+cu128 / 3.9.25 |
| started | 2026-11-22 23:48:20 UTC |
| ended | 2026-11-23 12:49:59 UTC |
| wall-clock time (hours) | 13.028 |
| of which training steps | 8.248 |
| of which rollouts | 3.511 |
| of which validation | 0.38863 |
| of which sampling diagnostic | 0.81999 |
| of which checkpoints | 0.038331 |
| in no phase (start-up, pauses, restarts) | 0.021716 |
| steps per second while training | 7.0724 |
| seconds per rollout | 126.4 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_am_d10_s43 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_am_d10_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
| training demonstrations (max_train_episodes) | 10 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 42000 |
| batch size | 256 |
| evaluation every (epochs) | 420 |
| checkpoint every (epochs) | 420 |
| keep the last checkpoint | yes |
| validation every (epochs) | 84 |
| sampling diagnostic every (epochs) | 42 |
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
| validation every | 420 steps (84 epochs of 5 steps) |
| validation passes (spacings that differ) | 500 / 0 |
| evaluation every | 2100 steps (420 epochs of 5 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (42 epochs of 5 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.078966 0.081799 0.086419 0.085034 0.081991 0.093069 0.078195 0.12069 0.11772 0.10184 |

## Overrides on the command line

```
- training.seed=43
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- task.dataset.max_train_episodes=10
- training.num_epochs=42000
- training.rollout_every=420
- training.checkpoint_every=420
- training.val_every=84
- training.sample_every=42
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [am_d10_s43.md](am_d10_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.23775 | 0.21289 |
| 2105 | 420 | 0.53137 | 0.38393 |
| 4205 | 840 | 0.44497 | 0.54538 |
| 6305 | 1260 | 0.47287 | 0.44914 |
| 8405 | 1680 | 0.42493 | 0.37997 |
| 10505 | 2100 | 0.47019 | 0.52566 |
| 12605 | 2520 | 0.45523 | 0.33182 |
| 14705 | 2940 | 0.39144 | 0.4776 |
| 16805 | 3360 | 0.43032 | 0.48591 |
| 18905 | 3780 | 0.36213 | 0.32238 |
| 21005 | 4200 | 0.4306 | 0.30714 |
| 23105 | 4620 | 0.41768 | 0.3826 |
| 25205 | 5040 | 0.3536 | 0.40107 |
| 27305 | 5460 | 0.37547 | 0.51221 |
| 29405 | 5880 | 0.42045 | 0.38656 |
| 31505 | 6300 | 0.38116 | 0.4954 |
| 33605 | 6720 | 0.38185 | 0.5407 |
| 35705 | 7140 | 0.35438 | 0.52106 |
| 37805 | 7560 | 0.37963 | 0.40283 |
| 39905 | 7980 | 0.35613 | 0.53526 |
| 42005 | 8400 | 0.37902 | 0.39559 |
| 44105 | 8820 | 0.36781 | 0.45876 |
| 46205 | 9240 | 0.36344 | 0.44165 |
| 48305 | 9660 | 0.36466 | 0.52403 |
| 50405 | 10080 | 0.39512 | 0.50638 |
| 52505 | 10500 | 0.36059 | 0.51069 |
| 54605 | 10920 | 0.35427 | 0.52281 |
| 56705 | 11340 | 0.37635 | 0.43265 |
| 58805 | 11760 | 0.35555 | 0.51701 |
| 60905 | 12180 | 0.34435 | 0.50647 |
| 63005 | 12600 | 0.33563 | 0.54128 |
| 65105 | 13020 | 0.33134 | 0.52329 |
| 67205 | 13440 | 0.34304 | 0.53909 |
| 69305 | 13860 | 0.34625 | 0.52446 |
| 71405 | 14280 | 0.37531 | 0.44498 |
| 73505 | 14700 | 0.37156 | 0.52109 |
| 75605 | 15120 | 0.36958 | 0.52321 |
| 77705 | 15540 | 0.35367 | 0.50145 |
| 79805 | 15960 | 0.36243 | 0.49426 |
| 81905 | 16380 | 0.34656 | 0.53992 |
| 84005 | 16800 | 0.33909 | 0.53078 |
| 86105 | 17220 | 0.36816 | 0.53656 |
| 88205 | 17640 | 0.3803 | 0.47988 |
| 90305 | 18060 | 0.34252 | 0.52695 |
| 92405 | 18480 | 0.33276 | 0.51582 |
| 94505 | 18900 | 0.35797 | 0.52972 |
| 96605 | 19320 | 0.34861 | 0.51915 |
| 98705 | 19740 | 0.34891 | 0.53923 |
| 100805 | 20160 | 0.35078 | 0.53357 |
| 102905 | 20580 | 0.34317 | 0.52009 |
| 105005 | 21000 | 0.36027 | 0.5249 |
| 107105 | 21420 | 0.34887 | 0.51301 |
| 109205 | 21840 | 0.34871 | 0.53642 |
| 111305 | 22260 | 0.33888 | 0.50274 |
| 113405 | 22680 | 0.33864 | 0.53436 |
| 115505 | 23100 | 0.35513 | 0.47854 |
| 117605 | 23520 | 0.33309 | 0.51516 |
| 119705 | 23940 | 0.33063 | 0.52687 |
| 121805 | 24360 | 0.34029 | 0.50185 |
| 123905 | 24780 | 0.33784 | 0.53717 |
| 126005 | 25200 | 0.34441 | 0.46531 |
| 128105 | 25620 | 0.3509 | 0.53498 |
| 130205 | 26040 | 0.33261 | 0.47604 |
| 132305 | 26460 | 0.34379 | 0.47419 |
| 134405 | 26880 | 0.34418 | 0.53073 |
| 136505 | 27300 | 0.33051 | 0.53988 |
| 138605 | 27720 | 0.33515 | 0.4718 |
| 140705 | 28140 | 0.33735 | 0.46677 |
| 142805 | 28560 | 0.33295 | 0.46028 |
| 144905 | 28980 | 0.33914 | 0.46909 |
| 147005 | 29400 | 0.33567 | 0.46289 |
| 149105 | 29820 | 0.33841 | 0.47011 |
| 151205 | 30240 | 0.33908 | 0.46928 |
| 153305 | 30660 | 0.32915 | 0.45699 |
| 155405 | 31080 | 0.34436 | 0.46424 |
| 157505 | 31500 | 0.33848 | 0.46908 |
| 159605 | 31920 | 0.33534 | 0.46511 |
| 161705 | 32340 | 0.33721 | 0.46588 |
| 163805 | 32760 | 0.34233 | 0.45797 |
| 165905 | 33180 | 0.3355 | 0.44524 |
| 168005 | 33600 | 0.33971 | 0.45121 |
| 170105 | 34020 | 0.3291 | 0.4452 |
| 172205 | 34440 | 0.33809 | 0.44579 |
| 174305 | 34860 | 0.32396 | 0.46003 |
| 176405 | 35280 | 0.33469 | 0.44508 |
| 178505 | 35700 | 0.33127 | 0.4529 |
| 180605 | 36120 | 0.32291 | 0.45794 |
| 182705 | 36540 | 0.32931 | 0.42978 |
| 184805 | 36960 | 0.33139 | 0.45335 |
| 186905 | 37380 | 0.32612 | 0.44585 |
| 189005 | 37800 | 0.33485 | 0.44807 |
| 191105 | 38220 | 0.32641 | 0.45028 |
| 193205 | 38640 | 0.33716 | 0.45239 |
| 195305 | 39060 | 0.33125 | 0.45094 |
| 197405 | 39480 | 0.33562 | 0.44903 |
| 199505 | 39900 | 0.33245 | 0.45532 |
| 201605 | 40320 | 0.32341 | 0.45058 |
| 203705 | 40740 | 0.33351 | 0.4548 |
| 205805 | 41160 | 0.32596 | 0.45968 |
| 207905 | 41580 | 0.33574 | 0.45371 |

</details>
