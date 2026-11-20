# pc_w_written_d_d30_s44

State: **completed**. Record made 2026-11-20 22:24:54 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_d_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | d_d30_s44.md |
| reply file sha256 | 3d9efabda508f3ebb336ca3ef3c70e378e925d1812f15911b0f38b4d3b750fb3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 313 / 313 / 202916 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11391 (after 14 steps) |
| best score | 0.6357 (after 79814 steps) |
| mean of the last 10 evaluations | 0.59323 |
| lowest of the last 10 evaluations | 0.56859 |
| last evaluation | 0.59974 (after 207914 steps) |
| score from training start positions, last evaluation | 0.73313 |
| first reached 0.5 | 4214 steps (= epoch 100.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.24228 / 2.5022e-05 |
| validation loss, first / lowest / last | 0.24352 / 0.014962 / 0.11387 |
| action error of the sampling diagnostic, last | 25.907 |
| largest gradient norm | 10.427 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | PC RTX 5070 Ti |
| host name | DESKTOP-OJLBDBK |
| GPU | NVIDIA GeForce RTX 5070 Ti, 16303 MiB, 610.88 |
| note | up to 3 runs shared the GPU; no MPS; paused while Valorant is open |
| torch / python | 2.7.1+cu128 / 3.9.25 |
| started | 2026-11-20 09:11:54 UTC |
| ended | 2026-11-20 21:38:16 UTC |
| wall-clock time (hours) | 12.439 |
| of which training steps | 8.0144 |
| of which rollouts | 3.2382 |
| of which validation | 0.34312 |
| of which sampling diagnostic | 0.79873 |
| of which checkpoints | 0.037179 |
| in no phase (start-up, pauses, restarts) | 0.0077133 |
| steps per second while training | 7.2786 |
| seconds per rollout | 116.58 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_d_d30_s44 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_d_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.28532 0.26266 0.23622 0.23594 0.23567 0.24161 0.22346 0.23929 0.23257 0.22853 |

## Overrides on the command line

```
- training.seed=44
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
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
- [d_d30_s44.md](d_d30_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.11391 | 0.11344 |
| 2114 | 150 | 0.35565 | 0.29076 |
| 4214 | 300 | 0.51746 | 0.77098 |
| 6314 | 450 | 0.60594 | 0.85772 |
| 8414 | 600 | 0.52243 | 0.69282 |
| 10514 | 750 | 0.57654 | 0.78848 |
| 12614 | 900 | 0.59785 | 0.89894 |
| 14714 | 1050 | 0.6001 | 0.44062 |
| 16814 | 1200 | 0.62392 | 0.60866 |
| 18914 | 1350 | 0.53274 | 0.6975 |
| 21014 | 1500 | 0.58902 | 0.71705 |
| 23114 | 1650 | 0.60147 | 0.71999 |
| 25214 | 1800 | 0.56168 | 0.83333 |
| 27314 | 1950 | 0.59303 | 0.81272 |
| 29414 | 2100 | 0.59624 | 0.7711 |
| 31514 | 2250 | 0.58699 | 0.82225 |
| 33614 | 2400 | 0.59911 | 0.58277 |
| 35714 | 2550 | 0.59641 | 0.70098 |
| 37814 | 2700 | 0.61697 | 0.53398 |
| 39914 | 2850 | 0.59308 | 0.60092 |
| 42014 | 3000 | 0.58859 | 0.72011 |
| 44114 | 3150 | 0.60323 | 0.55783 |
| 46214 | 3300 | 0.60378 | 0.73602 |
| 48314 | 3450 | 0.62935 | 0.54273 |
| 50414 | 3600 | 0.62925 | 0.65968 |
| 52514 | 3750 | 0.58435 | 0.64282 |
| 54614 | 3900 | 0.61182 | 0.67924 |
| 56714 | 4050 | 0.61095 | 0.68812 |
| 58814 | 4200 | 0.57888 | 0.57915 |
| 60914 | 4350 | 0.63404 | 0.66282 |
| 63014 | 4500 | 0.59959 | 0.70072 |
| 65114 | 4650 | 0.58044 | 0.66686 |
| 67214 | 4800 | 0.58371 | 0.67283 |
| 69314 | 4950 | 0.61587 | 0.74302 |
| 71414 | 5100 | 0.63318 | 0.66175 |
| 73514 | 5250 | 0.60122 | 0.67406 |
| 75614 | 5400 | 0.60532 | 0.67247 |
| 77714 | 5550 | 0.58934 | 0.68646 |
| 79814 | 5700 | 0.6357 | 0.65455 |
| 81914 | 5850 | 0.56468 | 0.67702 |
| 84014 | 6000 | 0.61066 | 0.68773 |
| 86114 | 6150 | 0.57721 | 0.56467 |
| 88214 | 6300 | 0.58775 | 0.65773 |
| 90314 | 6450 | 0.61 | 0.65925 |
| 92414 | 6600 | 0.60418 | 0.65524 |
| 94514 | 6750 | 0.5897 | 0.66302 |
| 96614 | 6900 | 0.59134 | 0.65427 |
| 98714 | 7050 | 0.5978 | 0.66767 |
| 100814 | 7200 | 0.61152 | 0.66117 |
| 102914 | 7350 | 0.60159 | 0.65169 |
| 105014 | 7500 | 0.61661 | 0.65105 |
| 107114 | 7650 | 0.57276 | 0.64669 |
| 109214 | 7800 | 0.60317 | 0.65562 |
| 111314 | 7950 | 0.62315 | 0.66621 |
| 113414 | 8100 | 0.60952 | 0.65001 |
| 115514 | 8250 | 0.62171 | 0.64346 |
| 117614 | 8400 | 0.58789 | 0.65631 |
| 119714 | 8550 | 0.60292 | 0.65074 |
| 121814 | 8700 | 0.62615 | 0.66502 |
| 123914 | 8850 | 0.60422 | 0.66767 |
| 126014 | 9000 | 0.60636 | 0.64382 |
| 128114 | 9150 | 0.62897 | 0.65456 |
| 130214 | 9300 | 0.61312 | 0.65595 |
| 132314 | 9450 | 0.58027 | 0.64921 |
| 134414 | 9600 | 0.60256 | 0.65241 |
| 136514 | 9750 | 0.58889 | 0.65602 |
| 138614 | 9900 | 0.59635 | 0.65608 |
| 140714 | 10050 | 0.61452 | 0.65953 |
| 142814 | 10200 | 0.61645 | 0.65258 |
| 144914 | 10350 | 0.60095 | 0.66743 |
| 147014 | 10500 | 0.5772 | 0.65864 |
| 149114 | 10650 | 0.59346 | 0.65785 |
| 151214 | 10800 | 0.58718 | 0.65332 |
| 153314 | 10950 | 0.61442 | 0.66055 |
| 155414 | 11100 | 0.61473 | 0.65743 |
| 157514 | 11250 | 0.59034 | 0.65935 |
| 159614 | 11400 | 0.57869 | 0.65842 |
| 161714 | 11550 | 0.57795 | 0.65952 |
| 163814 | 11700 | 0.56695 | 0.65998 |
| 165914 | 11850 | 0.61293 | 0.64996 |
| 168014 | 12000 | 0.6076 | 0.65704 |
| 170114 | 12150 | 0.57939 | 0.65188 |
| 172214 | 12300 | 0.58188 | 0.65758 |
| 174314 | 12450 | 0.5658 | 0.65899 |
| 176414 | 12600 | 0.57859 | 0.65473 |
| 178514 | 12750 | 0.5952 | 0.65201 |
| 180614 | 12900 | 0.60113 | 0.64902 |
| 182714 | 13050 | 0.57968 | 0.65849 |
| 184814 | 13200 | 0.57638 | 0.65097 |
| 186914 | 13350 | 0.58457 | 0.66883 |
| 189014 | 13500 | 0.56859 | 0.73816 |
| 191114 | 13650 | 0.61342 | 0.68706 |
| 193214 | 13800 | 0.61346 | 0.70215 |
| 195314 | 13950 | 0.59121 | 0.73288 |
| 197414 | 14100 | 0.60455 | 0.72229 |
| 199514 | 14250 | 0.57659 | 0.74309 |
| 201614 | 14400 | 0.59457 | 0.7358 |
| 203714 | 14550 | 0.58573 | 0.72955 |
| 205814 | 14700 | 0.58443 | 0.7342 |
| 207914 | 14850 | 0.59974 | 0.73313 |

</details>
