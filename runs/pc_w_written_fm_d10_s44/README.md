# pc_w_written_fm_d10_s44

State: **completed**. Record made 2026-11-24 20:18:26 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_fm_d10_s44

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | fm_d10_s44.md |
| reply file sha256 | 2cdf31d2d1e6d988a401227cab7e632d3086982b22f62b78882b028dbc760c94 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 432 / 564 / 17677720 |
| written on top of | random_init |
| largest written value | 7 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.16992 (after 5 steps) |
| best score | 0.36956 (after 46205 steps) |
| mean of the last 10 evaluations | 0.30177 |
| lowest of the last 10 evaluations | 0.27963 |
| last evaluation | 0.31621 (after 207905 steps) |
| score from training start positions, last evaluation | 0.29755 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.086114 / 0.00080575 |
| validation loss, first / lowest / last | 0.086813 / 0.023418 / 0.11899 |
| action error of the sampling diagnostic, last | 55.499 |
| largest gradient norm | 1.8633 |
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
| started | 2026-11-24 07:25:06 UTC |
| ended | 2026-11-24 20:16:38 UTC |
| wall-clock time (hours) | 12.859 |
| of which training steps | 8.4843 |
| of which rollouts | 3.077 |
| of which validation | 0.39748 |
| of which sampling diagnostic | 0.8429 |
| of which checkpoints | 0.035656 |
| in no phase (start-up, pauses, restarts) | 0.021658 |
| steps per second while training | 6.8754 |
| seconds per rollout | 110.77 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d10_s44 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d10_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.0862 0.087401 0.082752 0.087496 0.086723 0.0808 0.092344 0.075694 0.078409 0.084448 |

## Overrides on the command line

```
- training.seed=44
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
- [fm_d10_s44.md](fm_d10_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.16992 | 0.25311 |
| 2105 | 420 | 0.23831 | 0.29673 |
| 4205 | 840 | 0.21891 | 0.29961 |
| 6305 | 1260 | 0.28604 | 0.23546 |
| 8405 | 1680 | 0.2354 | 0.32472 |
| 10505 | 2100 | 0.27995 | 0.22598 |
| 12605 | 2520 | 0.30426 | 0.24945 |
| 14705 | 2940 | 0.28752 | 0.2683 |
| 16805 | 3360 | 0.33985 | 0.27634 |
| 18905 | 3780 | 0.28935 | 0.22864 |
| 21005 | 4200 | 0.29617 | 0.22661 |
| 23105 | 4620 | 0.30648 | 0.23061 |
| 25205 | 5040 | 0.35695 | 0.22497 |
| 27305 | 5460 | 0.36887 | 0.20809 |
| 29405 | 5880 | 0.30726 | 0.23085 |
| 31505 | 6300 | 0.35336 | 0.21148 |
| 33605 | 6720 | 0.29389 | 0.2246 |
| 35705 | 7140 | 0.36503 | 0.2217 |
| 37805 | 7560 | 0.3359 | 0.21326 |
| 39905 | 7980 | 0.34338 | 0.22029 |
| 42005 | 8400 | 0.36408 | 0.2065 |
| 44105 | 8820 | 0.3417 | 0.35622 |
| 46205 | 9240 | 0.36956 | 0.21984 |
| 48305 | 9660 | 0.31691 | 0.23143 |
| 50405 | 10080 | 0.31729 | 0.2351 |
| 52505 | 10500 | 0.30525 | 0.24861 |
| 54605 | 10920 | 0.31285 | 0.25015 |
| 56705 | 11340 | 0.31924 | 0.23327 |
| 58805 | 11760 | 0.30261 | 0.22513 |
| 60905 | 12180 | 0.3166 | 0.23225 |
| 63005 | 12600 | 0.31413 | 0.29309 |
| 65105 | 13020 | 0.30758 | 0.29087 |
| 67205 | 13440 | 0.29 | 0.22643 |
| 69305 | 13860 | 0.29857 | 0.21392 |
| 71405 | 14280 | 0.29015 | 0.23574 |
| 73505 | 14700 | 0.3083 | 0.30372 |
| 75605 | 15120 | 0.31797 | 0.25216 |
| 77705 | 15540 | 0.29195 | 0.23201 |
| 79805 | 15960 | 0.29569 | 0.3185 |
| 81905 | 16380 | 0.30546 | 0.29545 |
| 84005 | 16800 | 0.30033 | 0.33164 |
| 86105 | 17220 | 0.27491 | 0.24072 |
| 88205 | 17640 | 0.28871 | 0.24208 |
| 90305 | 18060 | 0.31112 | 0.24842 |
| 92405 | 18480 | 0.2858 | 0.3022 |
| 94505 | 18900 | 0.31052 | 0.24822 |
| 96605 | 19320 | 0.29262 | 0.25114 |
| 98705 | 19740 | 0.2985 | 0.24979 |
| 100805 | 20160 | 0.31343 | 0.24519 |
| 102905 | 20580 | 0.33025 | 0.24793 |
| 105005 | 21000 | 0.26691 | 0.25945 |
| 107105 | 21420 | 0.30334 | 0.25484 |
| 109205 | 21840 | 0.30859 | 0.27945 |
| 111305 | 22260 | 0.28549 | 0.28076 |
| 113405 | 22680 | 0.31135 | 0.27968 |
| 115505 | 23100 | 0.26681 | 0.30059 |
| 117605 | 23520 | 0.29983 | 0.27714 |
| 119705 | 23940 | 0.26909 | 0.30084 |
| 121805 | 24360 | 0.30378 | 0.25871 |
| 123905 | 24780 | 0.30612 | 0.26564 |
| 126005 | 25200 | 0.314 | 0.26491 |
| 128105 | 25620 | 0.30281 | 0.31709 |
| 130205 | 26040 | 0.32101 | 0.25969 |
| 132305 | 26460 | 0.29103 | 0.26369 |
| 134405 | 26880 | 0.30315 | 0.26268 |
| 136505 | 27300 | 0.28553 | 0.25747 |
| 138605 | 27720 | 0.31601 | 0.25904 |
| 140705 | 28140 | 0.30762 | 0.32764 |
| 142805 | 28560 | 0.3234 | 0.26123 |
| 144905 | 28980 | 0.30245 | 0.26621 |
| 147005 | 29400 | 0.28709 | 0.30023 |
| 149105 | 29820 | 0.30686 | 0.26851 |
| 151205 | 30240 | 0.31444 | 0.3214 |
| 153305 | 30660 | 0.30597 | 0.26762 |
| 155405 | 31080 | 0.30473 | 0.26043 |
| 157505 | 31500 | 0.31133 | 0.2638 |
| 159605 | 31920 | 0.30088 | 0.2614 |
| 161705 | 32340 | 0.34522 | 0.27379 |
| 163805 | 32760 | 0.31816 | 0.26283 |
| 165905 | 33180 | 0.29539 | 0.26027 |
| 168005 | 33600 | 0.30504 | 0.26272 |
| 170105 | 34020 | 0.32668 | 0.25007 |
| 172205 | 34440 | 0.31354 | 0.2708 |
| 174305 | 34860 | 0.29308 | 0.27028 |
| 176405 | 35280 | 0.29995 | 0.29888 |
| 178505 | 35700 | 0.32169 | 0.26948 |
| 180605 | 36120 | 0.31511 | 0.26899 |
| 182705 | 36540 | 0.31714 | 0.27003 |
| 184805 | 36960 | 0.33076 | 0.26398 |
| 186905 | 37380 | 0.31251 | 0.26227 |
| 189005 | 37800 | 0.29701 | 0.26776 |
| 191105 | 38220 | 0.28363 | 0.26116 |
| 193205 | 38640 | 0.32479 | 0.26165 |
| 195305 | 39060 | 0.32907 | 0.26093 |
| 197405 | 39480 | 0.27963 | 0.26933 |
| 199505 | 39900 | 0.30763 | 0.26614 |
| 201605 | 40320 | 0.3079 | 0.26615 |
| 203705 | 40740 | 0.28821 | 0.26917 |
| 205805 | 41160 | 0.28361 | 0.29332 |
| 207905 | 41580 | 0.31621 | 0.29755 |

</details>
