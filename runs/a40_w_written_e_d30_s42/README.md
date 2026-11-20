# a40_w_written_e_d30_s42

State: **completed**. Record made 2026-11-20 19:05:29 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_e_d30_s42

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 30 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | e_d30_s42.md |
| reply file sha256 | 8f7261b53958ba7f1f6275bdb2d43aa7e682bf3b403d0bfc7db93e723f9665e1 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 640 / 692 / 1754660 |
| written on top of | random_init |
| largest written value | 64.8 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.092252 (after 14 steps) |
| best score | 0.66562 (after 63014 steps) |
| mean of the last 10 evaluations | 0.51313 |
| lowest of the last 10 evaluations | 0.49462 |
| last evaluation | 0.52475 (after 207914 steps) |
| score from training start positions, last evaluation | 0.69028 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.081174 / 3.0673e-05 |
| validation loss, first / lowest / last | 0.080629 / 0.015467 / 0.080347 |
| action error of the sampling diagnostic, last | 1.2966 |
| largest gradient norm | 16.316 |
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
| ended | 2026-11-20 16:27:49 UTC |
| wall-clock time (hours) | 30.831 |
| of which training steps | 20.455 |
| of which rollouts | 6.9999 |
| of which validation | 0.96142 |
| of which sampling diagnostic | 2.2612 |
| of which checkpoints | 0.12712 |
| in no phase (start-up, pauses, restarts) | 0.026152 |
| steps per second while training | 2.8518 |
| seconds per rollout | 252 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d30_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d30_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.086831 0.072525 0.10361 0.093887 0.079382 0.05822 0.081181 0.081012 0.085862 0.056043 |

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
- [e_d30_s42.md](e_d30_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.092252 | 0.093938 |
| 2114 | 150 | 0.56166 | 0.44781 |
| 4214 | 300 | 0.59882 | 0.86307 |
| 6314 | 450 | 0.57097 | 0.82234 |
| 8414 | 600 | 0.58089 | 0.83689 |
| 10514 | 750 | 0.6204 | 0.83081 |
| 12614 | 900 | 0.58713 | 0.82486 |
| 14714 | 1050 | 0.55883 | 0.81329 |
| 16814 | 1200 | 0.60121 | 0.70333 |
| 18914 | 1350 | 0.56777 | 0.67685 |
| 21014 | 1500 | 0.62598 | 0.69135 |
| 23114 | 1650 | 0.62205 | 0.68079 |
| 25214 | 1800 | 0.59481 | 0.69249 |
| 27314 | 1950 | 0.56481 | 0.82531 |
| 29414 | 2100 | 0.57006 | 0.7262 |
| 31514 | 2250 | 0.57941 | 0.82293 |
| 33614 | 2400 | 0.64526 | 0.82591 |
| 35714 | 2550 | 0.64268 | 0.58243 |
| 37814 | 2700 | 0.60151 | 0.67006 |
| 39914 | 2850 | 0.62073 | 0.63124 |
| 42014 | 3000 | 0.64532 | 0.83376 |
| 44114 | 3150 | 0.59084 | 0.55015 |
| 46214 | 3300 | 0.58674 | 0.65325 |
| 48314 | 3450 | 0.60837 | 0.54195 |
| 50414 | 3600 | 0.62025 | 0.83077 |
| 52514 | 3750 | 0.63238 | 0.59133 |
| 54614 | 3900 | 0.63203 | 0.69086 |
| 56714 | 4050 | 0.6391 | 0.82527 |
| 58814 | 4200 | 0.57999 | 0.82768 |
| 60914 | 4350 | 0.62017 | 0.71075 |
| 63014 | 4500 | 0.66562 | 0.60008 |
| 65114 | 4650 | 0.59812 | 0.69158 |
| 67214 | 4800 | 0.57071 | 0.80096 |
| 69314 | 4950 | 0.56967 | 0.81519 |
| 71414 | 5100 | 0.57732 | 0.581 |
| 73514 | 5250 | 0.58178 | 0.74031 |
| 75614 | 5400 | 0.62859 | 0.58212 |
| 77714 | 5550 | 0.6243 | 0.69069 |
| 79814 | 5700 | 0.63051 | 0.83228 |
| 81914 | 5850 | 0.59112 | 0.69536 |
| 84014 | 6000 | 0.62479 | 0.83018 |
| 86114 | 6150 | 0.61731 | 0.68746 |
| 88214 | 6300 | 0.60352 | 0.68456 |
| 90314 | 6450 | 0.6195 | 0.82481 |
| 92414 | 6600 | 0.62384 | 0.69352 |
| 94514 | 6750 | 0.55981 | 0.69234 |
| 96614 | 6900 | 0.60954 | 0.81787 |
| 98714 | 7050 | 0.60071 | 0.69419 |
| 100814 | 7200 | 0.59255 | 0.69761 |
| 102914 | 7350 | 0.61269 | 0.69259 |
| 105014 | 7500 | 0.6477 | 0.68327 |
| 107114 | 7650 | 0.63148 | 0.58814 |
| 109214 | 7800 | 0.6014 | 0.68459 |
| 111314 | 7950 | 0.60945 | 0.70672 |
| 113414 | 8100 | 0.64555 | 0.72619 |
| 115514 | 8250 | 0.60054 | 0.69599 |
| 117614 | 8400 | 0.56105 | 0.69269 |
| 119714 | 8550 | 0.55811 | 0.69927 |
| 121814 | 8700 | 0.57101 | 0.68745 |
| 123914 | 8850 | 0.55203 | 0.69794 |
| 126014 | 9000 | 0.55882 | 0.69614 |
| 128114 | 9150 | 0.60754 | 0.69898 |
| 130214 | 9300 | 0.59456 | 0.69274 |
| 132314 | 9450 | 0.58891 | 0.69698 |
| 134414 | 9600 | 0.57789 | 0.691 |
| 136514 | 9750 | 0.61149 | 0.69379 |
| 138614 | 9900 | 0.56754 | 0.69825 |
| 140714 | 10050 | 0.59915 | 0.69927 |
| 142814 | 10200 | 0.57274 | 0.69404 |
| 144914 | 10350 | 0.54725 | 0.69767 |
| 147014 | 10500 | 0.57085 | 0.69927 |
| 149114 | 10650 | 0.56674 | 0.69264 |
| 151214 | 10800 | 0.57655 | 0.68652 |
| 153314 | 10950 | 0.5921 | 0.68582 |
| 155414 | 11100 | 0.54725 | 0.69721 |
| 157514 | 11250 | 0.54056 | 0.69684 |
| 159614 | 11400 | 0.55887 | 0.68946 |
| 161714 | 11550 | 0.54268 | 0.6938 |
| 163814 | 11700 | 0.54567 | 0.68618 |
| 165914 | 11850 | 0.54334 | 0.68386 |
| 168014 | 12000 | 0.53927 | 0.71304 |
| 170114 | 12150 | 0.54414 | 0.6887 |
| 172214 | 12300 | 0.54495 | 0.69366 |
| 174314 | 12450 | 0.55433 | 0.62606 |
| 176414 | 12600 | 0.51739 | 0.68747 |
| 178514 | 12750 | 0.51788 | 0.69074 |
| 180614 | 12900 | 0.58273 | 0.69738 |
| 182714 | 13050 | 0.53238 | 0.67906 |
| 184814 | 13200 | 0.50605 | 0.68571 |
| 186914 | 13350 | 0.57135 | 0.69036 |
| 189014 | 13500 | 0.53377 | 0.69077 |
| 191114 | 13650 | 0.50847 | 0.68 |
| 193214 | 13800 | 0.50652 | 0.68119 |
| 195314 | 13950 | 0.51791 | 0.70972 |
| 197414 | 14100 | 0.49462 | 0.67582 |
| 199514 | 14250 | 0.49725 | 0.68648 |
| 201614 | 14400 | 0.51993 | 0.69011 |
| 203714 | 14550 | 0.52479 | 0.69879 |
| 205814 | 14700 | 0.50331 | 0.69087 |
| 207914 | 14850 | 0.52475 | 0.69028 |

</details>
