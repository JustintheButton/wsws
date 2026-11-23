# pc_w_written_am_d10_s44

State: **completed**. Record made 2026-11-23 12:56:43 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_am_d10_s44

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | am_d10_s44.md |
| reply file sha256 | 6212a3a9c54de584ea2e28b5e03bd5e9600502f67ff0244202f35a0bffae622c |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 74 / 74 / 60415744 |
| written on top of | random_init |
| largest written value | 2.7949 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12555 (after 5 steps) |
| best score | 0.35559 (after 56705 steps) |
| mean of the last 10 evaluations | 0.262 |
| lowest of the last 10 evaluations | 0.23694 |
| last evaluation | 0.27068 (after 207905 steps) |
| score from training start positions, last evaluation | 0.16709 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0313 / 7.3872e-05 |
| validation loss, first / lowest / last | 1.0277 / 0.026016 / 0.15568 |
| action error of the sampling diagnostic, last | 64.957 |
| largest gradient norm | 4.5699 |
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
| started | 2026-11-23 00:00:21 UTC |
| ended | 2026-11-23 12:54:03 UTC |
| wall-clock time (hours) | 12.895 |
| of which training steps | 8.5604 |
| of which rollouts | 3.0208 |
| of which validation | 0.40168 |
| of which sampling diagnostic | 0.85245 |
| of which checkpoints | 0.038487 |
| in no phase (start-up, pauses, restarts) | 0.021214 |
| steps per second while training | 6.8143 |
| seconds per rollout | 108.75 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_am_d10_s44 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_am_d10_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 1.0236 1.0317 1.0327 1.0373 1.0313 1.0345 1.0147 1.0174 1.0222 1.0234 |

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
- [am_d10_s44.md](am_d10_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.12555 | 0.17389 |
| 2105 | 420 | 0.17953 | 0.1757 |
| 4205 | 840 | 0.22744 | 0.38902 |
| 6305 | 1260 | 0.17604 | 0.15795 |
| 8405 | 1680 | 0.20527 | 0.12246 |
| 10505 | 2100 | 0.25013 | 0.15146 |
| 12605 | 2520 | 0.26633 | 0.22343 |
| 14705 | 2940 | 0.3025 | 0.27857 |
| 16805 | 3360 | 0.28171 | 0.24068 |
| 18905 | 3780 | 0.27192 | 0.22358 |
| 21005 | 4200 | 0.30857 | 0.22608 |
| 23105 | 4620 | 0.28762 | 0.21971 |
| 25205 | 5040 | 0.31313 | 0.23563 |
| 27305 | 5460 | 0.30796 | 0.16211 |
| 29405 | 5880 | 0.31285 | 0.21824 |
| 31505 | 6300 | 0.30187 | 0.24289 |
| 33605 | 6720 | 0.32623 | 0.16997 |
| 35705 | 7140 | 0.33859 | 0.23479 |
| 37805 | 7560 | 0.33694 | 0.21949 |
| 39905 | 7980 | 0.31778 | 0.20688 |
| 42005 | 8400 | 0.33062 | 0.24032 |
| 44105 | 8820 | 0.30384 | 0.24466 |
| 46205 | 9240 | 0.30882 | 0.22738 |
| 48305 | 9660 | 0.33166 | 0.23691 |
| 50405 | 10080 | 0.33078 | 0.24821 |
| 52505 | 10500 | 0.3107 | 0.23456 |
| 54605 | 10920 | 0.32941 | 0.21918 |
| 56705 | 11340 | 0.35559 | 0.15151 |
| 58805 | 11760 | 0.29195 | 0.2334 |
| 60905 | 12180 | 0.30196 | 0.23587 |
| 63005 | 12600 | 0.2968 | 0.24619 |
| 65105 | 13020 | 0.31096 | 0.15703 |
| 67205 | 13440 | 0.32694 | 0.24001 |
| 69305 | 13860 | 0.32748 | 0.16582 |
| 71405 | 14280 | 0.31349 | 0.22566 |
| 73505 | 14700 | 0.30657 | 0.25141 |
| 75605 | 15120 | 0.30657 | 0.18635 |
| 77705 | 15540 | 0.29847 | 0.18707 |
| 79805 | 15960 | 0.30245 | 0.25368 |
| 81905 | 16380 | 0.30449 | 0.22929 |
| 84005 | 16800 | 0.28871 | 0.21637 |
| 86105 | 17220 | 0.31108 | 0.18466 |
| 88205 | 17640 | 0.3258 | 0.24515 |
| 90305 | 18060 | 0.29551 | 0.24492 |
| 92405 | 18480 | 0.2949 | 0.24287 |
| 94505 | 18900 | 0.30343 | 0.23743 |
| 96605 | 19320 | 0.27021 | 0.25143 |
| 98705 | 19740 | 0.29965 | 0.25398 |
| 100805 | 20160 | 0.30312 | 0.23728 |
| 102905 | 20580 | 0.29145 | 0.24896 |
| 105005 | 21000 | 0.29408 | 0.23547 |
| 107105 | 21420 | 0.29611 | 0.23877 |
| 109205 | 21840 | 0.28346 | 0.26067 |
| 111305 | 22260 | 0.29814 | 0.23612 |
| 113405 | 22680 | 0.28729 | 0.23511 |
| 115505 | 23100 | 0.30822 | 0.23703 |
| 117605 | 23520 | 0.2937 | 0.23728 |
| 119705 | 23940 | 0.29009 | 0.23179 |
| 121805 | 24360 | 0.31433 | 0.23033 |
| 123905 | 24780 | 0.27752 | 0.24456 |
| 126005 | 25200 | 0.27125 | 0.24945 |
| 128105 | 25620 | 0.29206 | 0.25551 |
| 130205 | 26040 | 0.31756 | 0.2499 |
| 132305 | 26460 | 0.29498 | 0.23343 |
| 134405 | 26880 | 0.2751 | 0.25603 |
| 136505 | 27300 | 0.30074 | 0.2362 |
| 138605 | 27720 | 0.31064 | 0.19 |
| 140705 | 28140 | 0.2424 | 0.20296 |
| 142805 | 28560 | 0.27176 | 0.18495 |
| 144905 | 28980 | 0.26736 | 0.18601 |
| 147005 | 29400 | 0.25493 | 0.25 |
| 149105 | 29820 | 0.24476 | 0.20318 |
| 151205 | 30240 | 0.28379 | 0.19153 |
| 153305 | 30660 | 0.27172 | 0.22581 |
| 155405 | 31080 | 0.24781 | 0.19564 |
| 157505 | 31500 | 0.28495 | 0.23043 |
| 159605 | 31920 | 0.26942 | 0.19785 |
| 161705 | 32340 | 0.26552 | 0.22245 |
| 163805 | 32760 | 0.24697 | 0.25281 |
| 165905 | 33180 | 0.2483 | 0.19954 |
| 168005 | 33600 | 0.25158 | 0.18992 |
| 170105 | 34020 | 0.25023 | 0.18282 |
| 172205 | 34440 | 0.24845 | 0.249 |
| 174305 | 34860 | 0.2462 | 0.19535 |
| 176405 | 35280 | 0.23259 | 0.18874 |
| 178505 | 35700 | 0.25658 | 0.19452 |
| 180605 | 36120 | 0.23665 | 0.19022 |
| 182705 | 36540 | 0.23678 | 0.18706 |
| 184805 | 36960 | 0.23713 | 0.1947 |
| 186905 | 37380 | 0.24356 | 0.17871 |
| 189005 | 37800 | 0.23694 | 0.17966 |
| 191105 | 38220 | 0.25592 | 0.18008 |
| 193205 | 38640 | 0.25812 | 0.17021 |
| 195305 | 39060 | 0.26899 | 0.17686 |
| 197405 | 39480 | 0.26446 | 0.17424 |
| 199505 | 39900 | 0.27087 | 0.17124 |
| 201605 | 40320 | 0.25835 | 0.17136 |
| 203705 | 40740 | 0.2643 | 0.17307 |
| 205805 | 41160 | 0.27137 | 0.1751 |
| 207905 | 41580 | 0.27068 | 0.16709 |

</details>
