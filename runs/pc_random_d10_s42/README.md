# pc_random_d10_s42

State: **completed**. Record made 2026-11-22 09:02:37 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_random_d10_s42

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11835 (after 5 steps) |
| best score | 0.39146 (after 8405 steps) |
| mean of the last 10 evaluations | 0.27976 |
| lowest of the last 10 evaluations | 0.25653 |
| last evaluation | 0.27124 (after 207905 steps) |
| score from training start positions, last evaluation | 0.25649 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0519 / 1.3207e-05 |
| validation loss, first / lowest / last | 1.0441 / 0.02529 / 0.15794 |
| action error of the sampling diagnostic, last | 0.014059 |
| largest gradient norm | 4.4267 |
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
| started | 2026-11-21 19:20:20 UTC |
| ended | 2026-11-22 08:25:42 UTC |
| wall-clock time (hours) | 13.089 |
| of which training steps | 9.1837 |
| of which rollouts | 2.4832 |
| of which validation | 0.431 |
| of which sampling diagnostic | 0.9281 |
| of which checkpoints | 0.04175 |
| in no phase (start-up, pauses, restarts) | 0.021676 |
| steps per second while training | 6.3519 |
| seconds per rollout | 89.395 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_random_d10_s42 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_random_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 1.0511 1.0479 1.0506 1.0579 1.052 1.0437 1.029 1.0183 1.0218 1.0236 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.11835 | 0.22747 |
| 2105 | 420 | 0.23447 | 0.18326 |
| 4205 | 840 | 0.29364 | 0.27567 |
| 6305 | 1260 | 0.37238 | 0.253 |
| 8405 | 1680 | 0.39146 | 0.32757 |
| 10505 | 2100 | 0.38356 | 0.44763 |
| 12605 | 2520 | 0.36123 | 0.42673 |
| 14705 | 2940 | 0.33536 | 0.33126 |
| 16805 | 3360 | 0.38444 | 0.34246 |
| 18905 | 3780 | 0.35073 | 0.32927 |
| 21005 | 4200 | 0.33815 | 0.35413 |
| 23105 | 4620 | 0.3113 | 0.34454 |
| 25205 | 5040 | 0.35989 | 0.33209 |
| 27305 | 5460 | 0.34761 | 0.34973 |
| 29405 | 5880 | 0.35484 | 0.39277 |
| 31505 | 6300 | 0.33287 | 0.36453 |
| 33605 | 6720 | 0.34803 | 0.33285 |
| 35705 | 7140 | 0.33004 | 0.31446 |
| 37805 | 7560 | 0.32907 | 0.34112 |
| 39905 | 7980 | 0.34414 | 0.32995 |
| 42005 | 8400 | 0.31853 | 0.33275 |
| 44105 | 8820 | 0.3314 | 0.37666 |
| 46205 | 9240 | 0.34538 | 0.33832 |
| 48305 | 9660 | 0.31628 | 0.41526 |
| 50405 | 10080 | 0.32365 | 0.31056 |
| 52505 | 10500 | 0.33833 | 0.31903 |
| 54605 | 10920 | 0.28419 | 0.25955 |
| 56705 | 11340 | 0.3051 | 0.31478 |
| 58805 | 11760 | 0.30719 | 0.36186 |
| 60905 | 12180 | 0.31007 | 0.31692 |
| 63005 | 12600 | 0.31902 | 0.33144 |
| 65105 | 13020 | 0.30369 | 0.33384 |
| 67205 | 13440 | 0.30375 | 0.26407 |
| 69305 | 13860 | 0.30187 | 0.31945 |
| 71405 | 14280 | 0.32001 | 0.31458 |
| 73505 | 14700 | 0.29989 | 0.25073 |
| 75605 | 15120 | 0.30276 | 0.3235 |
| 77705 | 15540 | 0.32308 | 0.26536 |
| 79805 | 15960 | 0.31382 | 0.32432 |
| 81905 | 16380 | 0.30906 | 0.31778 |
| 84005 | 16800 | 0.30123 | 0.30119 |
| 86105 | 17220 | 0.34474 | 0.33119 |
| 88205 | 17640 | 0.29855 | 0.32967 |
| 90305 | 18060 | 0.30179 | 0.32547 |
| 92405 | 18480 | 0.29831 | 0.3264 |
| 94505 | 18900 | 0.31496 | 0.32989 |
| 96605 | 19320 | 0.32083 | 0.29691 |
| 98705 | 19740 | 0.30212 | 0.32356 |
| 100805 | 20160 | 0.3266 | 0.31652 |
| 102905 | 20580 | 0.31577 | 0.31988 |
| 105005 | 21000 | 0.31861 | 0.31057 |
| 107105 | 21420 | 0.33606 | 0.30443 |
| 109205 | 21840 | 0.28586 | 0.32337 |
| 111305 | 22260 | 0.28391 | 0.32034 |
| 113405 | 22680 | 0.30675 | 0.3492 |
| 115505 | 23100 | 0.29053 | 0.33127 |
| 117605 | 23520 | 0.30212 | 0.31592 |
| 119705 | 23940 | 0.31801 | 0.33064 |
| 121805 | 24360 | 0.29585 | 0.25319 |
| 123905 | 24780 | 0.31867 | 0.30062 |
| 126005 | 25200 | 0.28847 | 0.34206 |
| 128105 | 25620 | 0.30616 | 0.32754 |
| 130205 | 26040 | 0.30383 | 0.32439 |
| 132305 | 26460 | 0.3162 | 0.3304 |
| 134405 | 26880 | 0.31448 | 0.31944 |
| 136505 | 27300 | 0.31864 | 0.33855 |
| 138605 | 27720 | 0.32933 | 0.25972 |
| 140705 | 28140 | 0.33208 | 0.39088 |
| 142805 | 28560 | 0.31161 | 0.32781 |
| 144905 | 28980 | 0.33015 | 0.33584 |
| 147005 | 29400 | 0.33186 | 0.26167 |
| 149105 | 29820 | 0.32521 | 0.32902 |
| 151205 | 30240 | 0.31838 | 0.33467 |
| 153305 | 30660 | 0.3165 | 0.34014 |
| 155405 | 31080 | 0.3163 | 0.32549 |
| 157505 | 31500 | 0.32799 | 0.34903 |
| 159605 | 31920 | 0.30732 | 0.35467 |
| 161705 | 32340 | 0.30011 | 0.3392 |
| 163805 | 32760 | 0.31448 | 0.33456 |
| 165905 | 33180 | 0.30963 | 0.33218 |
| 168005 | 33600 | 0.29995 | 0.34474 |
| 170105 | 34020 | 0.30509 | 0.39851 |
| 172205 | 34440 | 0.32504 | 0.42364 |
| 174305 | 34860 | 0.30593 | 0.41443 |
| 176405 | 35280 | 0.30959 | 0.41452 |
| 178505 | 35700 | 0.30906 | 0.33878 |
| 180605 | 36120 | 0.28935 | 0.34035 |
| 182705 | 36540 | 0.30415 | 0.4146 |
| 184805 | 36960 | 0.28799 | 0.25771 |
| 186905 | 37380 | 0.29086 | 0.25794 |
| 189005 | 37800 | 0.299 | 0.33768 |
| 191105 | 38220 | 0.29816 | 0.25469 |
| 193205 | 38640 | 0.28511 | 0.30616 |
| 195305 | 39060 | 0.29057 | 0.25679 |
| 197405 | 39480 | 0.28367 | 0.25667 |
| 199505 | 39900 | 0.25873 | 0.25637 |
| 201605 | 40320 | 0.27287 | 0.2566 |
| 203705 | 40740 | 0.28173 | 0.25707 |
| 205805 | 41160 | 0.25653 | 0.25667 |
| 207905 | 41580 | 0.27124 | 0.25649 |

</details>
