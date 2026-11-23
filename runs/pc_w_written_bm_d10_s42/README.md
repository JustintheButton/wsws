# pc_w_written_bm_d10_s42

State: **completed**. Record made 2026-11-23 00:16:58 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_bm_d10_s42

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | bm_d10_s42.md |
| reply file sha256 | 1aeb3e1e849bdd95ad9d0bfcaeb4382e137082873ff3ef0249ea292657f48b43 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 74 / 74 / 60415744 |
| written on top of | random_init |
| largest written value | 4.0242 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11715 (after 5 steps) |
| best score | 0.34686 (after 92405 steps) |
| mean of the last 10 evaluations | 0.27972 |
| lowest of the last 10 evaluations | 0.25562 |
| last evaluation | 0.25562 (after 207905 steps) |
| score from training start positions, last evaluation | 0.23826 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0531 / 8.9739e-05 |
| validation loss, first / lowest / last | 1.0537 / 0.027287 / 0.15318 |
| action error of the sampling diagnostic, last | 0.60544 |
| largest gradient norm | 4.4952 |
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
| started | 2026-11-22 09:04:29 UTC |
| ended | 2026-11-22 23:43:04 UTC |
| wall-clock time (hours) | 14.643 |
| of which training steps | 9.8305 |
| of which rollouts | 3.2979 |
| of which validation | 0.46888 |
| of which sampling diagnostic | 0.98632 |
| of which checkpoints | 0.037685 |
| in no phase (start-up, pauses, restarts) | 0.021802 |
| steps per second while training | 5.9339 |
| seconds per rollout | 118.73 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_bm_d10_s42 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_bm_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 1.0511 1.0479 1.0516 1.0608 1.054 1.0535 1.0432 1.0375 1.0474 1.0435 |

## Overrides on the command line

```
- training.seed=42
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
- [bm_d10_s42.md](bm_d10_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.11715 | 0.22609 |
| 2105 | 420 | 0.15318 | 0.29452 |
| 4205 | 840 | 0.19371 | 0.26594 |
| 6305 | 1260 | 0.20844 | 0.24924 |
| 8405 | 1680 | 0.24501 | 0.14555 |
| 10505 | 2100 | 0.25176 | 0.22236 |
| 12605 | 2520 | 0.26574 | 0.23604 |
| 14705 | 2940 | 0.25987 | 0.243 |
| 16805 | 3360 | 0.2002 | 0.24427 |
| 18905 | 3780 | 0.25219 | 0.22039 |
| 21005 | 4200 | 0.25651 | 0.23614 |
| 23105 | 4620 | 0.25237 | 0.23263 |
| 25205 | 5040 | 0.28917 | 0.23326 |
| 27305 | 5460 | 0.26996 | 0.23492 |
| 29405 | 5880 | 0.28294 | 0.21955 |
| 31505 | 6300 | 0.31926 | 0.2351 |
| 33605 | 6720 | 0.24852 | 0.23734 |
| 35705 | 7140 | 0.27874 | 0.2335 |
| 37805 | 7560 | 0.28071 | 0.23097 |
| 39905 | 7980 | 0.32 | 0.22235 |
| 42005 | 8400 | 0.33125 | 0.2344 |
| 44105 | 8820 | 0.2648 | 0.23651 |
| 46205 | 9240 | 0.28794 | 0.23578 |
| 48305 | 9660 | 0.31904 | 0.23671 |
| 50405 | 10080 | 0.31447 | 0.22831 |
| 52505 | 10500 | 0.31571 | 0.31125 |
| 54605 | 10920 | 0.33365 | 0.22851 |
| 56705 | 11340 | 0.2906 | 0.27664 |
| 58805 | 11760 | 0.33539 | 0.23292 |
| 60905 | 12180 | 0.30205 | 0.23862 |
| 63005 | 12600 | 0.31178 | 0.33072 |
| 65105 | 13020 | 0.30351 | 0.33401 |
| 67205 | 13440 | 0.30632 | 0.31857 |
| 69305 | 13860 | 0.30385 | 0.30515 |
| 71405 | 14280 | 0.30186 | 0.32404 |
| 73505 | 14700 | 0.30204 | 0.33169 |
| 75605 | 15120 | 0.29502 | 0.26381 |
| 77705 | 15540 | 0.3244 | 0.33322 |
| 79805 | 15960 | 0.34041 | 0.29252 |
| 81905 | 16380 | 0.32047 | 0.31768 |
| 84005 | 16800 | 0.34383 | 0.31962 |
| 86105 | 17220 | 0.3378 | 0.32205 |
| 88205 | 17640 | 0.30086 | 0.32074 |
| 90305 | 18060 | 0.29172 | 0.29895 |
| 92405 | 18480 | 0.34686 | 0.30299 |
| 94505 | 18900 | 0.30354 | 0.32118 |
| 96605 | 19320 | 0.30943 | 0.29702 |
| 98705 | 19740 | 0.32654 | 0.32304 |
| 100805 | 20160 | 0.30974 | 0.32817 |
| 102905 | 20580 | 0.33118 | 0.27847 |
| 105005 | 21000 | 0.31734 | 0.2989 |
| 107105 | 21420 | 0.31404 | 0.2383 |
| 109205 | 21840 | 0.34594 | 0.31494 |
| 111305 | 22260 | 0.31835 | 0.31924 |
| 113405 | 22680 | 0.30941 | 0.31008 |
| 115505 | 23100 | 0.32903 | 0.30036 |
| 117605 | 23520 | 0.29263 | 0.34006 |
| 119705 | 23940 | 0.31641 | 0.29309 |
| 121805 | 24360 | 0.30131 | 0.30849 |
| 123905 | 24780 | 0.29008 | 0.29585 |
| 126005 | 25200 | 0.28181 | 0.31676 |
| 128105 | 25620 | 0.33097 | 0.24126 |
| 130205 | 26040 | 0.26006 | 0.31442 |
| 132305 | 26460 | 0.30727 | 0.29827 |
| 134405 | 26880 | 0.28756 | 0.36546 |
| 136505 | 27300 | 0.29103 | 0.3021 |
| 138605 | 27720 | 0.28649 | 0.2215 |
| 140705 | 28140 | 0.31298 | 0.2287 |
| 142805 | 28560 | 0.31874 | 0.30606 |
| 144905 | 28980 | 0.32047 | 0.29421 |
| 147005 | 29400 | 0.33006 | 0.22102 |
| 149105 | 29820 | 0.31125 | 0.30015 |
| 151205 | 30240 | 0.3367 | 0.21829 |
| 153305 | 30660 | 0.2917 | 0.29205 |
| 155405 | 31080 | 0.29501 | 0.28721 |
| 157505 | 31500 | 0.297 | 0.28668 |
| 159605 | 31920 | 0.28367 | 0.29358 |
| 161705 | 32340 | 0.29319 | 0.28747 |
| 163805 | 32760 | 0.27547 | 0.22882 |
| 165905 | 33180 | 0.2906 | 0.28811 |
| 168005 | 33600 | 0.30233 | 0.30941 |
| 170105 | 34020 | 0.28613 | 0.29268 |
| 172205 | 34440 | 0.28914 | 0.29263 |
| 174305 | 34860 | 0.28213 | 0.2364 |
| 176405 | 35280 | 0.26002 | 0.31017 |
| 178505 | 35700 | 0.2826 | 0.30862 |
| 180605 | 36120 | 0.25547 | 0.24337 |
| 182705 | 36540 | 0.28455 | 0.23573 |
| 184805 | 36960 | 0.26639 | 0.23603 |
| 186905 | 37380 | 0.26847 | 0.23929 |
| 189005 | 37800 | 0.30434 | 0.30395 |
| 191105 | 38220 | 0.2984 | 0.24371 |
| 193205 | 38640 | 0.27201 | 0.31088 |
| 195305 | 39060 | 0.2891 | 0.30399 |
| 197405 | 39480 | 0.27061 | 0.23488 |
| 199505 | 39900 | 0.26586 | 0.30411 |
| 201605 | 40320 | 0.27555 | 0.24407 |
| 203705 | 40740 | 0.28208 | 0.24388 |
| 205805 | 41160 | 0.28361 | 0.30578 |
| 207905 | 41580 | 0.25562 | 0.23826 |

</details>
