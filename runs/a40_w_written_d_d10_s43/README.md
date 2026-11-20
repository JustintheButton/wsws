# a40_w_written_d_d10_s43

State: **completed**. Record made 2026-11-20 04:39:05 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_d_d10_s43

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 10 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | d_d10_s43.md |
| reply file sha256 | 1660854825497e2d048441c388a12524ab501827b7de2ba9c28c36548c6d69a9 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 324 / 324 / 201812 |
| written on top of | random_init |
| largest written value | 6 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.096501 (after 5 steps) |
| best score | 0.41799 (after 10505 steps) |
| mean of the last 10 evaluations | 0.33128 |
| lowest of the last 10 evaluations | 0.318 |
| last evaluation | 0.3336 (after 207905 steps) |
| score from training start positions, last evaluation | 0.256 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.22906 / 9.732e-06 |
| validation loss, first / lowest / last | 0.25222 / 0.038128 / 0.17913 |
| action error of the sampling diagnostic, last | 0.012097 |
| largest gradient norm | 10.618 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 1 of 2, not under MPS) |
| note | 3 training runs at once on GPU 1, 6 CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-18 23:19:44 UTC |
| ended | 2026-11-19 11:11:00 UTC |
| wall-clock time (hours) | 11.855 |
| of which training steps | 8.1629 |
| of which rollouts | 2.182 |
| of which validation | 0.42469 |
| of which sampling diagnostic | 0.9329 |
| of which checkpoints | 0.098124 |
| in no phase (start-up, pauses, restarts) | 0.053901 |
| steps per second while training | 7.1461 |
| seconds per rollout | 78.551 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_d_d10_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_d_d10_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.21136 0.2198 0.24273 0.23893 0.23249 0.24403 0.22962 0.27485 0.26405 0.25357 |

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
- [d_d10_s43.md](d_d10_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.096501 | 0.14855 |
| 2105 | 420 | 0.30909 | 0.27353 |
| 4205 | 840 | 0.39012 | 0.24603 |
| 6305 | 1260 | 0.37383 | 0.25539 |
| 8405 | 1680 | 0.39997 | 0.2433 |
| 10505 | 2100 | 0.41799 | 0.25387 |
| 12605 | 2520 | 0.39977 | 0.2592 |
| 14705 | 2940 | 0.35479 | 0.2543 |
| 16805 | 3360 | 0.37813 | 0.2526 |
| 18905 | 3780 | 0.35706 | 0.2537 |
| 21005 | 4200 | 0.38854 | 0.25167 |
| 23105 | 4620 | 0.39361 | 0.34419 |
| 25205 | 5040 | 0.36989 | 0.25427 |
| 27305 | 5460 | 0.35954 | 0.24897 |
| 29405 | 5880 | 0.39865 | 0.25344 |
| 31505 | 6300 | 0.38645 | 0.25284 |
| 33605 | 6720 | 0.34197 | 0.25147 |
| 35705 | 7140 | 0.35307 | 0.25198 |
| 37805 | 7560 | 0.3343 | 0.25746 |
| 39905 | 7980 | 0.3795 | 0.25798 |
| 42005 | 8400 | 0.31659 | 0.25834 |
| 44105 | 8820 | 0.33601 | 0.3555 |
| 46205 | 9240 | 0.35764 | 0.25542 |
| 48305 | 9660 | 0.34849 | 0.25754 |
| 50405 | 10080 | 0.36741 | 0.25163 |
| 52505 | 10500 | 0.31085 | 0.25398 |
| 54605 | 10920 | 0.36925 | 0.25776 |
| 56705 | 11340 | 0.34085 | 0.25486 |
| 58805 | 11760 | 0.36269 | 0.25627 |
| 60905 | 12180 | 0.3644 | 0.24881 |
| 63005 | 12600 | 0.35936 | 0.2489 |
| 65105 | 13020 | 0.3803 | 0.25249 |
| 67205 | 13440 | 0.351 | 0.25216 |
| 69305 | 13860 | 0.39259 | 0.23914 |
| 71405 | 14280 | 0.39346 | 0.25695 |
| 73505 | 14700 | 0.36904 | 0.25985 |
| 75605 | 15120 | 0.39046 | 0.25852 |
| 77705 | 15540 | 0.37463 | 0.25825 |
| 79805 | 15960 | 0.35958 | 0.25752 |
| 81905 | 16380 | 0.36897 | 0.25437 |
| 84005 | 16800 | 0.39318 | 0.25078 |
| 86105 | 17220 | 0.38042 | 0.24394 |
| 88205 | 17640 | 0.38252 | 0.25858 |
| 90305 | 18060 | 0.36601 | 0.24237 |
| 92405 | 18480 | 0.36359 | 0.25818 |
| 94505 | 18900 | 0.36116 | 0.24462 |
| 96605 | 19320 | 0.39156 | 0.25788 |
| 98705 | 19740 | 0.37291 | 0.24911 |
| 100805 | 20160 | 0.37323 | 0.25719 |
| 102905 | 20580 | 0.37279 | 0.2576 |
| 105005 | 21000 | 0.37409 | 0.25626 |
| 107105 | 21420 | 0.35839 | 0.25502 |
| 109205 | 21840 | 0.3664 | 0.25002 |
| 111305 | 22260 | 0.34506 | 0.25661 |
| 113405 | 22680 | 0.33628 | 0.23685 |
| 115505 | 23100 | 0.36114 | 0.2581 |
| 117605 | 23520 | 0.33746 | 0.2564 |
| 119705 | 23940 | 0.33248 | 0.25662 |
| 121805 | 24360 | 0.32299 | 0.25701 |
| 123905 | 24780 | 0.34868 | 0.254 |
| 126005 | 25200 | 0.35705 | 0.25627 |
| 128105 | 25620 | 0.34942 | 0.25637 |
| 130205 | 26040 | 0.343 | 0.25696 |
| 132305 | 26460 | 0.35247 | 0.25157 |
| 134405 | 26880 | 0.34709 | 0.25402 |
| 136505 | 27300 | 0.33923 | 0.25677 |
| 138605 | 27720 | 0.32832 | 0.25079 |
| 140705 | 28140 | 0.36113 | 0.24589 |
| 142805 | 28560 | 0.35568 | 0.25579 |
| 144905 | 28980 | 0.34068 | 0.25128 |
| 147005 | 29400 | 0.33535 | 0.25406 |
| 149105 | 29820 | 0.33774 | 0.24897 |
| 151205 | 30240 | 0.33759 | 0.24843 |
| 153305 | 30660 | 0.35638 | 0.25195 |
| 155405 | 31080 | 0.34628 | 0.25432 |
| 157505 | 31500 | 0.3399 | 0.25445 |
| 159605 | 31920 | 0.32979 | 0.2564 |
| 161705 | 32340 | 0.34608 | 0.24785 |
| 163805 | 32760 | 0.33543 | 0.25741 |
| 165905 | 33180 | 0.33742 | 0.25747 |
| 168005 | 33600 | 0.33016 | 0.25359 |
| 170105 | 34020 | 0.33128 | 0.2517 |
| 172205 | 34440 | 0.32079 | 0.25296 |
| 174305 | 34860 | 0.359 | 0.25574 |
| 176405 | 35280 | 0.34678 | 0.2567 |
| 178505 | 35700 | 0.32136 | 0.24859 |
| 180605 | 36120 | 0.33652 | 0.25599 |
| 182705 | 36540 | 0.34767 | 0.25635 |
| 184805 | 36960 | 0.33178 | 0.25587 |
| 186905 | 37380 | 0.33217 | 0.25578 |
| 189005 | 37800 | 0.32575 | 0.25587 |
| 191105 | 38220 | 0.3323 | 0.2551 |
| 193205 | 38640 | 0.3301 | 0.25478 |
| 195305 | 39060 | 0.33128 | 0.253 |
| 197405 | 39480 | 0.318 | 0.25184 |
| 199505 | 39900 | 0.32628 | 0.25473 |
| 201605 | 40320 | 0.34358 | 0.24537 |
| 203705 | 40740 | 0.32699 | 0.24777 |
| 205805 | 41160 | 0.34496 | 0.25475 |
| 207905 | 41580 | 0.3336 | 0.256 |

</details>
