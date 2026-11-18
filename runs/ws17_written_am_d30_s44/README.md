# ws17_written_am_d30_s44

State: **completed**. Record made 2026-11-18 21:10:04 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_am_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | a_all_d30.md |
| reply file sha256 | 572cf74b640e48409c2e9f3da39e4e107538274364b8f20a53b7980c773fbc15 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1118 / 2077 / 2270390 |
| written on top of | random_init |
| largest written value | 1022.6 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1283 (after 14 steps) |
| best score | 0.67082 (after 10514 steps) |
| mean of the last 10 evaluations | 0.54391 |
| lowest of the last 10 evaluations | 0.525 |
| last evaluation | 0.54994 (after 207914 steps) |
| score from training start positions, last evaluation | 0.5211 |
| first reached 0.5 | 4214 steps (= epoch 100.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.063292 / 5.8453e-05 |
| validation loss, first / lowest / last | 0.076868 / 0.012796 / 0.12849 |
| action error of the sampling diagnostic, last | 0.73218 |
| largest gradient norm | 1802.7 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | ws17 RTX A5000 |
| host name | iris-ws-17.stanford.edu |
| GPU | NVIDIA RTX A5000 24 GB (shared with another user's job) |
| note | none |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-18 12:24:15 UTC |
| ended | 2026-11-18 19:47:22 UTC |
| wall-clock time (hours) | 7.3852 |
| of which training steps | 4.9691 |
| of which rollouts | 1.58 |
| of which validation | 0.23962 |
| of which sampling diagnostic | 0.55698 |
| of which checkpoints | 0.03372 |
| in no phase (start-up, pauses, restarts) | 0.0058482 |
| steps per second while training | 11.739 |
| seconds per rollout | 56.879 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_am_d30_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_am_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.060284 0.061478 0.058023 0.053057 0.067738 0.06468 0.052181 0.052076 0.071564 0.057138 |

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
- [a_all_d30.md](a_all_d30.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.1283 | 0.2606 |
| 2114 | 150 | 0.43473 | 0.46191 |
| 4214 | 300 | 0.63513 | 0.71513 |
| 6314 | 450 | 0.6604 | 0.62435 |
| 8414 | 600 | 0.62051 | 0.45382 |
| 10514 | 750 | 0.67082 | 0.60383 |
| 12614 | 900 | 0.65947 | 0.78008 |
| 14714 | 1050 | 0.61707 | 0.78899 |
| 16814 | 1200 | 0.63652 | 0.78306 |
| 18914 | 1350 | 0.57837 | 0.78572 |
| 21014 | 1500 | 0.6164 | 0.70747 |
| 23114 | 1650 | 0.54562 | 0.78559 |
| 25214 | 1800 | 0.62483 | 0.84086 |
| 27314 | 1950 | 0.64046 | 0.77892 |
| 29414 | 2100 | 0.60165 | 0.67784 |
| 31514 | 2250 | 0.5856 | 0.78229 |
| 33614 | 2400 | 0.62253 | 0.86269 |
| 35714 | 2550 | 0.61484 | 0.69244 |
| 37814 | 2700 | 0.5638 | 0.69646 |
| 39914 | 2850 | 0.56743 | 0.833 |
| 42014 | 3000 | 0.56688 | 0.85303 |
| 44114 | 3150 | 0.5615 | 0.65936 |
| 46214 | 3300 | 0.56707 | 0.68795 |
| 48314 | 3450 | 0.5607 | 0.85985 |
| 50414 | 3600 | 0.60561 | 0.69225 |
| 52514 | 3750 | 0.58665 | 0.68882 |
| 54614 | 3900 | 0.52988 | 0.84184 |
| 56714 | 4050 | 0.55758 | 0.69905 |
| 58814 | 4200 | 0.5676 | 0.78468 |
| 60914 | 4350 | 0.5763 | 0.6126 |
| 63014 | 4500 | 0.56364 | 0.60895 |
| 65114 | 4650 | 0.52941 | 0.7003 |
| 67214 | 4800 | 0.54337 | 0.60644 |
| 69314 | 4950 | 0.5191 | 0.69681 |
| 71414 | 5100 | 0.53385 | 0.61014 |
| 73514 | 5250 | 0.56081 | 0.69593 |
| 75614 | 5400 | 0.56172 | 0.70184 |
| 77714 | 5550 | 0.57004 | 0.70155 |
| 79814 | 5700 | 0.55564 | 0.69809 |
| 81914 | 5850 | 0.52646 | 0.69706 |
| 84014 | 6000 | 0.54391 | 0.69609 |
| 86114 | 6150 | 0.55084 | 0.67304 |
| 88214 | 6300 | 0.5336 | 0.6069 |
| 90314 | 6450 | 0.51936 | 0.62281 |
| 92414 | 6600 | 0.53249 | 0.69512 |
| 94514 | 6750 | 0.50742 | 0.52589 |
| 96614 | 6900 | 0.53134 | 0.71196 |
| 98714 | 7050 | 0.56713 | 0.70132 |
| 100814 | 7200 | 0.54191 | 0.71275 |
| 102914 | 7350 | 0.54936 | 0.52011 |
| 105014 | 7500 | 0.53716 | 0.604 |
| 107114 | 7650 | 0.54576 | 0.52578 |
| 109214 | 7800 | 0.52643 | 0.69056 |
| 111314 | 7950 | 0.52584 | 0.52963 |
| 113414 | 8100 | 0.54503 | 0.70995 |
| 115514 | 8250 | 0.54994 | 0.70093 |
| 117614 | 8400 | 0.5362 | 0.54916 |
| 119714 | 8550 | 0.54052 | 0.51469 |
| 121814 | 8700 | 0.53886 | 0.70033 |
| 123914 | 8850 | 0.5304 | 0.69007 |
| 126014 | 9000 | 0.52309 | 0.54252 |
| 128114 | 9150 | 0.54661 | 0.53795 |
| 130214 | 9300 | 0.56993 | 0.53463 |
| 132314 | 9450 | 0.52461 | 0.70449 |
| 134414 | 9600 | 0.51839 | 0.6941 |
| 136514 | 9750 | 0.54253 | 0.69075 |
| 138614 | 9900 | 0.53871 | 0.70088 |
| 140714 | 10050 | 0.52313 | 0.6943 |
| 142814 | 10200 | 0.50137 | 0.53954 |
| 144914 | 10350 | 0.51642 | 0.53502 |
| 147014 | 10500 | 0.54643 | 0.69785 |
| 149114 | 10650 | 0.50727 | 0.69199 |
| 151214 | 10800 | 0.52886 | 0.69489 |
| 153314 | 10950 | 0.51916 | 0.69282 |
| 155414 | 11100 | 0.51556 | 0.51543 |
| 157514 | 11250 | 0.51727 | 0.69304 |
| 159614 | 11400 | 0.52029 | 0.5321 |
| 161714 | 11550 | 0.55153 | 0.6858 |
| 163814 | 11700 | 0.53938 | 0.52753 |
| 165914 | 11850 | 0.53417 | 0.52214 |
| 168014 | 12000 | 0.52443 | 0.69264 |
| 170114 | 12150 | 0.61822 | 0.52065 |
| 172214 | 12300 | 0.52026 | 0.52935 |
| 174314 | 12450 | 0.53033 | 0.51862 |
| 176414 | 12600 | 0.55584 | 0.52454 |
| 178514 | 12750 | 0.52817 | 0.52455 |
| 180614 | 12900 | 0.58092 | 0.52076 |
| 182714 | 13050 | 0.53849 | 0.69166 |
| 184814 | 13200 | 0.5363 | 0.52979 |
| 186914 | 13350 | 0.55031 | 0.52828 |
| 189014 | 13500 | 0.55827 | 0.52394 |
| 191114 | 13650 | 0.52818 | 0.53511 |
| 193214 | 13800 | 0.52576 | 0.52534 |
| 195314 | 13950 | 0.57522 | 0.52251 |
| 197414 | 14100 | 0.54445 | 0.51939 |
| 199514 | 14250 | 0.54113 | 0.53082 |
| 201614 | 14400 | 0.525 | 0.52134 |
| 203714 | 14550 | 0.54223 | 0.52251 |
| 205814 | 14700 | 0.54895 | 0.52192 |
| 207914 | 14850 | 0.54994 | 0.5211 |

</details>
