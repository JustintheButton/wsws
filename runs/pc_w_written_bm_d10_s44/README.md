# pc_w_written_bm_d10_s44

State: **completed**. Record made 2026-11-23 00:17:02 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_bm_d10_s44

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | bm_d10_s44.md |
| reply file sha256 | a930eb90ac5c79fc5d965dfe7197e33cb5b46f685e78aa1092ef17544b898804 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 53 / 53 / 56994048 |
| written on top of | random_init |
| largest written value | 2.7737 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12522 (after 5 steps) |
| best score | 0.39318 (after 39905 steps) |
| mean of the last 10 evaluations | 0.31669 |
| lowest of the last 10 evaluations | 0.2878 |
| last evaluation | 0.32363 (after 207905 steps) |
| score from training start positions, last evaluation | 0.20551 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0314 / 8.6865e-05 |
| validation loss, first / lowest / last | 1.0279 / 0.02472 / 0.15567 |
| action error of the sampling diagnostic, last | 65.884 |
| largest gradient norm | 4.6208 |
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
| started | 2026-11-22 09:14:02 UTC |
| ended | 2026-11-22 23:59:55 UTC |
| wall-clock time (hours) | 14.765 |
| of which training steps | 9.8173 |
| of which rollouts | 3.4295 |
| of which validation | 0.46976 |
| of which sampling diagnostic | 0.98869 |
| of which checkpoints | 0.037488 |
| in no phase (start-up, pauses, restarts) | 0.021742 |
| steps per second while training | 5.9419 |
| seconds per rollout | 123.46 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_bm_d10_s44 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_bm_d10_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 1.0236 1.0317 1.0328 1.0374 1.0314 1.0348 1.0151 1.018 1.0229 1.0239 |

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
- [bm_d10_s44.md](bm_d10_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.12522 | 0.17383 |
| 2105 | 420 | 0.20286 | 0.19896 |
| 4205 | 840 | 0.22168 | 0.39073 |
| 6305 | 1260 | 0.21387 | 0.17106 |
| 8405 | 1680 | 0.20545 | 0.12318 |
| 10505 | 2100 | 0.22853 | 0.12891 |
| 12605 | 2520 | 0.25674 | 0.2461 |
| 14705 | 2940 | 0.24819 | 0.28311 |
| 16805 | 3360 | 0.28387 | 0.16856 |
| 18905 | 3780 | 0.29419 | 0.25611 |
| 21005 | 4200 | 0.32598 | 0.27211 |
| 23105 | 4620 | 0.31342 | 0.24416 |
| 25205 | 5040 | 0.32018 | 0.35539 |
| 27305 | 5460 | 0.31794 | 0.34155 |
| 29405 | 5880 | 0.33662 | 0.27945 |
| 31505 | 6300 | 0.36319 | 0.29097 |
| 33605 | 6720 | 0.34659 | 0.24458 |
| 35705 | 7140 | 0.31329 | 0.2757 |
| 37805 | 7560 | 0.37502 | 0.27947 |
| 39905 | 7980 | 0.39318 | 0.26874 |
| 42005 | 8400 | 0.37147 | 0.32394 |
| 44105 | 8820 | 0.37304 | 0.32789 |
| 46205 | 9240 | 0.3531 | 0.29679 |
| 48305 | 9660 | 0.35856 | 0.17555 |
| 50405 | 10080 | 0.36546 | 0.3179 |
| 52505 | 10500 | 0.35032 | 0.31955 |
| 54605 | 10920 | 0.35824 | 0.28086 |
| 56705 | 11340 | 0.38253 | 0.32818 |
| 58805 | 11760 | 0.35922 | 0.30768 |
| 60905 | 12180 | 0.36813 | 0.224 |
| 63005 | 12600 | 0.37458 | 0.32852 |
| 65105 | 13020 | 0.36054 | 0.38211 |
| 67205 | 13440 | 0.34098 | 0.31829 |
| 69305 | 13860 | 0.36491 | 0.29235 |
| 71405 | 14280 | 0.36843 | 0.31976 |
| 73505 | 14700 | 0.35851 | 0.29794 |
| 75605 | 15120 | 0.36115 | 0.34024 |
| 77705 | 15540 | 0.38014 | 0.33928 |
| 79805 | 15960 | 0.3556 | 0.3196 |
| 81905 | 16380 | 0.36211 | 0.3157 |
| 84005 | 16800 | 0.32739 | 0.32048 |
| 86105 | 17220 | 0.34935 | 0.23973 |
| 88205 | 17640 | 0.36128 | 0.23255 |
| 90305 | 18060 | 0.35144 | 0.24153 |
| 92405 | 18480 | 0.3436 | 0.33902 |
| 94505 | 18900 | 0.33818 | 0.33882 |
| 96605 | 19320 | 0.35405 | 0.31651 |
| 98705 | 19740 | 0.32942 | 0.29132 |
| 100805 | 20160 | 0.34324 | 0.32497 |
| 102905 | 20580 | 0.34132 | 0.31673 |
| 105005 | 21000 | 0.33941 | 0.27191 |
| 107105 | 21420 | 0.34634 | 0.38319 |
| 109205 | 21840 | 0.35705 | 0.33017 |
| 111305 | 22260 | 0.34715 | 0.33216 |
| 113405 | 22680 | 0.34855 | 0.30144 |
| 115505 | 23100 | 0.34214 | 0.31831 |
| 117605 | 23520 | 0.33882 | 0.3095 |
| 119705 | 23940 | 0.3248 | 0.314 |
| 121805 | 24360 | 0.29476 | 0.30248 |
| 123905 | 24780 | 0.30253 | 0.3183 |
| 126005 | 25200 | 0.32285 | 0.29357 |
| 128105 | 25620 | 0.32799 | 0.30487 |
| 130205 | 26040 | 0.31366 | 0.23968 |
| 132305 | 26460 | 0.32423 | 0.29969 |
| 134405 | 26880 | 0.31749 | 0.20001 |
| 136505 | 27300 | 0.32075 | 0.2273 |
| 138605 | 27720 | 0.30272 | 0.24404 |
| 140705 | 28140 | 0.34246 | 0.31486 |
| 142805 | 28560 | 0.30909 | 0.19989 |
| 144905 | 28980 | 0.30286 | 0.2185 |
| 147005 | 29400 | 0.31968 | 0.31475 |
| 149105 | 29820 | 0.33875 | 0.20818 |
| 151205 | 30240 | 0.32308 | 0.30312 |
| 153305 | 30660 | 0.31214 | 0.21692 |
| 155405 | 31080 | 0.33295 | 0.23984 |
| 157505 | 31500 | 0.32394 | 0.23969 |
| 159605 | 31920 | 0.32938 | 0.30584 |
| 161705 | 32340 | 0.32067 | 0.19965 |
| 163805 | 32760 | 0.31069 | 0.23872 |
| 165905 | 33180 | 0.30827 | 0.30987 |
| 168005 | 33600 | 0.31452 | 0.23371 |
| 170105 | 34020 | 0.32961 | 0.24808 |
| 172205 | 34440 | 0.30832 | 0.24834 |
| 174305 | 34860 | 0.27788 | 0.20047 |
| 176405 | 35280 | 0.30707 | 0.20331 |
| 178505 | 35700 | 0.30718 | 0.20556 |
| 180605 | 36120 | 0.30682 | 0.24898 |
| 182705 | 36540 | 0.28583 | 0.23707 |
| 184805 | 36960 | 0.30444 | 0.24931 |
| 186905 | 37380 | 0.29345 | 0.24374 |
| 189005 | 37800 | 0.31099 | 0.2078 |
| 191105 | 38220 | 0.2878 | 0.24235 |
| 193205 | 38640 | 0.31372 | 0.20488 |
| 195305 | 39060 | 0.31629 | 0.24266 |
| 197405 | 39480 | 0.29991 | 0.20547 |
| 199505 | 39900 | 0.35023 | 0.20874 |
| 201605 | 40320 | 0.31867 | 0.20425 |
| 203705 | 40740 | 0.3163 | 0.20685 |
| 205805 | 41160 | 0.32936 | 0.20431 |
| 207905 | 41580 | 0.32363 | 0.20551 |

</details>
