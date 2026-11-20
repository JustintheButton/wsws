# pc_w_written_d_d30_s42

State: **completed**. Record made 2026-11-20 21:24:38 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_d_d30_s42

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 30 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | d_d30_s42.md |
| reply file sha256 | d43be3fabdf8ec72aba51ce427ca4f0f0e7187d0d2a2ed12166a0a24bec5305e |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 307 / 483 / 201620 |
| written on top of | random_init |
| largest written value | 1 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12482 (after 14 steps) |
| best score | 0.74021 (after 58814 steps) |
| mean of the last 10 evaluations | 0.61283 |
| lowest of the last 10 evaluations | 0.57793 |
| last evaluation | 0.60697 (after 207914 steps) |
| score from training start positions, last evaluation | 0.83232 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.24436 / 3.4717e-05 |
| validation loss, first / lowest / last | 0.24458 / 0.01505 / 0.085405 |
| action error of the sampling diagnostic, last | 1.3126 |
| largest gradient norm | 1.8923 |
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
| started | 2026-11-20 08:05:18 UTC |
| ended | 2026-11-20 20:52:47 UTC |
| wall-clock time (hours) | 12.791 |
| of which training steps | 8.3431 |
| of which rollouts | 3.2009 |
| of which validation | 0.36277 |
| of which sampling diagnostic | 0.83896 |
| of which checkpoints | 0.038133 |
| in no phase (start-up, pauses, restarts) | 0.0076215 |
| steps per second while training | 6.9918 |
| seconds per rollout | 115.23 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_d_d30_s42 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_d_d30_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.24242 0.2426 0.2506 0.24969 0.24622 0.23728 0.2416 0.24728 0.24929 0.23652 |

## Overrides on the command line

```
- training.seed=42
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
- [d_d30_s42.md](d_d30_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.12482 | 0.20914 |
| 2114 | 150 | 0.53057 | 0.46043 |
| 4214 | 300 | 0.61489 | 0.76255 |
| 6314 | 450 | 0.59865 | 0.8196 |
| 8414 | 600 | 0.59894 | 0.91677 |
| 10514 | 750 | 0.5894 | 0.80929 |
| 12614 | 900 | 0.60403 | 0.84645 |
| 14714 | 1050 | 0.65509 | 0.89225 |
| 16814 | 1200 | 0.6189 | 0.56501 |
| 18914 | 1350 | 0.59316 | 0.45718 |
| 21014 | 1500 | 0.66116 | 0.70108 |
| 23114 | 1650 | 0.68217 | 0.83193 |
| 25214 | 1800 | 0.7288 | 0.55781 |
| 27314 | 1950 | 0.65904 | 0.83297 |
| 29414 | 2100 | 0.59503 | 0.53621 |
| 31514 | 2250 | 0.66385 | 0.8201 |
| 33614 | 2400 | 0.66552 | 0.53881 |
| 35714 | 2550 | 0.67394 | 0.74451 |
| 37814 | 2700 | 0.66753 | 0.60839 |
| 39914 | 2850 | 0.70884 | 0.67579 |
| 42014 | 3000 | 0.6681 | 0.82496 |
| 44114 | 3150 | 0.66438 | 0.66945 |
| 46214 | 3300 | 0.69978 | 0.53155 |
| 48314 | 3450 | 0.68733 | 0.68155 |
| 50414 | 3600 | 0.70072 | 0.49136 |
| 52514 | 3750 | 0.67492 | 0.69271 |
| 54614 | 3900 | 0.68668 | 0.45129 |
| 56714 | 4050 | 0.7322 | 0.53669 |
| 58814 | 4200 | 0.74021 | 0.5689 |
| 60914 | 4350 | 0.73257 | 0.59826 |
| 63014 | 4500 | 0.68348 | 0.66731 |
| 65114 | 4650 | 0.66824 | 0.69383 |
| 67214 | 4800 | 0.6665 | 0.67079 |
| 69314 | 4950 | 0.68346 | 0.81789 |
| 71414 | 5100 | 0.63816 | 0.54264 |
| 73514 | 5250 | 0.6814 | 0.67121 |
| 75614 | 5400 | 0.65898 | 0.69796 |
| 77714 | 5550 | 0.66113 | 0.43566 |
| 79814 | 5700 | 0.64318 | 0.45021 |
| 81914 | 5850 | 0.61011 | 0.54969 |
| 84014 | 6000 | 0.69758 | 0.68926 |
| 86114 | 6150 | 0.67399 | 0.72864 |
| 88214 | 6300 | 0.69336 | 0.66322 |
| 90314 | 6450 | 0.6729 | 0.54838 |
| 92414 | 6600 | 0.65774 | 0.69101 |
| 94514 | 6750 | 0.71895 | 0.68442 |
| 96614 | 6900 | 0.62703 | 0.68578 |
| 98714 | 7050 | 0.62543 | 0.65131 |
| 100814 | 7200 | 0.61961 | 0.65541 |
| 102914 | 7350 | 0.6803 | 0.81462 |
| 105014 | 7500 | 0.66704 | 0.66971 |
| 107114 | 7650 | 0.64504 | 0.73113 |
| 109214 | 7800 | 0.64513 | 0.82032 |
| 111314 | 7950 | 0.64988 | 0.67462 |
| 113414 | 8100 | 0.61875 | 0.76395 |
| 115514 | 8250 | 0.62463 | 0.62333 |
| 117614 | 8400 | 0.634 | 0.81355 |
| 119714 | 8550 | 0.63981 | 0.81845 |
| 121814 | 8700 | 0.61469 | 0.69767 |
| 123914 | 8850 | 0.66445 | 0.68625 |
| 126014 | 9000 | 0.63237 | 0.72223 |
| 128114 | 9150 | 0.632 | 0.69106 |
| 130214 | 9300 | 0.62005 | 0.73272 |
| 132314 | 9450 | 0.63319 | 0.81521 |
| 134414 | 9600 | 0.6179 | 0.81856 |
| 136514 | 9750 | 0.65362 | 0.81831 |
| 138614 | 9900 | 0.64937 | 0.74046 |
| 140714 | 10050 | 0.6364 | 0.74538 |
| 142814 | 10200 | 0.64748 | 0.82794 |
| 144914 | 10350 | 0.6316 | 0.81946 |
| 147014 | 10500 | 0.64964 | 0.82205 |
| 149114 | 10650 | 0.63968 | 0.56342 |
| 151214 | 10800 | 0.66871 | 0.75286 |
| 153314 | 10950 | 0.68266 | 0.8111 |
| 155414 | 11100 | 0.63794 | 0.8286 |
| 157514 | 11250 | 0.65883 | 0.68637 |
| 159614 | 11400 | 0.62763 | 0.73521 |
| 161714 | 11550 | 0.66701 | 0.71431 |
| 163814 | 11700 | 0.65673 | 0.72907 |
| 165914 | 11850 | 0.63799 | 0.71528 |
| 168014 | 12000 | 0.65496 | 0.63858 |
| 170114 | 12150 | 0.62403 | 0.63614 |
| 172214 | 12300 | 0.63304 | 0.6464 |
| 174314 | 12450 | 0.61461 | 0.73405 |
| 176414 | 12600 | 0.65593 | 0.73316 |
| 178514 | 12750 | 0.62791 | 0.82708 |
| 180614 | 12900 | 0.65382 | 0.81697 |
| 182714 | 13050 | 0.63926 | 0.70799 |
| 184814 | 13200 | 0.63984 | 0.81674 |
| 186914 | 13350 | 0.62255 | 0.71468 |
| 189014 | 13500 | 0.64608 | 0.83087 |
| 191114 | 13650 | 0.6203 | 0.73726 |
| 193214 | 13800 | 0.5805 | 0.82117 |
| 195314 | 13950 | 0.63321 | 0.69743 |
| 197414 | 14100 | 0.62872 | 0.82704 |
| 199514 | 14250 | 0.60039 | 0.70246 |
| 201614 | 14400 | 0.62713 | 0.73239 |
| 203714 | 14550 | 0.60706 | 0.82366 |
| 205814 | 14700 | 0.57793 | 0.81516 |
| 207914 | 14850 | 0.60697 | 0.83232 |

</details>
