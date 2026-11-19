# a40_written_cm_d10_s42

State: **completed**. Record made 2026-11-19 02:51:49 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_cm_d10_s42

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | c_probe_d10.md |
| reply file sha256 | 1ebd320ea3bb7aae9c9ece3606f97e50eb662988314f225a48c5e8252e836cc6 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 941 / 941 / 1487449 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10448 (after 5 steps) |
| best score | 0.54183 (after 18905 steps) |
| mean of the last 10 evaluations | 0.34483 |
| lowest of the last 10 evaluations | 0.32779 |
| last evaluation | 0.35674 (after 207905 steps) |
| score from training start positions, last evaluation | 0.30091 |
| first reached 0.5 | 18905 steps (= epoch 450.12 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.062407 / 7.746e-06 |
| validation loss, first / lowest / last | 0.061588 / 0.023147 / 0.082144 |
| action error of the sampling diagnostic, last | 0.019086 |
| largest gradient norm | 8.7396 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 1 of 2, not under MPS) |
| note | 3 training runs at once on GPU 1, 6 CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-18 11:20:26 UTC |
| ended | 2026-11-18 23:15:30 UTC |
| wall-clock time (hours) | 11.918 |
| of which training steps | 8.1733 |
| of which rollouts | 2.2617 |
| of which validation | 0.41582 |
| of which sampling diagnostic | 0.90844 |
| of which checkpoints | 0.103 |
| in no phase (start-up, pauses, restarts) | 0.055497 |
| steps per second while training | 7.1371 |
| seconds per rollout | 81.421 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_cm_d10_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_cm_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.060789 0.049645 0.068664 0.071021 0.061915 0.060567 0.063998 0.068659 0.060252 0.061919 |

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
- [c_probe_d10.md](c_probe_d10.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.10448 | 0.088604 |
| 2105 | 420 | 0.30558 | 0.21623 |
| 4205 | 840 | 0.39592 | 0.23174 |
| 6305 | 1260 | 0.43343 | 0.27046 |
| 8405 | 1680 | 0.49258 | 0.32156 |
| 10505 | 2100 | 0.47132 | 0.25512 |
| 12605 | 2520 | 0.46258 | 0.25643 |
| 14705 | 2940 | 0.49683 | 0.25913 |
| 16805 | 3360 | 0.44851 | 0.30787 |
| 18905 | 3780 | 0.54183 | 0.33267 |
| 21005 | 4200 | 0.50395 | 0.28545 |
| 23105 | 4620 | 0.48245 | 0.2612 |
| 25205 | 5040 | 0.44495 | 0.34024 |
| 27305 | 5460 | 0.48793 | 0.26886 |
| 29405 | 5880 | 0.49485 | 0.25383 |
| 31505 | 6300 | 0.48245 | 0.28364 |
| 33605 | 6720 | 0.44747 | 0.26439 |
| 35705 | 7140 | 0.41331 | 0.26131 |
| 37805 | 7560 | 0.46775 | 0.3449 |
| 39905 | 7980 | 0.45821 | 0.27052 |
| 42005 | 8400 | 0.42553 | 0.2878 |
| 44105 | 8820 | 0.42479 | 0.27976 |
| 46205 | 9240 | 0.45279 | 0.26053 |
| 48305 | 9660 | 0.4348 | 0.28449 |
| 50405 | 10080 | 0.43193 | 0.2611 |
| 52505 | 10500 | 0.4021 | 0.26074 |
| 54605 | 10920 | 0.41314 | 0.26371 |
| 56705 | 11340 | 0.38852 | 0.26692 |
| 58805 | 11760 | 0.38541 | 0.26368 |
| 60905 | 12180 | 0.37521 | 0.25808 |
| 63005 | 12600 | 0.36195 | 0.25485 |
| 65105 | 13020 | 0.40249 | 0.25915 |
| 67205 | 13440 | 0.3712 | 0.26393 |
| 69305 | 13860 | 0.38733 | 0.25761 |
| 71405 | 14280 | 0.3734 | 0.2629 |
| 73505 | 14700 | 0.3532 | 0.31965 |
| 75605 | 15120 | 0.38519 | 0.2576 |
| 77705 | 15540 | 0.4017 | 0.27431 |
| 79805 | 15960 | 0.41047 | 0.26243 |
| 81905 | 16380 | 0.38597 | 0.26081 |
| 84005 | 16800 | 0.35892 | 0.39835 |
| 86105 | 17220 | 0.33974 | 0.2827 |
| 88205 | 17640 | 0.40612 | 0.27567 |
| 90305 | 18060 | 0.40589 | 0.34375 |
| 92405 | 18480 | 0.35328 | 0.31258 |
| 94505 | 18900 | 0.36711 | 0.28061 |
| 96605 | 19320 | 0.39662 | 0.315 |
| 98705 | 19740 | 0.33932 | 0.34489 |
| 100805 | 20160 | 0.35971 | 0.34449 |
| 102905 | 20580 | 0.39128 | 0.34462 |
| 105005 | 21000 | 0.34886 | 0.35045 |
| 107105 | 21420 | 0.33167 | 0.34748 |
| 109205 | 21840 | 0.34681 | 0.3525 |
| 111305 | 22260 | 0.35891 | 0.30897 |
| 113405 | 22680 | 0.33527 | 0.34338 |
| 115505 | 23100 | 0.36371 | 0.30851 |
| 117605 | 23520 | 0.33826 | 0.34501 |
| 119705 | 23940 | 0.35646 | 0.32049 |
| 121805 | 24360 | 0.33013 | 0.34671 |
| 123905 | 24780 | 0.36549 | 0.3119 |
| 126005 | 25200 | 0.33988 | 0.31256 |
| 128105 | 25620 | 0.32968 | 0.34295 |
| 130205 | 26040 | 0.34711 | 0.33935 |
| 132305 | 26460 | 0.33508 | 0.30717 |
| 134405 | 26880 | 0.33033 | 0.33972 |
| 136505 | 27300 | 0.3515 | 0.34584 |
| 138605 | 27720 | 0.32583 | 0.33291 |
| 140705 | 28140 | 0.34412 | 0.31588 |
| 142805 | 28560 | 0.31554 | 0.33855 |
| 144905 | 28980 | 0.33828 | 0.33909 |
| 147005 | 29400 | 0.31755 | 0.31264 |
| 149105 | 29820 | 0.3174 | 0.33963 |
| 151205 | 30240 | 0.34873 | 0.34052 |
| 153305 | 30660 | 0.30782 | 0.33463 |
| 155405 | 31080 | 0.32403 | 0.33463 |
| 157505 | 31500 | 0.32558 | 0.33346 |
| 159605 | 31920 | 0.33578 | 0.33251 |
| 161705 | 32340 | 0.32325 | 0.33541 |
| 163805 | 32760 | 0.33192 | 0.31586 |
| 165905 | 33180 | 0.34947 | 0.33172 |
| 168005 | 33600 | 0.35571 | 0.31448 |
| 170105 | 34020 | 0.34594 | 0.30523 |
| 172205 | 34440 | 0.34583 | 0.31909 |
| 174305 | 34860 | 0.34446 | 0.32399 |
| 176405 | 35280 | 0.34189 | 0.31959 |
| 178505 | 35700 | 0.35288 | 0.32293 |
| 180605 | 36120 | 0.33603 | 0.31243 |
| 182705 | 36540 | 0.35435 | 0.31195 |
| 184805 | 36960 | 0.35572 | 0.31549 |
| 186905 | 37380 | 0.35191 | 0.30838 |
| 189005 | 37800 | 0.34209 | 0.31048 |
| 191105 | 38220 | 0.35405 | 0.31289 |
| 193205 | 38640 | 0.34642 | 0.3109 |
| 195305 | 39060 | 0.35074 | 0.3051 |
| 197405 | 39480 | 0.3281 | 0.30097 |
| 199505 | 39900 | 0.36593 | 0.31445 |
| 201605 | 40320 | 0.32779 | 0.302 |
| 203705 | 40740 | 0.34347 | 0.32479 |
| 205805 | 41160 | 0.33297 | 0.30479 |
| 207905 | 41580 | 0.35674 | 0.30091 |

</details>
