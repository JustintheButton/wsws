# a40_w_written_p_d10_s43

State: **completed**. Record made 2026-11-20 19:05:33 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_p_d10_s43

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 10 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | p_d10_s43.md |
| reply file sha256 | 19336ad7a2dcd2645f3e5f955fb9782310885daa953a6d7eef71a76c2d326681 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 146 / 201 / 341 |
| written on top of | zero |
| largest written value | 5000 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.15506 (after 5 steps) |
| best score | 0.15506 (after 5 steps) |
| mean of the last 10 evaluations | 0.12562 |
| lowest of the last 10 evaluations | 0.10468 |
| last evaluation | 0.12433 (after 207905 steps) |
| score from training start positions, last evaluation | 0.10673 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 83.347 / 0.88538 |
| validation loss, first / lowest / last | 82.339 / 0.88499 / 0.88695 |
| action error of the sampling diagnostic, last | 45904 |
| largest gradient norm | 1025.7 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 0 of 2, shared under MPS) |
| note | up to 14 training runs at once, 10 pinned CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-19 09:21:06 UTC |
| ended | 2026-11-20 16:19:53 UTC |
| wall-clock time (hours) | 30.98 |
| of which training steps | 20.407 |
| of which rollouts | 7.0316 |
| of which validation | 1.0654 |
| of which sampling diagnostic | 2.2731 |
| of which checkpoints | 0.12805 |
| in no phase (start-up, pauses, restarts) | 0.07441 |
| steps per second while training | 2.8585 |
| seconds per rollout | 253.14 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d10_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d10_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 84.538 83.875 81.609 83.568 83.144 82.278 81.3 78.135 80.058 79.825 |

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
- [p_d10_s43.md](p_d10_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.15506 | 0.27243 |
| 2105 | 420 | 0.11741 | 0.14057 |
| 4205 | 840 | 0.11125 | 0.14283 |
| 6305 | 1260 | 0.12789 | 0.11702 |
| 8405 | 1680 | 0.11371 | 0.12945 |
| 10505 | 2100 | 0.13725 | 0.14618 |
| 12605 | 2520 | 0.12077 | 0.19443 |
| 14705 | 2940 | 0.12494 | 0.15329 |
| 16805 | 3360 | 0.13585 | 0.17141 |
| 18905 | 3780 | 0.11231 | 0.18391 |
| 21005 | 4200 | 0.11924 | 0.077183 |
| 23105 | 4620 | 0.12755 | 0.19551 |
| 25205 | 5040 | 0.14834 | 0.1337 |
| 27305 | 5460 | 0.12146 | 0.11493 |
| 29405 | 5880 | 0.12882 | 0.13572 |
| 31505 | 6300 | 0.1006 | 0.1847 |
| 33605 | 6720 | 0.12052 | 0.12724 |
| 35705 | 7140 | 0.10613 | 0.21475 |
| 37805 | 7560 | 0.10816 | 0.19122 |
| 39905 | 7980 | 0.14773 | 0.19662 |
| 42005 | 8400 | 0.10671 | 0.11651 |
| 44105 | 8820 | 0.15341 | 0.20757 |
| 46205 | 9240 | 0.1319 | 0.1206 |
| 48305 | 9660 | 0.11718 | 0.083143 |
| 50405 | 10080 | 0.13902 | 0.23384 |
| 52505 | 10500 | 0.11352 | 0.12553 |
| 54605 | 10920 | 0.10723 | 0.091971 |
| 56705 | 11340 | 0.10248 | 0.13486 |
| 58805 | 11760 | 0.12065 | 0.22925 |
| 60905 | 12180 | 0.11729 | 0.17571 |
| 63005 | 12600 | 0.13396 | 0.14312 |
| 65105 | 13020 | 0.13398 | 0.13532 |
| 67205 | 13440 | 0.12611 | 0.204 |
| 69305 | 13860 | 0.11859 | 0.11832 |
| 71405 | 14280 | 0.12054 | 0.1306 |
| 73505 | 14700 | 0.13737 | 0.075549 |
| 75605 | 15120 | 0.12654 | 0.1017 |
| 77705 | 15540 | 0.12008 | 0.11145 |
| 79805 | 15960 | 0.12468 | 0.079579 |
| 81905 | 16380 | 0.1183 | 0.20794 |
| 84005 | 16800 | 0.093268 | 0.20662 |
| 86105 | 17220 | 0.097812 | 0.28226 |
| 88205 | 17640 | 0.10625 | 0.11915 |
| 90305 | 18060 | 0.14052 | 0.078812 |
| 92405 | 18480 | 0.11964 | 0.20609 |
| 94505 | 18900 | 0.12041 | 0.17702 |
| 96605 | 19320 | 0.11546 | 0.17703 |
| 98705 | 19740 | 0.12246 | 0.11512 |
| 100805 | 20160 | 0.14673 | 0.13979 |
| 102905 | 20580 | 0.11369 | 0.079768 |
| 105005 | 21000 | 0.10892 | 0.15922 |
| 107105 | 21420 | 0.11823 | 0.11765 |
| 109205 | 21840 | 0.12135 | 0.1654 |
| 111305 | 22260 | 0.13959 | 0.092827 |
| 113405 | 22680 | 0.11785 | 0.19667 |
| 115505 | 23100 | 0.12651 | 0.22605 |
| 117605 | 23520 | 0.11454 | 0.17761 |
| 119705 | 23940 | 0.11283 | 0.16535 |
| 121805 | 24360 | 0.11708 | 0.13029 |
| 123905 | 24780 | 0.10405 | 0.29973 |
| 126005 | 25200 | 0.11832 | 0.14094 |
| 128105 | 25620 | 0.13652 | 0.2068 |
| 130205 | 26040 | 0.12015 | 0.13114 |
| 132305 | 26460 | 0.11486 | 0.077905 |
| 134405 | 26880 | 0.14823 | 0.15056 |
| 136505 | 27300 | 0.11848 | 0.1695 |
| 138605 | 27720 | 0.12182 | 0.22111 |
| 140705 | 28140 | 0.092887 | 0.096067 |
| 142805 | 28560 | 0.10039 | 0.15488 |
| 144905 | 28980 | 0.13318 | 0.10022 |
| 147005 | 29400 | 0.11934 | 0.23217 |
| 149105 | 29820 | 0.1256 | 0.11636 |
| 151205 | 30240 | 0.11192 | 0.12281 |
| 153305 | 30660 | 0.11509 | 0.10224 |
| 155405 | 31080 | 0.10682 | 0.13931 |
| 157505 | 31500 | 0.12321 | 0.2746 |
| 159605 | 31920 | 0.1228 | 0.13957 |
| 161705 | 32340 | 0.11021 | 0.10612 |
| 163805 | 32760 | 0.13067 | 0.1149 |
| 165905 | 33180 | 0.11251 | 0.078085 |
| 168005 | 33600 | 0.11181 | 0.12637 |
| 170105 | 34020 | 0.14723 | 0.15533 |
| 172205 | 34440 | 0.12718 | 0.12753 |
| 174305 | 34860 | 0.11303 | 0.26555 |
| 176405 | 35280 | 0.11867 | 0.1455 |
| 178505 | 35700 | 0.11089 | 0.21451 |
| 180605 | 36120 | 0.11594 | 0.14764 |
| 182705 | 36540 | 0.12391 | 0.11518 |
| 184805 | 36960 | 0.14575 | 0.13106 |
| 186905 | 37380 | 0.10433 | 0.16215 |
| 189005 | 37800 | 0.10645 | 0.16804 |
| 191105 | 38220 | 0.10468 | 0.087332 |
| 193205 | 38640 | 0.14512 | 0.1153 |
| 195305 | 39060 | 0.14403 | 0.16221 |
| 197405 | 39480 | 0.14428 | 0.14683 |
| 199505 | 39900 | 0.11893 | 0.10797 |
| 201605 | 40320 | 0.11505 | 0.21396 |
| 203705 | 40740 | 0.12056 | 0.11813 |
| 205805 | 41160 | 0.13279 | 0.14904 |
| 207905 | 41580 | 0.12433 | 0.10673 |

</details>
