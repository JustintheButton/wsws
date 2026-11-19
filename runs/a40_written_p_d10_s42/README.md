# a40_written_p_d10_s42

State: **completed**. Record made 2026-11-19 02:51:57 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_p_d10_s42

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | p_plain.md |
| reply file sha256 | bc12b55c6a0821b827cc6ad06d784dc8e01c30e2a06667f4d0074afe13afb6fd |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 115 / 461 / 1351 |
| written on top of | zero |
| largest written value | 56568 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.2301 (after 5 steps) |
| best score | 0.2301 (after 5 steps) |
| mean of the last 10 evaluations | 0.10927 |
| lowest of the last 10 evaluations | 0.099854 |
| last evaluation | 0.1002 (after 207905 steps) |
| score from training start positions, last evaluation | 0.17507 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 81.399 / 0.815 |
| validation loss, first / lowest / last | 83.22 / 0.81487 / 0.81577 |
| action error of the sampling diagnostic, last | 13171 |
| largest gradient norm | 2520.6 |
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
| started | 2026-11-18 11:20:26 UTC |
| ended | 2026-11-18 23:18:44 UTC |
| wall-clock time (hours) | 11.972 |
| of which training steps | 8.31 |
| of which rollouts | 2.1307 |
| of which validation | 0.42904 |
| of which sampling diagnostic | 0.95045 |
| of which checkpoints | 0.095818 |
| in no phase (start-up, pauses, restarts) | 0.055738 |
| steps per second while training | 7.0197 |
| seconds per rollout | 76.706 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_p_d10_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_p_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 79.897 83.699 80.198 82.204 80.996 78.167 78.614 80.352 79.587 80.622 |

## Overrides on the command line

```
- training.seed=42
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
- [p_plain.md](p_plain.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.2301 | 0.21761 |
| 2105 | 420 | 0.11931 | 0.093138 |
| 4205 | 840 | 0.09378 | 0.11499 |
| 6305 | 1260 | 0.1052 | 0.16036 |
| 8405 | 1680 | 0.11536 | 0.079503 |
| 10505 | 2100 | 0.10397 | 0.17306 |
| 12605 | 2520 | 0.11382 | 0.23159 |
| 14705 | 2940 | 0.11938 | 0.10522 |
| 16805 | 3360 | 0.10213 | 0.16095 |
| 18905 | 3780 | 0.12074 | 0.19778 |
| 21005 | 4200 | 0.10853 | 0.24077 |
| 23105 | 4620 | 0.10615 | 0.17302 |
| 25205 | 5040 | 0.11788 | 0.20487 |
| 27305 | 5460 | 0.12422 | 0.13106 |
| 29405 | 5880 | 0.108 | 0.15092 |
| 31505 | 6300 | 0.11831 | 0.26142 |
| 33605 | 6720 | 0.10572 | 0.19004 |
| 35705 | 7140 | 0.10161 | 0.17535 |
| 37805 | 7560 | 0.10422 | 0.14539 |
| 39905 | 7980 | 0.11216 | 0.16741 |
| 42005 | 8400 | 0.10505 | 0.07352 |
| 44105 | 8820 | 0.10941 | 0.12397 |
| 46205 | 9240 | 0.10116 | 0.15125 |
| 48305 | 9660 | 0.11685 | 0.20931 |
| 50405 | 10080 | 0.12323 | 0.17657 |
| 52505 | 10500 | 0.12347 | 0.12818 |
| 54605 | 10920 | 0.12962 | 0.14107 |
| 56705 | 11340 | 0.12188 | 0.24553 |
| 58805 | 11760 | 0.12981 | 0.15202 |
| 60905 | 12180 | 0.11649 | 0.14302 |
| 63005 | 12600 | 0.11712 | 0.1602 |
| 65105 | 13020 | 0.13533 | 0.15423 |
| 67205 | 13440 | 0.10929 | 0.11159 |
| 69305 | 13860 | 0.12659 | 0.12883 |
| 71405 | 14280 | 0.1204 | 0.12894 |
| 73505 | 14700 | 0.11838 | 0.12048 |
| 75605 | 15120 | 0.10013 | 0.21654 |
| 77705 | 15540 | 0.11515 | 0.13045 |
| 79805 | 15960 | 0.12212 | 0.12541 |
| 81905 | 16380 | 0.10532 | 0.14748 |
| 84005 | 16800 | 0.12977 | 0.18561 |
| 86105 | 17220 | 0.097082 | 0.13496 |
| 88205 | 17640 | 0.10295 | 0.13517 |
| 90305 | 18060 | 0.11687 | 0.15959 |
| 92405 | 18480 | 0.11563 | 0.20116 |
| 94505 | 18900 | 0.12859 | 0.18346 |
| 96605 | 19320 | 0.12641 | 0.22867 |
| 98705 | 19740 | 0.12104 | 0.097924 |
| 100805 | 20160 | 0.12038 | 0.11987 |
| 102905 | 20580 | 0.12633 | 0.11504 |
| 105005 | 21000 | 0.10599 | 0.087252 |
| 107105 | 21420 | 0.12472 | 0.16047 |
| 109205 | 21840 | 0.11604 | 0.11763 |
| 111305 | 22260 | 0.1246 | 0.1533 |
| 113405 | 22680 | 0.12622 | 0.14844 |
| 115505 | 23100 | 0.12484 | 0.091315 |
| 117605 | 23520 | 0.11729 | 0.15487 |
| 119705 | 23940 | 0.13409 | 0.14339 |
| 121805 | 24360 | 0.12697 | 0.14627 |
| 123905 | 24780 | 0.11757 | 0.17315 |
| 126005 | 25200 | 0.11637 | 0.1439 |
| 128105 | 25620 | 0.1192 | 0.092924 |
| 130205 | 26040 | 0.12602 | 0.15574 |
| 132305 | 26460 | 0.11342 | 0.080588 |
| 134405 | 26880 | 0.10767 | 0.099547 |
| 136505 | 27300 | 0.13477 | 0.12718 |
| 138605 | 27720 | 0.11218 | 0.09574 |
| 140705 | 28140 | 0.10972 | 0.23259 |
| 142805 | 28560 | 0.11989 | 0.17819 |
| 144905 | 28980 | 0.10976 | 0.16361 |
| 147005 | 29400 | 0.12025 | 0.18772 |
| 149105 | 29820 | 0.12705 | 0.10119 |
| 151205 | 30240 | 0.12758 | 0.15672 |
| 153305 | 30660 | 0.14417 | 0.17205 |
| 155405 | 31080 | 0.1066 | 0.15691 |
| 157505 | 31500 | 0.12775 | 0.17901 |
| 159605 | 31920 | 0.12487 | 0.23665 |
| 161705 | 32340 | 0.14162 | 0.16787 |
| 163805 | 32760 | 0.13619 | 0.1951 |
| 165905 | 33180 | 0.11692 | 0.27498 |
| 168005 | 33600 | 0.1105 | 0.17203 |
| 170105 | 34020 | 0.11347 | 0.15798 |
| 172205 | 34440 | 0.14864 | 0.17525 |
| 174305 | 34860 | 0.13347 | 0.15592 |
| 176405 | 35280 | 0.13253 | 0.23479 |
| 178505 | 35700 | 0.106 | 0.19786 |
| 180605 | 36120 | 0.098122 | 0.16441 |
| 182705 | 36540 | 0.12039 | 0.1542 |
| 184805 | 36960 | 0.13188 | 0.19257 |
| 186905 | 37380 | 0.10878 | 0.26413 |
| 189005 | 37800 | 0.10996 | 0.10632 |
| 191105 | 38220 | 0.11454 | 0.12226 |
| 193205 | 38640 | 0.099854 | 0.17061 |
| 195305 | 39060 | 0.10912 | 0.093408 |
| 197405 | 39480 | 0.10369 | 0.13004 |
| 199505 | 39900 | 0.11272 | 0.18658 |
| 201605 | 40320 | 0.12381 | 0.14783 |
| 203705 | 40740 | 0.10046 | 0.14504 |
| 205805 | 41160 | 0.11834 | 0.16167 |
| 207905 | 41580 | 0.1002 | 0.17507 |

</details>
