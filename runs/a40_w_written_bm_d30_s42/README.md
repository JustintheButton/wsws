# a40_w_written_bm_d30_s42

State: **completed**. Record made 2026-11-20 19:01:17 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_bm_d30_s42

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | bm_d30_s42.md |
| reply file sha256 | 2615ec9d2145ba16142701642ceb5d6286d8bc9670a4b524a6c025add200fa2c |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1791 / 2552 / 3313519 |
| written on top of | random_init |
| largest written value | 559.44 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12863 (after 14 steps) |
| best score | 0.70292 (after 2114 steps) |
| mean of the last 10 evaluations | 0.50082 |
| lowest of the last 10 evaluations | 0.46528 |
| last evaluation | 0.51614 (after 207914 steps) |
| score from training start positions, last evaluation | 0.55873 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.028505 / 2.02e-05 |
| validation loss, first / lowest / last | 0.027632 / 0.013388 / 0.10373 |
| action error of the sampling diagnostic, last | 2.8195 |
| largest gradient norm | 0.8669 |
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
| started | 2026-11-20 00:40:06 UTC |
| ended | 2026-11-20 12:12:30 UTC |
| wall-clock time (hours) | 11.54 |
| of which training steps | 7.79 |
| of which rollouts | 2.4115 |
| of which validation | 0.36344 |
| of which sampling diagnostic | 0.86093 |
| of which checkpoints | 0.09472 |
| in no phase (start-up, pauses, restarts) | 0.019398 |
| steps per second while training | 7.4882 |
| seconds per rollout | 86.813 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_bm_d30_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_bm_d30_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.02887 0.028073 0.0316 0.03045 0.02843 0.025082 0.028616 0.029814 0.029508 0.024372 |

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
- [bm_d30_s42.md](bm_d30_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.12863 | 0.15873 |
| 2114 | 150 | 0.70292 | 0.96745 |
| 4214 | 300 | 0.60381 | 0.82582 |
| 6314 | 450 | 0.60009 | 0.83306 |
| 8414 | 600 | 0.64233 | 0.67967 |
| 10514 | 750 | 0.62794 | 0.70061 |
| 12614 | 900 | 0.57725 | 0.83071 |
| 14714 | 1050 | 0.59525 | 0.82312 |
| 16814 | 1200 | 0.54831 | 0.60516 |
| 18914 | 1350 | 0.6075 | 0.60477 |
| 21014 | 1500 | 0.55731 | 0.56737 |
| 23114 | 1650 | 0.6004 | 0.69699 |
| 25214 | 1800 | 0.59996 | 0.74 |
| 27314 | 1950 | 0.5944 | 0.71729 |
| 29414 | 2100 | 0.56207 | 0.55453 |
| 31514 | 2250 | 0.596 | 0.84296 |
| 33614 | 2400 | 0.5544 | 0.58516 |
| 35714 | 2550 | 0.63395 | 0.68684 |
| 37814 | 2700 | 0.60839 | 0.74015 |
| 39914 | 2850 | 0.58138 | 0.81765 |
| 42014 | 3000 | 0.58805 | 0.83974 |
| 44114 | 3150 | 0.61083 | 0.60267 |
| 46214 | 3300 | 0.57491 | 0.57621 |
| 48314 | 3450 | 0.60549 | 0.87645 |
| 50414 | 3600 | 0.57141 | 0.7845 |
| 52514 | 3750 | 0.5501 | 0.84749 |
| 54614 | 3900 | 0.53927 | 0.87689 |
| 56714 | 4050 | 0.58904 | 0.74266 |
| 58814 | 4200 | 0.53684 | 0.90887 |
| 60914 | 4350 | 0.55622 | 0.80263 |
| 63014 | 4500 | 0.55098 | 0.71467 |
| 65114 | 4650 | 0.54698 | 0.9067 |
| 67214 | 4800 | 0.54316 | 0.68384 |
| 69314 | 4950 | 0.53219 | 0.89646 |
| 71414 | 5100 | 0.53954 | 0.63099 |
| 73514 | 5250 | 0.55048 | 0.71574 |
| 75614 | 5400 | 0.58626 | 0.98409 |
| 77714 | 5550 | 0.49016 | 0.97682 |
| 79814 | 5700 | 0.52041 | 0.68284 |
| 81914 | 5850 | 0.5298 | 0.66047 |
| 84014 | 6000 | 0.52101 | 0.71462 |
| 86114 | 6150 | 0.52108 | 0.9866 |
| 88214 | 6300 | 0.5004 | 0.68132 |
| 90314 | 6450 | 0.57402 | 0.63739 |
| 92414 | 6600 | 0.50927 | 0.857 |
| 94514 | 6750 | 0.55336 | 0.83441 |
| 96614 | 6900 | 0.53428 | 0.90214 |
| 98714 | 7050 | 0.53705 | 0.90814 |
| 100814 | 7200 | 0.53837 | 0.76408 |
| 102914 | 7350 | 0.55619 | 0.82501 |
| 105014 | 7500 | 0.53738 | 0.68655 |
| 107114 | 7650 | 0.48632 | 0.56675 |
| 109214 | 7800 | 0.50211 | 0.65168 |
| 111314 | 7950 | 0.55798 | 0.75451 |
| 113414 | 8100 | 0.50365 | 0.62576 |
| 115514 | 8250 | 0.51898 | 0.83601 |
| 117614 | 8400 | 0.52034 | 0.68141 |
| 119714 | 8550 | 0.4673 | 0.75723 |
| 121814 | 8700 | 0.48646 | 0.77168 |
| 123914 | 8850 | 0.51932 | 0.75365 |
| 126014 | 9000 | 0.53633 | 0.77404 |
| 128114 | 9150 | 0.55909 | 0.62728 |
| 130214 | 9300 | 0.5016 | 0.57276 |
| 132314 | 9450 | 0.50203 | 0.62971 |
| 134414 | 9600 | 0.51922 | 0.76355 |
| 136514 | 9750 | 0.53391 | 0.76742 |
| 138614 | 9900 | 0.50038 | 0.71441 |
| 140714 | 10050 | 0.54292 | 0.447 |
| 142814 | 10200 | 0.54003 | 0.63856 |
| 144914 | 10350 | 0.49959 | 0.65982 |
| 147014 | 10500 | 0.537 | 0.55128 |
| 149114 | 10650 | 0.54224 | 0.5571 |
| 151214 | 10800 | 0.51726 | 0.55949 |
| 153314 | 10950 | 0.51823 | 0.63679 |
| 155414 | 11100 | 0.53123 | 0.70131 |
| 157514 | 11250 | 0.52357 | 0.62786 |
| 159614 | 11400 | 0.56455 | 0.63712 |
| 161714 | 11550 | 0.55302 | 0.55995 |
| 163814 | 11700 | 0.52406 | 0.56084 |
| 165914 | 11850 | 0.52283 | 0.63828 |
| 168014 | 12000 | 0.54183 | 0.62907 |
| 170114 | 12150 | 0.51567 | 0.55728 |
| 172214 | 12300 | 0.53572 | 0.63575 |
| 174314 | 12450 | 0.5169 | 0.55616 |
| 176414 | 12600 | 0.52614 | 0.63698 |
| 178514 | 12750 | 0.49715 | 0.63843 |
| 180614 | 12900 | 0.50069 | 0.56169 |
| 182714 | 13050 | 0.49607 | 0.63804 |
| 184814 | 13200 | 0.51167 | 0.55504 |
| 186914 | 13350 | 0.5387 | 0.55501 |
| 189014 | 13500 | 0.53778 | 0.55297 |
| 191114 | 13650 | 0.47962 | 0.55862 |
| 193214 | 13800 | 0.49891 | 0.5606 |
| 195314 | 13950 | 0.49313 | 0.55998 |
| 197414 | 14100 | 0.51567 | 0.56104 |
| 199514 | 14250 | 0.49919 | 0.55736 |
| 201614 | 14400 | 0.49264 | 0.55507 |
| 203714 | 14550 | 0.50987 | 0.54858 |
| 205814 | 14700 | 0.46528 | 0.55529 |
| 207914 | 14850 | 0.51614 | 0.55873 |

</details>
