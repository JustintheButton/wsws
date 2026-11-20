# a40_w_written_p_d30_s42

State: **completed**. Record made 2026-11-20 19:05:39 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_p_d30_s42

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 30 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | p_d30_s42.md |
| reply file sha256 | d04211aa55668f470113140fb399187ad67c30231e72eeeb1917f020c1af3d5a |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 181 / 343 / 722 |
| written on top of | zero |
| largest written value | 10690 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.23224 (after 14 steps) |
| best score | 0.23224 (after 14 steps) |
| mean of the last 10 evaluations | 0.10685 |
| lowest of the last 10 evaluations | 0.087739 |
| last evaluation | 0.11455 (after 207914 steps) |
| score from training start positions, last evaluation | 0.14447 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 80.447 / 0.8098 |
| validation loss, first / lowest / last | 80.516 / 0.80895 / 0.8108 |
| action error of the sampling diagnostic, last | 13098 |
| largest gradient norm | 10713 |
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
| started | 2026-11-19 09:37:58 UTC |
| ended | 2026-11-20 16:27:39 UTC |
| wall-clock time (hours) | 30.828 |
| of which training steps | 20.396 |
| of which rollouts | 7.0554 |
| of which validation | 0.96125 |
| of which sampling diagnostic | 2.2569 |
| of which checkpoints | 0.13247 |
| in no phase (start-up, pauses, restarts) | 0.026328 |
| steps per second while training | 2.8601 |
| seconds per rollout | 253.99 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d30_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d30_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
| training demonstrations (max_train_episodes) | 30 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 15000 |
| batch size | 256 |
| evaluation every (epochs) | 150 |
| checkpoint every (epochs) | 150 |
| keep the last checkpoint | yes |
| validation every (epochs) | 30 |
| sampling diagnostic every (epochs) | 15 |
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
| validation every | 420 steps (30 epochs of 14 steps) |
| validation passes (spacings that differ) | 500 / 0 |
| evaluation every | 2100 steps (150 epochs of 14 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (15 epochs of 14 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 80.478 81.704 80.885 82.878 77.993 83.593 79.387 76.881 76.791 85.641 |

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
- task.dataset.max_train_episodes=30
- training.num_epochs=15000
- training.rollout_every=150
- training.checkpoint_every=150
- training.val_every=30
- training.sample_every=15
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [p_d30_s42.md](p_d30_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.23224 | 0.26165 |
| 2114 | 150 | 0.11971 | 0.1678 |
| 4214 | 300 | 0.098033 | 0.12417 |
| 6314 | 450 | 0.12452 | 0.094581 |
| 8414 | 600 | 0.099989 | 0.1413 |
| 10514 | 750 | 0.10521 | 0.22815 |
| 12614 | 900 | 0.096141 | 0.19089 |
| 14714 | 1050 | 0.099615 | 0.13641 |
| 16814 | 1200 | 0.10997 | 0.14625 |
| 18914 | 1350 | 0.12464 | 0.12789 |
| 21014 | 1500 | 0.12426 | 0.13683 |
| 23114 | 1650 | 0.11752 | 0.2154 |
| 25214 | 1800 | 0.10485 | 0.21691 |
| 27314 | 1950 | 0.099737 | 0.20058 |
| 29414 | 2100 | 0.10649 | 0.14639 |
| 31514 | 2250 | 0.093509 | 0.069144 |
| 33614 | 2400 | 0.10165 | 0.15126 |
| 35714 | 2550 | 0.1428 | 0.14459 |
| 37814 | 2700 | 0.12646 | 0.087267 |
| 39914 | 2850 | 0.10376 | 0.14331 |
| 42014 | 3000 | 0.1015 | 0.14504 |
| 44114 | 3150 | 0.11864 | 0.24387 |
| 46214 | 3300 | 0.10355 | 0.19826 |
| 48314 | 3450 | 0.11134 | 0.081544 |
| 50414 | 3600 | 0.099495 | 0.19523 |
| 52514 | 3750 | 0.11755 | 0.19487 |
| 54614 | 3900 | 0.11296 | 0.20468 |
| 56714 | 4050 | 0.12804 | 0.23284 |
| 58814 | 4200 | 0.12 | 0.13606 |
| 60914 | 4350 | 0.11074 | 0.16079 |
| 63014 | 4500 | 0.097423 | 0.15203 |
| 65114 | 4650 | 0.11709 | 0.20906 |
| 67214 | 4800 | 0.12265 | 0.12672 |
| 69314 | 4950 | 0.11537 | 0.12428 |
| 71414 | 5100 | 0.10826 | 0.15632 |
| 73514 | 5250 | 0.10919 | 0.11585 |
| 75614 | 5400 | 0.10303 | 0.10556 |
| 77714 | 5550 | 0.10778 | 0.16644 |
| 79814 | 5700 | 0.1131 | 0.1264 |
| 81914 | 5850 | 0.12797 | 0.16715 |
| 84014 | 6000 | 0.10577 | 0.18554 |
| 86114 | 6150 | 0.14269 | 0.090516 |
| 88214 | 6300 | 0.1101 | 0.21132 |
| 90314 | 6450 | 0.11311 | 0.12093 |
| 92414 | 6600 | 0.11556 | 0.092436 |
| 94514 | 6750 | 0.11549 | 0.15334 |
| 96614 | 6900 | 0.11211 | 0.151 |
| 98714 | 7050 | 0.12775 | 0.1583 |
| 100814 | 7200 | 0.11121 | 0.13091 |
| 102914 | 7350 | 0.097806 | 0.15912 |
| 105014 | 7500 | 0.12317 | 0.10964 |
| 107114 | 7650 | 0.10408 | 0.12931 |
| 109214 | 7800 | 0.11231 | 0.1392 |
| 111314 | 7950 | 0.10986 | 0.13141 |
| 113414 | 8100 | 0.092403 | 0.13484 |
| 115514 | 8250 | 0.094263 | 0.16025 |
| 117614 | 8400 | 0.10044 | 0.16401 |
| 119714 | 8550 | 0.097051 | 0.18705 |
| 121814 | 8700 | 0.10605 | 0.15037 |
| 123914 | 8850 | 0.10101 | 0.123 |
| 126014 | 9000 | 0.11692 | 0.15727 |
| 128114 | 9150 | 0.12537 | 0.2139 |
| 130214 | 9300 | 0.12257 | 0.083537 |
| 132314 | 9450 | 0.10749 | 0.096043 |
| 134414 | 9600 | 0.11221 | 0.1231 |
| 136514 | 9750 | 0.10646 | 0.1096 |
| 138614 | 9900 | 0.10762 | 0.1097 |
| 140714 | 10050 | 0.10002 | 0.11743 |
| 142814 | 10200 | 0.13404 | 0.14475 |
| 144914 | 10350 | 0.11851 | 0.14981 |
| 147014 | 10500 | 0.11732 | 0.15575 |
| 149114 | 10650 | 0.1058 | 0.14242 |
| 151214 | 10800 | 0.12829 | 0.22953 |
| 153314 | 10950 | 0.12645 | 0.14784 |
| 155414 | 11100 | 0.11281 | 0.15429 |
| 157514 | 11250 | 0.092476 | 0.13394 |
| 159614 | 11400 | 0.12363 | 0.14198 |
| 161714 | 11550 | 0.096408 | 0.199 |
| 163814 | 11700 | 0.10233 | 0.15475 |
| 165914 | 11850 | 0.10807 | 0.12749 |
| 168014 | 12000 | 0.095627 | 0.14628 |
| 170114 | 12150 | 0.11215 | 0.157 |
| 172214 | 12300 | 0.10821 | 0.11891 |
| 174314 | 12450 | 0.097251 | 0.14017 |
| 176414 | 12600 | 0.10346 | 0.18879 |
| 178514 | 12750 | 0.093748 | 0.12932 |
| 180614 | 12900 | 0.13026 | 0.16327 |
| 182714 | 13050 | 0.098874 | 0.138 |
| 184814 | 13200 | 0.091206 | 0.15973 |
| 186914 | 13350 | 0.10986 | 0.14789 |
| 189014 | 13500 | 0.11461 | 0.13253 |
| 191114 | 13650 | 0.10383 | 0.20367 |
| 193214 | 13800 | 0.10061 | 0.16964 |
| 195314 | 13950 | 0.09554 | 0.13969 |
| 197414 | 14100 | 0.10294 | 0.13813 |
| 199514 | 14250 | 0.10808 | 0.11968 |
| 201614 | 14400 | 0.11713 | 0.13498 |
| 203714 | 14550 | 0.087739 | 0.14851 |
| 205814 | 14700 | 0.12347 | 0.13264 |
| 207914 | 14850 | 0.11455 | 0.14447 |

</details>
