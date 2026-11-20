# ws17_w_written_am_d30_s43

State: **completed**. Record made 2026-11-20 19:05:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_am_d30_s43

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | am_d30_s43.md |
| reply file sha256 | d406ea1d09ac9e8d601d167ab5089e72afbd54fe356831713944ac0866398621 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 161 / 860 / 109802 |
| written on top of | random_init |
| largest written value | 4 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12357 (after 14 steps) |
| best score | 0.68399 (after 60914 steps) |
| mean of the last 10 evaluations | 0.57426 |
| lowest of the last 10 evaluations | 0.55165 |
| last evaluation | 0.56206 (after 207914 steps) |
| score from training start positions, last evaluation | 0.77567 |
| first reached 0.5 | 4214 steps (= epoch 100.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.46025 / 2.8591e-05 |
| validation loss, first / lowest / last | 0.43001 / 0.014858 / 0.087989 |
| action error of the sampling diagnostic, last | 15.407 |
| largest gradient norm | 5.3004 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | ws17 RTX A5000 |
| host name | iris-ws-17.stanford.edu |
| GPU | NVIDIA RTX A5000 24 GB (shared with another user job) |
| note | none |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-20 07:11:41 UTC |
| ended | 2026-11-20 17:39:12 UTC |
| wall-clock time (hours) | 10.459 |
| of which training steps | 6.909 |
| of which rollouts | 2.2975 |
| of which validation | 0.35266 |
| of which sampling diagnostic | 0.85827 |
| of which checkpoints | 0.035076 |
| in no phase (start-up, pauses, restarts) | 0.0062058 |
| steps per second while training | 8.4431 |
| seconds per rollout | 82.71 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_am_d30_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_am_d30_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.47251 0.47489 0.47479 0.47491 0.47342 0.46491 0.45737 0.45581 0.45101 0.45824 |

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
- [am_d30_s43.md](am_d30_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.12357 | 0.16185 |
| 2114 | 150 | 0.47745 | 0.40109 |
| 4214 | 300 | 0.56341 | 0.83959 |
| 6314 | 450 | 0.66112 | 0.81615 |
| 8414 | 600 | 0.56756 | 0.83185 |
| 10514 | 750 | 0.58578 | 0.77449 |
| 12614 | 900 | 0.56251 | 0.84915 |
| 14714 | 1050 | 0.60178 | 0.82913 |
| 16814 | 1200 | 0.65417 | 0.84199 |
| 18914 | 1350 | 0.56425 | 0.91716 |
| 21014 | 1500 | 0.63908 | 0.92091 |
| 23114 | 1650 | 0.57432 | 0.69858 |
| 25214 | 1800 | 0.6183 | 0.73431 |
| 27314 | 1950 | 0.62275 | 0.95624 |
| 29414 | 2100 | 0.5614 | 0.82923 |
| 31514 | 2250 | 0.63662 | 0.8302 |
| 33614 | 2400 | 0.614 | 0.81633 |
| 35714 | 2550 | 0.66103 | 0.83055 |
| 37814 | 2700 | 0.65311 | 0.77175 |
| 39914 | 2850 | 0.63607 | 0.82566 |
| 42014 | 3000 | 0.63276 | 0.83485 |
| 44114 | 3150 | 0.58753 | 0.82925 |
| 46214 | 3300 | 0.6469 | 0.62868 |
| 48314 | 3450 | 0.56992 | 0.72926 |
| 50414 | 3600 | 0.6729 | 0.83102 |
| 52514 | 3750 | 0.6524 | 0.62806 |
| 54614 | 3900 | 0.60305 | 0.82387 |
| 56714 | 4050 | 0.62701 | 0.73472 |
| 58814 | 4200 | 0.62615 | 0.6691 |
| 60914 | 4350 | 0.68399 | 0.72005 |
| 63014 | 4500 | 0.62353 | 0.72221 |
| 65114 | 4650 | 0.57325 | 0.72112 |
| 67214 | 4800 | 0.64439 | 0.8236 |
| 69314 | 4950 | 0.63642 | 0.83053 |
| 71414 | 5100 | 0.61517 | 0.70223 |
| 73514 | 5250 | 0.63018 | 0.82063 |
| 75614 | 5400 | 0.59481 | 0.8238 |
| 77714 | 5550 | 0.61145 | 0.64222 |
| 79814 | 5700 | 0.60468 | 0.81396 |
| 81914 | 5850 | 0.64041 | 0.71472 |
| 84014 | 6000 | 0.6359 | 0.63415 |
| 86114 | 6150 | 0.6602 | 0.81724 |
| 88214 | 6300 | 0.6508 | 0.83711 |
| 90314 | 6450 | 0.63821 | 0.82807 |
| 92414 | 6600 | 0.62982 | 0.69561 |
| 94514 | 6750 | 0.61775 | 0.79578 |
| 96614 | 6900 | 0.63877 | 0.82582 |
| 98714 | 7050 | 0.59264 | 0.82225 |
| 100814 | 7200 | 0.60252 | 0.82787 |
| 102914 | 7350 | 0.60834 | 0.68964 |
| 105014 | 7500 | 0.61599 | 0.69634 |
| 107114 | 7650 | 0.62771 | 0.85017 |
| 109214 | 7800 | 0.5738 | 0.82404 |
| 111314 | 7950 | 0.64745 | 0.69164 |
| 113414 | 8100 | 0.59639 | 0.94568 |
| 115514 | 8250 | 0.65169 | 0.58399 |
| 117614 | 8400 | 0.59385 | 0.91139 |
| 119714 | 8550 | 0.60412 | 0.74927 |
| 121814 | 8700 | 0.60352 | 0.82689 |
| 123914 | 8850 | 0.62181 | 0.77234 |
| 126014 | 9000 | 0.56381 | 0.83442 |
| 128114 | 9150 | 0.59205 | 0.82126 |
| 130214 | 9300 | 0.58788 | 0.8418 |
| 132314 | 9450 | 0.60649 | 0.83034 |
| 134414 | 9600 | 0.63517 | 0.84006 |
| 136514 | 9750 | 0.56536 | 0.7692 |
| 138614 | 9900 | 0.60478 | 0.82265 |
| 140714 | 10050 | 0.61937 | 0.8956 |
| 142814 | 10200 | 0.59267 | 0.95635 |
| 144914 | 10350 | 0.60979 | 0.9073 |
| 147014 | 10500 | 0.59074 | 0.7805 |
| 149114 | 10650 | 0.6284 | 0.7757 |
| 151214 | 10800 | 0.57706 | 0.91993 |
| 153314 | 10950 | 0.61977 | 0.78148 |
| 155414 | 11100 | 0.58823 | 0.80081 |
| 157514 | 11250 | 0.60483 | 0.98629 |
| 159614 | 11400 | 0.611 | 0.91581 |
| 161714 | 11550 | 0.64018 | 0.7727 |
| 163814 | 11700 | 0.60631 | 0.90937 |
| 165914 | 11850 | 0.56694 | 0.88441 |
| 168014 | 12000 | 0.61415 | 0.85489 |
| 170114 | 12150 | 0.59038 | 0.79114 |
| 172214 | 12300 | 0.62031 | 0.774 |
| 174314 | 12450 | 0.60068 | 0.87028 |
| 176414 | 12600 | 0.59799 | 0.85713 |
| 178514 | 12750 | 0.61352 | 0.85935 |
| 180614 | 12900 | 0.57156 | 0.88877 |
| 182714 | 13050 | 0.615 | 0.78017 |
| 184814 | 13200 | 0.56176 | 0.78428 |
| 186914 | 13350 | 0.58697 | 0.78223 |
| 189014 | 13500 | 0.55165 | 0.85465 |
| 191114 | 13650 | 0.55624 | 0.85384 |
| 193214 | 13800 | 0.57904 | 0.77882 |
| 195314 | 13950 | 0.59721 | 0.78746 |
| 197414 | 14100 | 0.59914 | 0.86194 |
| 199514 | 14250 | 0.5832 | 0.78 |
| 201614 | 14400 | 0.57309 | 0.86109 |
| 203714 | 14550 | 0.57702 | 0.78481 |
| 205814 | 14700 | 0.56394 | 0.78185 |
| 207914 | 14850 | 0.56206 | 0.77567 |

</details>
