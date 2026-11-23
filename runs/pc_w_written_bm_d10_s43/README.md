# pc_w_written_bm_d10_s43

State: **completed**. Record made 2026-11-23 00:17:00 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_bm_d10_s43

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | bm_d10_s43.md |
| reply file sha256 | 28d99a5ab1cdbf68e5736fb030706a26953949d3ee4a6a564e07d0cc03daffd2 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 50 / 50 / 56731392 |
| written on top of | random_init |
| largest written value | 1 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11628 (after 5 steps) |
| best score | 0.36447 (after 50405 steps) |
| mean of the last 10 evaluations | 0.30736 |
| lowest of the last 10 evaluations | 0.28789 |
| last evaluation | 0.29289 (after 207905 steps) |
| score from training start positions, last evaluation | 0.24402 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0013 / 4.3968e-05 |
| validation loss, first / lowest / last | 0.99696 / 0.026432 / 0.16968 |
| action error of the sampling diagnostic, last | 5.4156 |
| largest gradient norm | 4.6954 |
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
| started | 2026-11-22 09:07:00 UTC |
| ended | 2026-11-22 23:47:57 UTC |
| wall-clock time (hours) | 14.682 |
| of which training steps | 9.7012 |
| of which rollouts | 3.5119 |
| of which validation | 0.45067 |
| of which sampling diagnostic | 0.95932 |
| of which checkpoints | 0.037485 |
| in no phase (start-up, pauses, restarts) | 0.021925 |
| steps per second while training | 6.013 |
| seconds per rollout | 126.43 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_bm_d10_s43 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_bm_d10_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.99843 1.0055 1.0045 0.99717 1.001 0.99029 0.9892 1.005 0.98159 0.98875 |

## Overrides on the command line

```
- training.seed=43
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
- [bm_d10_s43.md](bm_d10_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.11628 | 0.16409 |
| 2105 | 420 | 0.15598 | 0.2844 |
| 4205 | 840 | 0.21373 | 0.13441 |
| 6305 | 1260 | 0.28508 | 0.21874 |
| 8405 | 1680 | 0.29119 | 0.32898 |
| 10505 | 2100 | 0.25885 | 0.2073 |
| 12605 | 2520 | 0.28177 | 0.39845 |
| 14705 | 2940 | 0.28209 | 0.3781 |
| 16805 | 3360 | 0.31627 | 0.40141 |
| 18905 | 3780 | 0.31009 | 0.22176 |
| 21005 | 4200 | 0.31063 | 0.39911 |
| 23105 | 4620 | 0.34603 | 0.40178 |
| 25205 | 5040 | 0.32239 | 0.32566 |
| 27305 | 5460 | 0.3137 | 0.34173 |
| 29405 | 5880 | 0.32559 | 0.35291 |
| 31505 | 6300 | 0.34167 | 0.37227 |
| 33605 | 6720 | 0.30461 | 0.40375 |
| 35705 | 7140 | 0.30964 | 0.23425 |
| 37805 | 7560 | 0.31817 | 0.38461 |
| 39905 | 7980 | 0.33192 | 0.40132 |
| 42005 | 8400 | 0.32447 | 0.40811 |
| 44105 | 8820 | 0.33582 | 0.40833 |
| 46205 | 9240 | 0.31368 | 0.3963 |
| 48305 | 9660 | 0.3097 | 0.23621 |
| 50405 | 10080 | 0.36447 | 0.4018 |
| 52505 | 10500 | 0.32667 | 0.24815 |
| 54605 | 10920 | 0.33379 | 0.40654 |
| 56705 | 11340 | 0.31927 | 0.39362 |
| 58805 | 11760 | 0.35961 | 0.39023 |
| 60905 | 12180 | 0.31373 | 0.23071 |
| 63005 | 12600 | 0.35247 | 0.23698 |
| 65105 | 13020 | 0.33451 | 0.40626 |
| 67205 | 13440 | 0.33121 | 0.23335 |
| 69305 | 13860 | 0.31955 | 0.25566 |
| 71405 | 14280 | 0.32551 | 0.41172 |
| 73505 | 14700 | 0.27756 | 0.40508 |
| 75605 | 15120 | 0.32278 | 0.23919 |
| 77705 | 15540 | 0.34417 | 0.24281 |
| 79805 | 15960 | 0.3188 | 0.24191 |
| 81905 | 16380 | 0.31659 | 0.23514 |
| 84005 | 16800 | 0.3274 | 0.3915 |
| 86105 | 17220 | 0.32685 | 0.24542 |
| 88205 | 17640 | 0.32935 | 0.31838 |
| 90305 | 18060 | 0.33192 | 0.23966 |
| 92405 | 18480 | 0.3576 | 0.24423 |
| 94505 | 18900 | 0.3088 | 0.23354 |
| 96605 | 19320 | 0.32711 | 0.21904 |
| 98705 | 19740 | 0.3255 | 0.24682 |
| 100805 | 20160 | 0.31667 | 0.24848 |
| 102905 | 20580 | 0.32815 | 0.24867 |
| 105005 | 21000 | 0.32598 | 0.23455 |
| 107105 | 21420 | 0.32525 | 0.24415 |
| 109205 | 21840 | 0.32656 | 0.2503 |
| 111305 | 22260 | 0.31922 | 0.24693 |
| 113405 | 22680 | 0.31819 | 0.2487 |
| 115505 | 23100 | 0.32881 | 0.24374 |
| 117605 | 23520 | 0.34698 | 0.24933 |
| 119705 | 23940 | 0.32511 | 0.24674 |
| 121805 | 24360 | 0.30412 | 0.24935 |
| 123905 | 24780 | 0.32709 | 0.24126 |
| 126005 | 25200 | 0.32151 | 0.24815 |
| 128105 | 25620 | 0.30125 | 0.24486 |
| 130205 | 26040 | 0.30363 | 0.2518 |
| 132305 | 26460 | 0.32269 | 0.24621 |
| 134405 | 26880 | 0.32278 | 0.24067 |
| 136505 | 27300 | 0.32765 | 0.2438 |
| 138605 | 27720 | 0.33125 | 0.24086 |
| 140705 | 28140 | 0.32602 | 0.23996 |
| 142805 | 28560 | 0.32239 | 0.22953 |
| 144905 | 28980 | 0.32657 | 0.25009 |
| 147005 | 29400 | 0.32672 | 0.23803 |
| 149105 | 29820 | 0.32741 | 0.2453 |
| 151205 | 30240 | 0.31904 | 0.24843 |
| 153305 | 30660 | 0.32665 | 0.24909 |
| 155405 | 31080 | 0.3246 | 0.24778 |
| 157505 | 31500 | 0.32812 | 0.24314 |
| 159605 | 31920 | 0.33072 | 0.24299 |
| 161705 | 32340 | 0.32605 | 0.22984 |
| 163805 | 32760 | 0.33608 | 0.19785 |
| 165905 | 33180 | 0.33154 | 0.1979 |
| 168005 | 33600 | 0.33737 | 0.19777 |
| 170105 | 34020 | 0.33751 | 0.24731 |
| 172205 | 34440 | 0.33675 | 0.25674 |
| 174305 | 34860 | 0.33671 | 0.19707 |
| 176405 | 35280 | 0.33177 | 0.19724 |
| 178505 | 35700 | 0.33811 | 0.24835 |
| 180605 | 36120 | 0.33456 | 0.24567 |
| 182705 | 36540 | 0.31916 | 0.19154 |
| 184805 | 36960 | 0.31958 | 0.1931 |
| 186905 | 37380 | 0.33956 | 0.2505 |
| 189005 | 37800 | 0.31974 | 0.24675 |
| 191105 | 38220 | 0.31326 | 0.19643 |
| 193205 | 38640 | 0.31337 | 0.24829 |
| 195305 | 39060 | 0.31875 | 0.25355 |
| 197405 | 39480 | 0.31621 | 0.25827 |
| 199505 | 39900 | 0.30442 | 0.25174 |
| 201605 | 40320 | 0.30783 | 0.24426 |
| 203705 | 40740 | 0.28789 | 0.24364 |
| 205805 | 41160 | 0.29921 | 0.25159 |
| 207905 | 41580 | 0.29289 | 0.24402 |

</details>
