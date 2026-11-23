# pc_w_written_am_d10_s42

State: **completed**. Record made 2026-11-23 12:49:19 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_am_d10_s42

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | am_d10_s42.md |
| reply file sha256 | 22a434ed71558c14a0c2d2312e454847078e7ebaa11e68a30398123f1d0daabf |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 146 / 146 / 65225216 |
| written on top of | random_init |
| largest written value | 4096 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11865 (after 5 steps) |
| best score | 0.31916 (after 42005 steps) |
| mean of the last 10 evaluations | 0.27137 |
| lowest of the last 10 evaluations | 0.25695 |
| last evaluation | 0.26304 (after 207905 steps) |
| score from training start positions, last evaluation | 0.37294 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.022 / 0.0001869 |
| validation loss, first / lowest / last | 1.0242 / 0.025839 / 0.1375 |
| action error of the sampling diagnostic, last | 1.7039 |
| largest gradient norm | 2.5045 |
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
| started | 2026-11-22 23:43:49 UTC |
| ended | 2026-11-23 12:48:04 UTC |
| wall-clock time (hours) | 13.071 |
| of which training steps | 8.6823 |
| of which rollouts | 3.0519 |
| of which validation | 0.40815 |
| of which sampling diagnostic | 0.86741 |
| of which checkpoints | 0.039423 |
| in no phase (start-up, pauses, restarts) | 0.021592 |
| steps per second while training | 6.7187 |
| seconds per rollout | 109.87 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_am_d10_s42 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_am_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 1.0172 1.0161 1.0236 1.03 1.0231 1.0213 1.0164 1.0113 1.0178 1.0165 |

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
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [am_d10_s42.md](am_d10_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.11865 | 0.17867 |
| 2105 | 420 | 0.12304 | 0.16888 |
| 4205 | 840 | 0.2018 | 0.22706 |
| 6305 | 1260 | 0.25 | 0.22486 |
| 8405 | 1680 | 0.19296 | 0.31678 |
| 10505 | 2100 | 0.2161 | 0.28391 |
| 12605 | 2520 | 0.17819 | 0.18524 |
| 14705 | 2940 | 0.2073 | 0.20556 |
| 16805 | 3360 | 0.21458 | 0.23257 |
| 18905 | 3780 | 0.26527 | 0.12507 |
| 21005 | 4200 | 0.25025 | 0.19387 |
| 23105 | 4620 | 0.26207 | 0.13237 |
| 25205 | 5040 | 0.25272 | 0.39991 |
| 27305 | 5460 | 0.30527 | 0.41035 |
| 29405 | 5880 | 0.28314 | 0.40297 |
| 31505 | 6300 | 0.28455 | 0.13541 |
| 33605 | 6720 | 0.27884 | 0.39066 |
| 35705 | 7140 | 0.27256 | 0.34947 |
| 37805 | 7560 | 0.31666 | 0.23627 |
| 39905 | 7980 | 0.30388 | 0.35397 |
| 42005 | 8400 | 0.31916 | 0.36711 |
| 44105 | 8820 | 0.29025 | 0.35785 |
| 46205 | 9240 | 0.26953 | 0.37382 |
| 48305 | 9660 | 0.31138 | 0.25069 |
| 50405 | 10080 | 0.27643 | 0.25136 |
| 52505 | 10500 | 0.30315 | 0.37282 |
| 54605 | 10920 | 0.28265 | 0.36585 |
| 56705 | 11340 | 0.29062 | 0.38209 |
| 58805 | 11760 | 0.29434 | 0.23918 |
| 60905 | 12180 | 0.28985 | 0.24935 |
| 63005 | 12600 | 0.31114 | 0.37616 |
| 65105 | 13020 | 0.29247 | 0.35658 |
| 67205 | 13440 | 0.30271 | 0.24003 |
| 69305 | 13860 | 0.29875 | 0.24412 |
| 71405 | 14280 | 0.30122 | 0.36407 |
| 73505 | 14700 | 0.27736 | 0.23856 |
| 75605 | 15120 | 0.3008 | 0.34822 |
| 77705 | 15540 | 0.29973 | 0.24964 |
| 79805 | 15960 | 0.31255 | 0.36873 |
| 81905 | 16380 | 0.30799 | 0.41334 |
| 84005 | 16800 | 0.30513 | 0.24649 |
| 86105 | 17220 | 0.28861 | 0.2506 |
| 88205 | 17640 | 0.31285 | 0.41639 |
| 90305 | 18060 | 0.29552 | 0.24994 |
| 92405 | 18480 | 0.29815 | 0.24799 |
| 94505 | 18900 | 0.25816 | 0.24356 |
| 96605 | 19320 | 0.30157 | 0.23627 |
| 98705 | 19740 | 0.25922 | 0.24559 |
| 100805 | 20160 | 0.29793 | 0.36925 |
| 102905 | 20580 | 0.27369 | 0.24089 |
| 105005 | 21000 | 0.27159 | 0.24868 |
| 107105 | 21420 | 0.28139 | 0.24853 |
| 109205 | 21840 | 0.3155 | 0.24962 |
| 111305 | 22260 | 0.28207 | 0.23661 |
| 113405 | 22680 | 0.29272 | 0.24797 |
| 115505 | 23100 | 0.28157 | 0.24674 |
| 117605 | 23520 | 0.26058 | 0.24448 |
| 119705 | 23940 | 0.29939 | 0.24879 |
| 121805 | 24360 | 0.28786 | 0.2443 |
| 123905 | 24780 | 0.28477 | 0.243 |
| 126005 | 25200 | 0.26298 | 0.24903 |
| 128105 | 25620 | 0.26542 | 0.24862 |
| 130205 | 26040 | 0.26762 | 0.2413 |
| 132305 | 26460 | 0.28283 | 0.24611 |
| 134405 | 26880 | 0.28285 | 0.24392 |
| 136505 | 27300 | 0.26645 | 0.24595 |
| 138605 | 27720 | 0.26693 | 0.23501 |
| 140705 | 28140 | 0.29188 | 0.24255 |
| 142805 | 28560 | 0.30387 | 0.24837 |
| 144905 | 28980 | 0.26404 | 0.24604 |
| 147005 | 29400 | 0.2655 | 0.24866 |
| 149105 | 29820 | 0.28682 | 0.24651 |
| 151205 | 30240 | 0.2868 | 0.24586 |
| 153305 | 30660 | 0.29155 | 0.24077 |
| 155405 | 31080 | 0.29218 | 0.2462 |
| 157505 | 31500 | 0.26632 | 0.24939 |
| 159605 | 31920 | 0.28187 | 0.24079 |
| 161705 | 32340 | 0.28828 | 0.24452 |
| 163805 | 32760 | 0.26482 | 0.24185 |
| 165905 | 33180 | 0.26447 | 0.24207 |
| 168005 | 33600 | 0.26415 | 0.24429 |
| 170105 | 34020 | 0.26819 | 0.24112 |
| 172205 | 34440 | 0.2658 | 0.24525 |
| 174305 | 34860 | 0.27955 | 0.37098 |
| 176405 | 35280 | 0.27127 | 0.2417 |
| 178505 | 35700 | 0.26181 | 0.34757 |
| 180605 | 36120 | 0.26225 | 0.2453 |
| 182705 | 36540 | 0.27815 | 0.24819 |
| 184805 | 36960 | 0.24587 | 0.24054 |
| 186905 | 37380 | 0.26521 | 0.2423 |
| 189005 | 37800 | 0.26349 | 0.24628 |
| 191105 | 38220 | 0.2682 | 0.24549 |
| 193205 | 38640 | 0.26255 | 0.24204 |
| 195305 | 39060 | 0.29313 | 0.23835 |
| 197405 | 39480 | 0.26622 | 0.24416 |
| 199505 | 39900 | 0.2783 | 0.36991 |
| 201605 | 40320 | 0.29147 | 0.24803 |
| 203705 | 40740 | 0.25695 | 0.2479 |
| 205805 | 41160 | 0.27032 | 0.37429 |
| 207905 | 41580 | 0.26304 | 0.37294 |

</details>
