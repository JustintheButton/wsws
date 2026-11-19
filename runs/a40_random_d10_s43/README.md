# a40_random_d10_s43

State: **completed**. Record made 2026-11-19 09:08:40 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d10_s43

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 10 |
| training seed | 43 |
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
| score at the first evaluation | 0.11253 (after 5 steps) |
| best score | 0.38647 (after 33605 steps) |
| mean of the last 10 evaluations | 0.31705 |
| lowest of the last 10 evaluations | 0.3066 |
| last evaluation | 0.31191 (after 207905 steps) |
| score from training start positions, last evaluation | 0.33095 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.0006 / 1.4478e-05 |
| validation loss, first / lowest / last | 0.99168 / 0.024737 / 0.16273 |
| action error of the sampling diagnostic, last | 5.3631 |
| largest gradient norm | 5.5625 |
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
| started | 2026-11-17 12:38:08 UTC |
| ended | 2026-11-19 04:17:16 UTC |
| wall-clock time (hours) | 39.652 |
| of which training steps | 25.527 |
| of which rollouts | 9.7288 |
| of which validation | 1.3375 |
| of which sampling diagnostic | 2.839 |
| of which checkpoints | 0.14526 |
| in no phase (start-up, pauses, restarts) | 0.074628 |
| steps per second while training | 2.2851 |
| seconds per rollout | 350.24 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d10_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d10_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.99838 1.0054 1.0039 0.9955 0.99987 0.98511 0.98133 0.9947 0.9685 0.97828 |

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
| 5 | 0 | 0.11253 | 0.15857 |
| 2105 | 420 | 0.23819 | 0.21454 |
| 4205 | 840 | 0.30424 | 0.22588 |
| 6305 | 1260 | 0.32916 | 0.24211 |
| 8405 | 1680 | 0.36784 | 0.29534 |
| 10505 | 2100 | 0.38196 | 0.24609 |
| 12605 | 2520 | 0.35925 | 0.28682 |
| 14705 | 2940 | 0.35552 | 0.30318 |
| 16805 | 3360 | 0.33512 | 0.31038 |
| 18905 | 3780 | 0.383 | 0.30757 |
| 21005 | 4200 | 0.36679 | 0.30752 |
| 23105 | 4620 | 0.37559 | 0.31442 |
| 25205 | 5040 | 0.3635 | 0.31835 |
| 27305 | 5460 | 0.36027 | 0.31957 |
| 29405 | 5880 | 0.35455 | 0.32722 |
| 31505 | 6300 | 0.37863 | 0.29703 |
| 33605 | 6720 | 0.38647 | 0.32602 |
| 35705 | 7140 | 0.35713 | 0.32718 |
| 37805 | 7560 | 0.34073 | 0.33692 |
| 39905 | 7980 | 0.3658 | 0.32695 |
| 42005 | 8400 | 0.3341 | 0.32839 |
| 44105 | 8820 | 0.37277 | 0.33036 |
| 46205 | 9240 | 0.37486 | 0.33458 |
| 48305 | 9660 | 0.31779 | 0.31942 |
| 50405 | 10080 | 0.3361 | 0.31236 |
| 52505 | 10500 | 0.35256 | 0.32387 |
| 54605 | 10920 | 0.32408 | 0.31045 |
| 56705 | 11340 | 0.32371 | 0.32252 |
| 58805 | 11760 | 0.34504 | 0.31788 |
| 60905 | 12180 | 0.2937 | 0.311 |
| 63005 | 12600 | 0.32177 | 0.30792 |
| 65105 | 13020 | 0.29718 | 0.32066 |
| 67205 | 13440 | 0.31322 | 0.31043 |
| 69305 | 13860 | 0.31502 | 0.30769 |
| 71405 | 14280 | 0.32538 | 0.32009 |
| 73505 | 14700 | 0.31332 | 0.31132 |
| 75605 | 15120 | 0.30446 | 0.31204 |
| 77705 | 15540 | 0.32552 | 0.30466 |
| 79805 | 15960 | 0.33288 | 0.2995 |
| 81905 | 16380 | 0.31484 | 0.30782 |
| 84005 | 16800 | 0.3164 | 0.31661 |
| 86105 | 17220 | 0.2966 | 0.31142 |
| 88205 | 17640 | 0.30349 | 0.39146 |
| 90305 | 18060 | 0.31096 | 0.3084 |
| 92405 | 18480 | 0.29598 | 0.31208 |
| 94505 | 18900 | 0.31693 | 0.30905 |
| 96605 | 19320 | 0.30969 | 0.31285 |
| 98705 | 19740 | 0.32306 | 0.39766 |
| 100805 | 20160 | 0.33341 | 0.31374 |
| 102905 | 20580 | 0.34169 | 0.40208 |
| 105005 | 21000 | 0.30466 | 0.30829 |
| 107105 | 21420 | 0.30543 | 0.40121 |
| 109205 | 21840 | 0.31602 | 0.39744 |
| 111305 | 22260 | 0.29014 | 0.40083 |
| 113405 | 22680 | 0.32571 | 0.38585 |
| 115505 | 23100 | 0.30216 | 0.3836 |
| 117605 | 23520 | 0.29258 | 0.40683 |
| 119705 | 23940 | 0.30305 | 0.34128 |
| 121805 | 24360 | 0.29781 | 0.37508 |
| 123905 | 24780 | 0.29055 | 0.38125 |
| 126005 | 25200 | 0.27652 | 0.3611 |
| 128105 | 25620 | 0.27901 | 0.35963 |
| 130205 | 26040 | 0.29326 | 0.39591 |
| 132305 | 26460 | 0.28949 | 0.38634 |
| 134405 | 26880 | 0.30717 | 0.33516 |
| 136505 | 27300 | 0.28605 | 0.34063 |
| 138605 | 27720 | 0.31784 | 0.33665 |
| 140705 | 28140 | 0.30451 | 0.33975 |
| 142805 | 28560 | 0.30192 | 0.33365 |
| 144905 | 28980 | 0.27679 | 0.34193 |
| 147005 | 29400 | 0.27714 | 0.34013 |
| 149105 | 29820 | 0.28923 | 0.34142 |
| 151205 | 30240 | 0.29473 | 0.33469 |
| 153305 | 30660 | 0.30035 | 0.33818 |
| 155405 | 31080 | 0.2849 | 0.33081 |
| 157505 | 31500 | 0.27663 | 0.33345 |
| 159605 | 31920 | 0.30651 | 0.33531 |
| 161705 | 32340 | 0.30576 | 0.33476 |
| 163805 | 32760 | 0.2918 | 0.32875 |
| 165905 | 33180 | 0.27924 | 0.33713 |
| 168005 | 33600 | 0.29838 | 0.32211 |
| 170105 | 34020 | 0.29867 | 0.31776 |
| 172205 | 34440 | 0.30975 | 0.32857 |
| 174305 | 34860 | 0.29863 | 0.33247 |
| 176405 | 35280 | 0.31243 | 0.33625 |
| 178505 | 35700 | 0.29914 | 0.32142 |
| 180605 | 36120 | 0.3187 | 0.33272 |
| 182705 | 36540 | 0.31971 | 0.33305 |
| 184805 | 36960 | 0.32391 | 0.3363 |
| 186905 | 37380 | 0.31981 | 0.33446 |
| 189005 | 37800 | 0.31747 | 0.33234 |
| 191105 | 38220 | 0.3104 | 0.33345 |
| 193205 | 38640 | 0.32485 | 0.33779 |
| 195305 | 39060 | 0.32318 | 0.33333 |
| 197405 | 39480 | 0.32278 | 0.33423 |
| 199505 | 39900 | 0.32275 | 0.33379 |
| 201605 | 40320 | 0.31928 | 0.33114 |
| 203705 | 40740 | 0.3066 | 0.33097 |
| 205805 | 41160 | 0.31129 | 0.33059 |
| 207905 | 41580 | 0.31191 | 0.33095 |

</details>
