# a40_w_written_d_d10_s42

State: **completed**. Record made 2026-11-20 04:38:56 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_d_d10_s42

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | d_d10_s42.md |
| reply file sha256 | 66b0a4aa387a08e77df65020045a8b968b25261e04fa587a8ac3e0aba21eed7f |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 272 / 360 / 160544 |
| written on top of | random_init |
| largest written value | 3 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.18677 (after 5 steps) |
| best score | 0.51382 (after 10505 steps) |
| mean of the last 10 evaluations | 0.3083 |
| lowest of the last 10 evaluations | 0.29184 |
| last evaluation | 0.30615 (after 207905 steps) |
| score from training start positions, last evaluation | 0.39753 |
| first reached 0.5 | 10505 steps (= epoch 250.12 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.20053 / 9.6449e-06 |
| validation loss, first / lowest / last | 0.20072 / 0.027096 / 0.13173 |
| action error of the sampling diagnostic, last | 0.012314 |
| largest gradient norm | 1.7667 |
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
| started | 2026-11-18 23:16:13 UTC |
| ended | 2026-11-19 11:05:37 UTC |
| wall-clock time (hours) | 11.823 |
| of which training steps | 8.0955 |
| of which rollouts | 2.2192 |
| of which validation | 0.42807 |
| of which sampling diagnostic | 0.93031 |
| of which checkpoints | 0.095198 |
| in no phase (start-up, pauses, restarts) | 0.054966 |
| steps per second while training | 7.2056 |
| seconds per rollout | 79.892 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_d_d10_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_d_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.19528 0.18978 0.20828 0.20926 0.20005 0.19582 0.19789 0.20524 0.19303 0.19607 |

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
- [d_d10_s42.md](d_d10_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.18677 | 0.17133 |
| 2105 | 420 | 0.39534 | 0.32877 |
| 4205 | 840 | 0.40259 | 0.29385 |
| 6305 | 1260 | 0.47674 | 0.35753 |
| 8405 | 1680 | 0.47821 | 0.32849 |
| 10505 | 2100 | 0.51382 | 0.29113 |
| 12605 | 2520 | 0.45821 | 0.29988 |
| 14705 | 2940 | 0.42989 | 0.30549 |
| 16805 | 3360 | 0.40428 | 0.32015 |
| 18905 | 3780 | 0.4534 | 0.30971 |
| 21005 | 4200 | 0.47146 | 0.33263 |
| 23105 | 4620 | 0.41335 | 0.31802 |
| 25205 | 5040 | 0.47928 | 0.41117 |
| 27305 | 5460 | 0.4116 | 0.38739 |
| 29405 | 5880 | 0.47766 | 0.41539 |
| 31505 | 6300 | 0.48281 | 0.42179 |
| 33605 | 6720 | 0.41239 | 0.41905 |
| 35705 | 7140 | 0.41648 | 0.41537 |
| 37805 | 7560 | 0.38337 | 0.41571 |
| 39905 | 7980 | 0.41369 | 0.42098 |
| 42005 | 8400 | 0.42085 | 0.41599 |
| 44105 | 8820 | 0.42591 | 0.41385 |
| 46205 | 9240 | 0.37856 | 0.41036 |
| 48305 | 9660 | 0.42112 | 0.38633 |
| 50405 | 10080 | 0.37481 | 0.40762 |
| 52505 | 10500 | 0.38971 | 0.38176 |
| 54605 | 10920 | 0.38581 | 0.4022 |
| 56705 | 11340 | 0.38749 | 0.40238 |
| 58805 | 11760 | 0.41125 | 0.39962 |
| 60905 | 12180 | 0.38215 | 0.37572 |
| 63005 | 12600 | 0.39668 | 0.41601 |
| 65105 | 13020 | 0.38946 | 0.38434 |
| 67205 | 13440 | 0.3855 | 0.40403 |
| 69305 | 13860 | 0.37359 | 0.40296 |
| 71405 | 14280 | 0.35306 | 0.38547 |
| 73505 | 14700 | 0.36781 | 0.4139 |
| 75605 | 15120 | 0.36992 | 0.38737 |
| 77705 | 15540 | 0.39446 | 0.41305 |
| 79805 | 15960 | 0.38211 | 0.40578 |
| 81905 | 16380 | 0.36707 | 0.40146 |
| 84005 | 16800 | 0.35859 | 0.41575 |
| 86105 | 17220 | 0.35678 | 0.37412 |
| 88205 | 17640 | 0.36847 | 0.37177 |
| 90305 | 18060 | 0.37389 | 0.40513 |
| 92405 | 18480 | 0.34156 | 0.3931 |
| 94505 | 18900 | 0.33414 | 0.35789 |
| 96605 | 19320 | 0.36175 | 0.3714 |
| 98705 | 19740 | 0.34484 | 0.41071 |
| 100805 | 20160 | 0.34628 | 0.41136 |
| 102905 | 20580 | 0.34133 | 0.41165 |
| 105005 | 21000 | 0.36434 | 0.37553 |
| 107105 | 21420 | 0.37844 | 0.41212 |
| 109205 | 21840 | 0.37145 | 0.41166 |
| 111305 | 22260 | 0.35053 | 0.35713 |
| 113405 | 22680 | 0.3545 | 0.41371 |
| 115505 | 23100 | 0.33954 | 0.40812 |
| 117605 | 23520 | 0.3628 | 0.34804 |
| 119705 | 23940 | 0.3436 | 0.36112 |
| 121805 | 24360 | 0.35928 | 0.39762 |
| 123905 | 24780 | 0.32782 | 0.35298 |
| 126005 | 25200 | 0.35256 | 0.4133 |
| 128105 | 25620 | 0.34207 | 0.38776 |
| 130205 | 26040 | 0.34267 | 0.35697 |
| 132305 | 26460 | 0.32939 | 0.38076 |
| 134405 | 26880 | 0.34186 | 0.39907 |
| 136505 | 27300 | 0.34747 | 0.37739 |
| 138605 | 27720 | 0.34016 | 0.37935 |
| 140705 | 28140 | 0.3325 | 0.41457 |
| 142805 | 28560 | 0.32901 | 0.35306 |
| 144905 | 28980 | 0.33071 | 0.38325 |
| 147005 | 29400 | 0.31831 | 0.35435 |
| 149105 | 29820 | 0.33974 | 0.35178 |
| 151205 | 30240 | 0.32533 | 0.37945 |
| 153305 | 30660 | 0.32534 | 0.39204 |
| 155405 | 31080 | 0.32524 | 0.35237 |
| 157505 | 31500 | 0.31268 | 0.38221 |
| 159605 | 31920 | 0.32361 | 0.40744 |
| 161705 | 32340 | 0.32474 | 0.35176 |
| 163805 | 32760 | 0.32248 | 0.40946 |
| 165905 | 33180 | 0.30647 | 0.38382 |
| 168005 | 33600 | 0.32351 | 0.41293 |
| 170105 | 34020 | 0.32451 | 0.41166 |
| 172205 | 34440 | 0.3233 | 0.4111 |
| 174305 | 34860 | 0.32204 | 0.41168 |
| 176405 | 35280 | 0.3165 | 0.37444 |
| 178505 | 35700 | 0.32647 | 0.37531 |
| 180605 | 36120 | 0.32211 | 0.38989 |
| 182705 | 36540 | 0.32373 | 0.40967 |
| 184805 | 36960 | 0.32663 | 0.39737 |
| 186905 | 37380 | 0.32335 | 0.40963 |
| 189005 | 37800 | 0.30305 | 0.41122 |
| 191105 | 38220 | 0.30464 | 0.40232 |
| 193205 | 38640 | 0.31785 | 0.40723 |
| 195305 | 39060 | 0.32392 | 0.41154 |
| 197405 | 39480 | 0.32457 | 0.36475 |
| 199505 | 39900 | 0.29934 | 0.40294 |
| 201605 | 40320 | 0.30943 | 0.40369 |
| 203705 | 40740 | 0.29184 | 0.38307 |
| 205805 | 41160 | 0.3022 | 0.40511 |
| 207905 | 41580 | 0.30615 | 0.39753 |

</details>
