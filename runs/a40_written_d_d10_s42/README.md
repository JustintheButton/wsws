# a40_written_d_d10_s42

State: **completed**. Record made 2026-11-19 09:08:59 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_d_d10_s42

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | d_oneshot.md |
| reply file sha256 | a408f3ca90252a1574d5545b4a105c932a1d3227bc99ca8d67c7690378af2cef |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 324 / 324 / 181268 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.091925 (after 5 steps) |
| best score | 0.4403 (after 10505 steps) |
| mean of the last 10 evaluations | 0.32926 |
| lowest of the last 10 evaluations | 0.30895 |
| last evaluation | 0.33281 (after 207905 steps) |
| score from training start positions, last evaluation | 0.24501 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.23775 / 1.592e-05 |
| validation loss, first / lowest / last | 0.24586 / 0.035017 / 0.13044 |
| action error of the sampling diagnostic, last | 0.014922 |
| largest gradient norm | 10.231 |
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
| started | 2026-11-17 13:27:47 UTC |
| ended | 2026-11-19 05:03:56 UTC |
| wall-clock time (hours) | 39.603 |
| of which training steps | 24.849 |
| of which rollouts | 10.462 |
| of which validation | 1.3045 |
| of which sampling diagnostic | 2.7649 |
| of which checkpoints | 0.14633 |
| in no phase (start-up, pauses, restarts) | 0.075639 |
| steps per second while training | 2.3475 |
| seconds per rollout | 376.63 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_d_d10_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_d_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.23479 0.21497 0.25097 0.24984 0.23818 0.23426 0.22963 0.25593 0.22498 0.23144 |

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
- [d_oneshot.md](d_oneshot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.091925 | 0.14189 |
| 2105 | 420 | 0.25926 | 0.27661 |
| 4205 | 840 | 0.43215 | 0.23385 |
| 6305 | 1260 | 0.42633 | 0.22487 |
| 8405 | 1680 | 0.42294 | 0.24922 |
| 10505 | 2100 | 0.4403 | 0.22839 |
| 12605 | 2520 | 0.35923 | 0.24607 |
| 14705 | 2940 | 0.37723 | 0.29614 |
| 16805 | 3360 | 0.37607 | 0.28267 |
| 18905 | 3780 | 0.38279 | 0.29765 |
| 21005 | 4200 | 0.34713 | 0.28009 |
| 23105 | 4620 | 0.38063 | 0.2748 |
| 25205 | 5040 | 0.37892 | 0.29303 |
| 27305 | 5460 | 0.37638 | 0.28405 |
| 29405 | 5880 | 0.36571 | 0.29573 |
| 31505 | 6300 | 0.36773 | 0.30255 |
| 33605 | 6720 | 0.40627 | 0.29415 |
| 35705 | 7140 | 0.39165 | 0.2974 |
| 37805 | 7560 | 0.37058 | 0.30272 |
| 39905 | 7980 | 0.37026 | 0.27276 |
| 42005 | 8400 | 0.3813 | 0.29827 |
| 44105 | 8820 | 0.36014 | 0.29178 |
| 46205 | 9240 | 0.37242 | 0.31083 |
| 48305 | 9660 | 0.37152 | 0.30636 |
| 50405 | 10080 | 0.39376 | 0.28969 |
| 52505 | 10500 | 0.40369 | 0.307 |
| 54605 | 10920 | 0.3958 | 0.28546 |
| 56705 | 11340 | 0.37145 | 0.30014 |
| 58805 | 11760 | 0.36961 | 0.30676 |
| 60905 | 12180 | 0.3789 | 0.30009 |
| 63005 | 12600 | 0.37642 | 0.30771 |
| 65105 | 13020 | 0.40073 | 0.30675 |
| 67205 | 13440 | 0.36539 | 0.31371 |
| 69305 | 13860 | 0.36892 | 0.29147 |
| 71405 | 14280 | 0.37509 | 0.29589 |
| 73505 | 14700 | 0.36248 | 0.34108 |
| 75605 | 15120 | 0.37797 | 0.29779 |
| 77705 | 15540 | 0.37512 | 0.26614 |
| 79805 | 15960 | 0.38683 | 0.30689 |
| 81905 | 16380 | 0.36832 | 0.31038 |
| 84005 | 16800 | 0.39507 | 0.33128 |
| 86105 | 17220 | 0.35911 | 0.30472 |
| 88205 | 17640 | 0.35681 | 0.30173 |
| 90305 | 18060 | 0.34607 | 0.30447 |
| 92405 | 18480 | 0.34513 | 0.30551 |
| 94505 | 18900 | 0.34723 | 0.27719 |
| 96605 | 19320 | 0.36955 | 0.29504 |
| 98705 | 19740 | 0.34584 | 0.30022 |
| 100805 | 20160 | 0.3665 | 0.2735 |
| 102905 | 20580 | 0.36888 | 0.29242 |
| 105005 | 21000 | 0.35027 | 0.27095 |
| 107105 | 21420 | 0.3458 | 0.31119 |
| 109205 | 21840 | 0.34071 | 0.31586 |
| 111305 | 22260 | 0.35897 | 0.30633 |
| 113405 | 22680 | 0.35669 | 0.27382 |
| 115505 | 23100 | 0.34596 | 0.28688 |
| 117605 | 23520 | 0.35697 | 0.28151 |
| 119705 | 23940 | 0.33302 | 0.30174 |
| 121805 | 24360 | 0.34154 | 0.2859 |
| 123905 | 24780 | 0.34207 | 0.31209 |
| 126005 | 25200 | 0.35691 | 0.28326 |
| 128105 | 25620 | 0.33684 | 0.28108 |
| 130205 | 26040 | 0.34391 | 0.28873 |
| 132305 | 26460 | 0.35824 | 0.32886 |
| 134405 | 26880 | 0.34077 | 0.31095 |
| 136505 | 27300 | 0.34 | 0.26981 |
| 138605 | 27720 | 0.3417 | 0.28642 |
| 140705 | 28140 | 0.35392 | 0.29284 |
| 142805 | 28560 | 0.34947 | 0.30183 |
| 144905 | 28980 | 0.35159 | 0.30779 |
| 147005 | 29400 | 0.35624 | 0.29703 |
| 149105 | 29820 | 0.3552 | 0.3157 |
| 151205 | 30240 | 0.33544 | 0.29987 |
| 153305 | 30660 | 0.34444 | 0.30024 |
| 155405 | 31080 | 0.3321 | 0.29888 |
| 157505 | 31500 | 0.35584 | 0.30017 |
| 159605 | 31920 | 0.35554 | 0.29488 |
| 161705 | 32340 | 0.34661 | 0.2968 |
| 163805 | 32760 | 0.35855 | 0.29976 |
| 165905 | 33180 | 0.34176 | 0.29492 |
| 168005 | 33600 | 0.34463 | 0.29513 |
| 170105 | 34020 | 0.34009 | 0.29756 |
| 172205 | 34440 | 0.35201 | 0.29864 |
| 174305 | 34860 | 0.35682 | 0.29454 |
| 176405 | 35280 | 0.3543 | 0.29514 |
| 178505 | 35700 | 0.33801 | 0.2943 |
| 180605 | 36120 | 0.35764 | 0.29094 |
| 182705 | 36540 | 0.35509 | 0.29358 |
| 184805 | 36960 | 0.34182 | 0.29327 |
| 186905 | 37380 | 0.35053 | 0.29276 |
| 189005 | 37800 | 0.34588 | 0.2459 |
| 191105 | 38220 | 0.35306 | 0.26193 |
| 193205 | 38640 | 0.33227 | 0.26072 |
| 195305 | 39060 | 0.32856 | 0.24892 |
| 197405 | 39480 | 0.32564 | 0.25056 |
| 199505 | 39900 | 0.3113 | 0.24406 |
| 201605 | 40320 | 0.30895 | 0.24154 |
| 203705 | 40740 | 0.34419 | 0.24048 |
| 205805 | 41160 | 0.3099 | 0.24049 |
| 207905 | 41580 | 0.33281 | 0.24501 |

</details>
