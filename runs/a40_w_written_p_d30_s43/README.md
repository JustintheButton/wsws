# a40_w_written_p_d30_s43

State: **completed**. Record made 2026-11-20 19:05:41 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_p_d30_s43

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 30 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | p_d30_s43.md |
| reply file sha256 | b4c241ddd606dc068957eb40b84cd5b008b16eddd98320fc431e505684177dfb |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 276 / 276 / 531 |
| written on top of | zero |
| largest written value | 2.5e+05 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.63915 (after 14 steps) |
| best score | 0.63915 (after 14 steps) |
| mean of the last 10 evaluations | 0.10422 |
| lowest of the last 10 evaluations | 0.093597 |
| last evaluation | 0.099753 (after 207914 steps) |
| score from training start positions, last evaluation | 0.20881 |
| first reached 0.5 | 14 steps (= epoch 0.33333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 683.59 / 0.81187 |
| validation loss, first / lowest / last | 686.98 / 0.81211 / 0.81354 |
| action error of the sampling diagnostic, last | 13566 |
| largest gradient norm | 13925 |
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
| started | 2026-11-19 09:37:57 UTC |
| ended | 2026-11-20 16:27:47 UTC |
| wall-clock time (hours) | 30.831 |
| of which training steps | 20.463 |
| of which rollouts | 6.9915 |
| of which validation | 0.95899 |
| of which sampling diagnostic | 2.2633 |
| of which checkpoints | 0.12822 |
| in no phase (start-up, pauses, restarts) | 0.025721 |
| steps per second while training | 2.8507 |
| seconds per rollout | 251.69 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d30_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_p_d30_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 680.11 697.2 687.83 681.78 687.44 681.18 668.36 668.57 688.14 688.59 |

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
- [p_d30_s43.md](p_d30_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.63915 | 0.74447 |
| 2114 | 150 | 0.10786 | 0.13423 |
| 4214 | 300 | 0.0936 | 0.12812 |
| 6314 | 450 | 0.11429 | 0.145 |
| 8414 | 600 | 0.1063 | 0.15666 |
| 10514 | 750 | 0.099502 | 0.1219 |
| 12614 | 900 | 0.11345 | 0.16778 |
| 14714 | 1050 | 0.10866 | 0.15416 |
| 16814 | 1200 | 0.11981 | 0.14489 |
| 18914 | 1350 | 0.1052 | 0.20548 |
| 21014 | 1500 | 0.094136 | 0.20946 |
| 23114 | 1650 | 0.10268 | 0.12569 |
| 25214 | 1800 | 0.10162 | 0.15314 |
| 27314 | 1950 | 0.10779 | 0.14002 |
| 29414 | 2100 | 0.10463 | 0.15864 |
| 31514 | 2250 | 0.10765 | 0.14904 |
| 33614 | 2400 | 0.085862 | 0.15191 |
| 35714 | 2550 | 0.087309 | 0.1492 |
| 37814 | 2700 | 0.1011 | 0.16285 |
| 39914 | 2850 | 0.079234 | 0.12679 |
| 42014 | 3000 | 0.098272 | 0.074473 |
| 44114 | 3150 | 0.11171 | 0.11694 |
| 46214 | 3300 | 0.10292 | 0.16599 |
| 48314 | 3450 | 0.11327 | 0.082297 |
| 50414 | 3600 | 0.1099 | 0.14561 |
| 52514 | 3750 | 0.11252 | 0.14108 |
| 54614 | 3900 | 0.11236 | 0.23414 |
| 56714 | 4050 | 0.11326 | 0.16987 |
| 58814 | 4200 | 0.11166 | 0.1996 |
| 60914 | 4350 | 0.09512 | 0.17934 |
| 63014 | 4500 | 0.09949 | 0.13696 |
| 65114 | 4650 | 0.098621 | 0.14637 |
| 67214 | 4800 | 0.090283 | 0.086193 |
| 69314 | 4950 | 0.10008 | 0.13448 |
| 71414 | 5100 | 0.10323 | 0.20444 |
| 73514 | 5250 | 0.11832 | 0.13639 |
| 75614 | 5400 | 0.10713 | 0.13931 |
| 77714 | 5550 | 0.086882 | 0.13638 |
| 79814 | 5700 | 0.10903 | 0.14755 |
| 81914 | 5850 | 0.092776 | 0.18717 |
| 84014 | 6000 | 0.094474 | 0.14187 |
| 86114 | 6150 | 0.090885 | 0.13669 |
| 88214 | 6300 | 0.098332 | 0.12536 |
| 90314 | 6450 | 0.089739 | 0.11307 |
| 92414 | 6600 | 0.084397 | 0.16388 |
| 94514 | 6750 | 0.1101 | 0.15259 |
| 96614 | 6900 | 0.099861 | 0.14486 |
| 98714 | 7050 | 0.11246 | 0.13789 |
| 100814 | 7200 | 0.11105 | 0.16825 |
| 102914 | 7350 | 0.10592 | 0.12589 |
| 105014 | 7500 | 0.10801 | 0.14949 |
| 107114 | 7650 | 0.10554 | 0.13842 |
| 109214 | 7800 | 0.099115 | 0.18256 |
| 111314 | 7950 | 0.097645 | 0.17016 |
| 113414 | 8100 | 0.10163 | 0.15028 |
| 115514 | 8250 | 0.10217 | 0.22672 |
| 117614 | 8400 | 0.086416 | 0.13422 |
| 119714 | 8550 | 0.10087 | 0.14114 |
| 121814 | 8700 | 0.1133 | 0.17544 |
| 123914 | 8850 | 0.10911 | 0.11893 |
| 126014 | 9000 | 0.10878 | 0.15287 |
| 128114 | 9150 | 0.11359 | 0.11188 |
| 130214 | 9300 | 0.11009 | 0.16785 |
| 132314 | 9450 | 0.091295 | 0.12233 |
| 134414 | 9600 | 0.094621 | 0.14108 |
| 136514 | 9750 | 0.11234 | 0.16065 |
| 138614 | 9900 | 0.084684 | 0.15411 |
| 140714 | 10050 | 0.10825 | 0.13592 |
| 142814 | 10200 | 0.1318 | 0.091325 |
| 144914 | 10350 | 0.094605 | 0.12177 |
| 147014 | 10500 | 0.096649 | 0.16322 |
| 149114 | 10650 | 0.11231 | 0.085021 |
| 151214 | 10800 | 0.10752 | 0.12574 |
| 153314 | 10950 | 0.094919 | 0.13551 |
| 155414 | 11100 | 0.10899 | 0.085888 |
| 157514 | 11250 | 0.10797 | 0.16831 |
| 159614 | 11400 | 0.11289 | 0.14846 |
| 161714 | 11550 | 0.11109 | 0.15662 |
| 163814 | 11700 | 0.10358 | 0.14946 |
| 165914 | 11850 | 0.11713 | 0.14659 |
| 168014 | 12000 | 0.10646 | 0.13159 |
| 170114 | 12150 | 0.1123 | 0.14426 |
| 172214 | 12300 | 0.10124 | 0.12532 |
| 174314 | 12450 | 0.12703 | 0.15313 |
| 176414 | 12600 | 0.095871 | 0.12755 |
| 178514 | 12750 | 0.096303 | 0.13796 |
| 180614 | 12900 | 0.11155 | 0.12939 |
| 182714 | 13050 | 0.089054 | 0.13303 |
| 184814 | 13200 | 0.1077 | 0.15027 |
| 186914 | 13350 | 0.10916 | 0.11978 |
| 189014 | 13500 | 0.1196 | 0.1246 |
| 191114 | 13650 | 0.11722 | 0.20363 |
| 193214 | 13800 | 0.1145 | 0.15584 |
| 195314 | 13950 | 0.099725 | 0.1291 |
| 197414 | 14100 | 0.11024 | 0.16553 |
| 199514 | 14250 | 0.094123 | 0.12886 |
| 201614 | 14400 | 0.093597 | 0.13218 |
| 203714 | 14550 | 0.096183 | 0.13452 |
| 205814 | 14700 | 0.097266 | 0.15382 |
| 207914 | 14850 | 0.099753 | 0.20881 |

</details>
