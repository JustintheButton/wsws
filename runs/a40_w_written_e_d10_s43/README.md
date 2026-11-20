# a40_w_written_e_d10_s43

State: **completed**. Record made 2026-11-20 11:46:56 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_e_d10_s43

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 10 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | e_d10_s43.md |
| reply file sha256 | 506b3f5f538aaa5592aa5d0d43376e84686049016c3d7fcab9ed7e975fa3d726 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1533 / 2539 / 2435030 |
| written on top of | random_init |
| largest written value | 15302 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.095667 (after 5 steps) |
| best score | 0.55734 (after 6305 steps) |
| mean of the last 10 evaluations | 0.42379 |
| lowest of the last 10 evaluations | 0.41268 |
| last evaluation | 0.41586 (after 207905 steps) |
| score from training start positions, last evaluation | 0.54453 |
| first reached 0.5 | 6305 steps (= epoch 150.12 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.025498 / 1.2878e-05 |
| validation loss, first / lowest / last | 0.030307 / 0.020927 / 0.13177 |
| action error of the sampling diagnostic, last | 8.8055 |
| largest gradient norm | 2.6354 |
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
| started | 2026-11-18 21:27:46 UTC |
| ended | 2026-11-20 06:04:50 UTC |
| wall-clock time (hours) | 32.618 |
| of which training steps | 20.667 |
| of which rollouts | 8.3628 |
| of which validation | 1.0689 |
| of which sampling diagnostic | 2.295 |
| of which checkpoints | 0.14414 |
| in no phase (start-up, pauses, restarts) | 0.079443 |
| steps per second while training | 2.8225 |
| seconds per rollout | 301.06 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d10_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d10_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.022167 0.026494 0.02673 0.02592 0.02618 0.029967 0.027518 0.036542 0.033403 0.032017 |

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
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [e_d10_s43.md](e_d10_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.095667 | 0.093393 |
| 2105 | 420 | 0.42909 | 0.24429 |
| 4205 | 840 | 0.45219 | 0.32764 |
| 6305 | 1260 | 0.55734 | 0.27279 |
| 8405 | 1680 | 0.46015 | 0.26467 |
| 10505 | 2100 | 0.44605 | 0.2853 |
| 12605 | 2520 | 0.43742 | 0.27011 |
| 14705 | 2940 | 0.43157 | 0.32277 |
| 16805 | 3360 | 0.41851 | 0.28451 |
| 18905 | 3780 | 0.41034 | 0.31683 |
| 21005 | 4200 | 0.42767 | 0.29666 |
| 23105 | 4620 | 0.42742 | 0.27816 |
| 25205 | 5040 | 0.43085 | 0.29819 |
| 27305 | 5460 | 0.40504 | 0.30233 |
| 29405 | 5880 | 0.4364 | 0.29875 |
| 31505 | 6300 | 0.39881 | 0.29514 |
| 33605 | 6720 | 0.40493 | 0.31439 |
| 35705 | 7140 | 0.39724 | 0.32933 |
| 37805 | 7560 | 0.40137 | 0.32146 |
| 39905 | 7980 | 0.40133 | 0.32626 |
| 42005 | 8400 | 0.38123 | 0.32449 |
| 44105 | 8820 | 0.42817 | 0.34079 |
| 46205 | 9240 | 0.41329 | 0.33662 |
| 48305 | 9660 | 0.43666 | 0.3221 |
| 50405 | 10080 | 0.42058 | 0.33645 |
| 52505 | 10500 | 0.37343 | 0.33347 |
| 54605 | 10920 | 0.44138 | 0.33829 |
| 56705 | 11340 | 0.38866 | 0.33654 |
| 58805 | 11760 | 0.43093 | 0.33717 |
| 60905 | 12180 | 0.45037 | 0.3764 |
| 63005 | 12600 | 0.40911 | 0.35267 |
| 65105 | 13020 | 0.41004 | 0.37037 |
| 67205 | 13440 | 0.45068 | 0.34448 |
| 69305 | 13860 | 0.41416 | 0.39546 |
| 71405 | 14280 | 0.41178 | 0.36434 |
| 73505 | 14700 | 0.42528 | 0.41341 |
| 75605 | 15120 | 0.43736 | 0.42686 |
| 77705 | 15540 | 0.45951 | 0.39013 |
| 79805 | 15960 | 0.41108 | 0.37096 |
| 81905 | 16380 | 0.43594 | 0.3952 |
| 84005 | 16800 | 0.42802 | 0.42479 |
| 86105 | 17220 | 0.43196 | 0.3917 |
| 88205 | 17640 | 0.43727 | 0.40133 |
| 90305 | 18060 | 0.43044 | 0.40327 |
| 92405 | 18480 | 0.42711 | 0.39578 |
| 94505 | 18900 | 0.42049 | 0.41232 |
| 96605 | 19320 | 0.44141 | 0.39868 |
| 98705 | 19740 | 0.42486 | 0.40776 |
| 100805 | 20160 | 0.43002 | 0.41038 |
| 102905 | 20580 | 0.42837 | 0.39934 |
| 105005 | 21000 | 0.42595 | 0.38554 |
| 107105 | 21420 | 0.4429 | 0.39231 |
| 109205 | 21840 | 0.43221 | 0.41423 |
| 111305 | 22260 | 0.42805 | 0.39915 |
| 113405 | 22680 | 0.44395 | 0.40445 |
| 115505 | 23100 | 0.43054 | 0.41296 |
| 117605 | 23520 | 0.4415 | 0.41018 |
| 119705 | 23940 | 0.44915 | 0.54268 |
| 121805 | 24360 | 0.44841 | 0.5429 |
| 123905 | 24780 | 0.45024 | 0.5524 |
| 126005 | 25200 | 0.43938 | 0.55151 |
| 128105 | 25620 | 0.43061 | 0.56959 |
| 130205 | 26040 | 0.45953 | 0.55482 |
| 132305 | 26460 | 0.44676 | 0.53785 |
| 134405 | 26880 | 0.42711 | 0.55509 |
| 136505 | 27300 | 0.44021 | 0.52246 |
| 138605 | 27720 | 0.4345 | 0.54724 |
| 140705 | 28140 | 0.4351 | 0.55937 |
| 142805 | 28560 | 0.45996 | 0.54349 |
| 144905 | 28980 | 0.45716 | 0.56388 |
| 147005 | 29400 | 0.42836 | 0.54369 |
| 149105 | 29820 | 0.43888 | 0.55789 |
| 151205 | 30240 | 0.42748 | 0.54397 |
| 153305 | 30660 | 0.43801 | 0.54379 |
| 155405 | 31080 | 0.43628 | 0.5631 |
| 157505 | 31500 | 0.43284 | 0.55305 |
| 159605 | 31920 | 0.4397 | 0.53583 |
| 161705 | 32340 | 0.4202 | 0.54332 |
| 163805 | 32760 | 0.44915 | 0.54703 |
| 165905 | 33180 | 0.4328 | 0.5527 |
| 168005 | 33600 | 0.41658 | 0.56334 |
| 170105 | 34020 | 0.43258 | 0.54803 |
| 172205 | 34440 | 0.41818 | 0.56192 |
| 174305 | 34860 | 0.43693 | 0.52054 |
| 176405 | 35280 | 0.42496 | 0.5633 |
| 178505 | 35700 | 0.4341 | 0.55363 |
| 180605 | 36120 | 0.41987 | 0.56378 |
| 182705 | 36540 | 0.43634 | 0.56539 |
| 184805 | 36960 | 0.43672 | 0.56298 |
| 186905 | 37380 | 0.44523 | 0.56605 |
| 189005 | 37800 | 0.43571 | 0.5726 |
| 191105 | 38220 | 0.42959 | 0.55761 |
| 193205 | 38640 | 0.4287 | 0.56972 |
| 195305 | 39060 | 0.42627 | 0.57111 |
| 197405 | 39480 | 0.42998 | 0.57227 |
| 199505 | 39900 | 0.4166 | 0.56495 |
| 201605 | 40320 | 0.41599 | 0.56914 |
| 203705 | 40740 | 0.41268 | 0.559 |
| 205805 | 41160 | 0.42653 | 0.55217 |
| 207905 | 41580 | 0.41586 | 0.54453 |

</details>
