# a40_w_written_p_d10_s44

State: **completed**. Record made 2026-11-20 19:05:36 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_p_d10_s44

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 10 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | p_d10_s44.md |
| reply file sha256 | 95a8f1885b4190e87e6ddd3132d878bb2aa8972cdb01c7c404ce7374fe53eadf |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 77 / 92 / 1155 |
| written on top of | zero |
| largest written value | 8000 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.35077 (after 5 steps) |
| best score | 0.35077 (after 5 steps) |
| mean of the last 10 evaluations | 0.12198 |
| lowest of the last 10 evaluations | 0.10817 |
| last evaluation | 0.13049 (after 207905 steps) |
| score from training start positions, last evaluation | 0.17099 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 80.538 / 0.81416 |
| validation loss, first / lowest / last | 83.138 / 0.81267 / 0.81401 |
| action error of the sampling diagnostic, last | 11879 |
| largest gradient norm | 1721.7 |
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
| ended | 2026-11-20 16:23:14 UTC |
| wall-clock time (hours) | 31.036 |
| of which training steps | 19.977 |
| of which rollouts | 7.5735 |
| of which validation | 1.0548 |
| of which sampling diagnostic | 2.2291 |
| of which checkpoints | 0.12685 |
| in no phase (start-up, pauses, restarts) | 0.074634 |
| steps per second while training | 2.92 |
| seconds per rollout | 272.64 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d10_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d10_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 76.155 78.269 81.896 85.436 80.936 79.846 78.265 84.392 82.775 81.283 |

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
- [p_d10_s44.md](p_d10_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.35077 | 0.39129 |
| 2105 | 420 | 0.10571 | 0.13714 |
| 4205 | 840 | 0.12783 | 0.21432 |
| 6305 | 1260 | 0.12383 | 0.12994 |
| 8405 | 1680 | 0.12143 | 0.081969 |
| 10505 | 2100 | 0.11245 | 0.20479 |
| 12605 | 2520 | 0.12462 | 0.09097 |
| 14705 | 2940 | 0.11535 | 0.23581 |
| 16805 | 3360 | 0.14098 | 0.11884 |
| 18905 | 3780 | 0.12267 | 0.22351 |
| 21005 | 4200 | 0.12569 | 0.12611 |
| 23105 | 4620 | 0.10643 | 0.13843 |
| 25205 | 5040 | 0.10325 | 0.13731 |
| 27305 | 5460 | 0.11715 | 0.15864 |
| 29405 | 5880 | 0.14356 | 0.10722 |
| 31505 | 6300 | 0.12676 | 0.1534 |
| 33605 | 6720 | 0.14108 | 0.17524 |
| 35705 | 7140 | 0.10202 | 0.11752 |
| 37805 | 7560 | 0.11595 | 0.15401 |
| 39905 | 7980 | 0.10976 | 0.18088 |
| 42005 | 8400 | 0.11334 | 0.16345 |
| 44105 | 8820 | 0.12198 | 0.14061 |
| 46205 | 9240 | 0.10946 | 0.10862 |
| 48305 | 9660 | 0.10478 | 0.19578 |
| 50405 | 10080 | 0.10359 | 0.12026 |
| 52505 | 10500 | 0.13032 | 0.12464 |
| 54605 | 10920 | 0.11203 | 0.11632 |
| 56705 | 11340 | 0.10071 | 0.14458 |
| 58805 | 11760 | 0.12285 | 0.20789 |
| 60905 | 12180 | 0.1166 | 0.077782 |
| 63005 | 12600 | 0.10841 | 0.1581 |
| 65105 | 13020 | 0.14305 | 0.12913 |
| 67205 | 13440 | 0.13196 | 0.13843 |
| 69305 | 13860 | 0.12381 | 0.18188 |
| 71405 | 14280 | 0.11114 | 0.21925 |
| 73505 | 14700 | 0.10176 | 0.18798 |
| 75605 | 15120 | 0.11923 | 0.14232 |
| 77705 | 15540 | 0.12155 | 0.16913 |
| 79805 | 15960 | 0.13947 | 0.13046 |
| 81905 | 16380 | 0.11028 | 0.12305 |
| 84005 | 16800 | 0.13469 | 0.12652 |
| 86105 | 17220 | 0.12457 | 0.13118 |
| 88205 | 17640 | 0.11368 | 0.17877 |
| 90305 | 18060 | 0.12533 | 0.17169 |
| 92405 | 18480 | 0.11827 | 0.14202 |
| 94505 | 18900 | 0.094202 | 0.1378 |
| 96605 | 19320 | 0.10899 | 0.076139 |
| 98705 | 19740 | 0.12136 | 0.20033 |
| 100805 | 20160 | 0.13888 | 0.13909 |
| 102905 | 20580 | 0.10515 | 0.13464 |
| 105005 | 21000 | 0.12737 | 0.1391 |
| 107105 | 21420 | 0.12379 | 0.21454 |
| 109205 | 21840 | 0.14164 | 0.14516 |
| 111305 | 22260 | 0.1193 | 0.15523 |
| 113405 | 22680 | 0.14011 | 0.18578 |
| 115505 | 23100 | 0.11773 | 0.16591 |
| 117605 | 23520 | 0.11883 | 0.22828 |
| 119705 | 23940 | 0.11848 | 0.1484 |
| 121805 | 24360 | 0.12232 | 0.11661 |
| 123905 | 24780 | 0.12989 | 0.13309 |
| 126005 | 25200 | 0.1097 | 0.11258 |
| 128105 | 25620 | 0.10604 | 0.16397 |
| 130205 | 26040 | 0.12967 | 0.15296 |
| 132305 | 26460 | 0.11274 | 0.14636 |
| 134405 | 26880 | 0.12404 | 0.13481 |
| 136505 | 27300 | 0.1291 | 0.24679 |
| 138605 | 27720 | 0.12476 | 0.11164 |
| 140705 | 28140 | 0.11202 | 0.12509 |
| 142805 | 28560 | 0.12116 | 0.13935 |
| 144905 | 28980 | 0.12884 | 0.13478 |
| 147005 | 29400 | 0.1168 | 0.13718 |
| 149105 | 29820 | 0.11005 | 0.16572 |
| 151205 | 30240 | 0.10597 | 0.13021 |
| 153305 | 30660 | 0.12282 | 0.22965 |
| 155405 | 31080 | 0.11339 | 0.18021 |
| 157505 | 31500 | 0.1232 | 0.1771 |
| 159605 | 31920 | 0.13809 | 0.14595 |
| 161705 | 32340 | 0.10199 | 0.16648 |
| 163805 | 32760 | 0.10454 | 0.15464 |
| 165905 | 33180 | 0.1103 | 0.13149 |
| 168005 | 33600 | 0.13376 | 0.13584 |
| 170105 | 34020 | 0.12219 | 0.20689 |
| 172205 | 34440 | 0.12009 | 0.16637 |
| 174305 | 34860 | 0.12186 | 0.12752 |
| 176405 | 35280 | 0.10739 | 0.077359 |
| 178505 | 35700 | 0.10119 | 0.23694 |
| 180605 | 36120 | 0.11742 | 0.13921 |
| 182705 | 36540 | 0.11985 | 0.14903 |
| 184805 | 36960 | 0.12701 | 0.14054 |
| 186905 | 37380 | 0.11775 | 0.16371 |
| 189005 | 37800 | 0.11111 | 0.12928 |
| 191105 | 38220 | 0.10817 | 0.081524 |
| 193205 | 38640 | 0.12238 | 0.1795 |
| 195305 | 39060 | 0.12071 | 0.10151 |
| 197405 | 39480 | 0.11216 | 0.10564 |
| 199505 | 39900 | 0.12359 | 0.11563 |
| 201605 | 40320 | 0.14548 | 0.12085 |
| 203705 | 40740 | 0.12587 | 0.14293 |
| 205805 | 41160 | 0.11985 | 0.16593 |
| 207905 | 41580 | 0.13049 | 0.17099 |

</details>
