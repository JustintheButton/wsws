# a40_written_b_d10_s42

State: **completed**. Record made 2026-11-19 09:08:51 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_b_d10_s42

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records (network written with 90-demo information, reused at this demo count) |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | b_checkpoints.md |
| reply file sha256 | e5237ea0df45ded375938a1bf557d107a3a090f448d62f8328a89255f18f7817 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 676 / 1809 / 1800262 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.092434 (after 5 steps) |
| best score | 0.4624 (after 8405 steps) |
| mean of the last 10 evaluations | 0.35764 |
| lowest of the last 10 evaluations | 0.33594 |
| last evaluation | 0.36304 (after 207905 steps) |
| score from training start positions, last evaluation | 0.42101 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.041711 / 1.0634e-05 |
| validation loss, first / lowest / last | 0.042696 / 0.022069 / 0.080298 |
| action error of the sampling diagnostic, last | 0.039105 |
| largest gradient norm | 9.1445 |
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
| started | 2026-11-17 13:27:50 UTC |
| ended | 2026-11-19 05:05:22 UTC |
| wall-clock time (hours) | 39.626 |
| of which training steps | 24.87 |
| of which rollouts | 10.458 |
| of which validation | 1.3063 |
| of which sampling diagnostic | 2.7646 |
| of which checkpoints | 0.14773 |
| in no phase (start-up, pauses, restarts) | 0.078542 |
| steps per second while training | 2.3455 |
| seconds per rollout | 376.5 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_b_d10_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_b_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.040916 0.03395 0.045089 0.046954 0.041645 0.043161 0.041807 0.043119 0.041833 0.041227 |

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
- [b_checkpoints.md](b_checkpoints.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.092434 | 0.19371 |
| 2105 | 420 | 0.36158 | 0.35903 |
| 4205 | 840 | 0.38548 | 0.30366 |
| 6305 | 1260 | 0.41994 | 0.38443 |
| 8405 | 1680 | 0.4624 | 0.39858 |
| 10505 | 2100 | 0.43064 | 0.28566 |
| 12605 | 2520 | 0.40222 | 0.39955 |
| 14705 | 2940 | 0.37697 | 0.29551 |
| 16805 | 3360 | 0.42515 | 0.41232 |
| 18905 | 3780 | 0.40027 | 0.34907 |
| 21005 | 4200 | 0.42068 | 0.38337 |
| 23105 | 4620 | 0.41317 | 0.31579 |
| 25205 | 5040 | 0.39041 | 0.39876 |
| 27305 | 5460 | 0.40531 | 0.35541 |
| 29405 | 5880 | 0.42737 | 0.40654 |
| 31505 | 6300 | 0.42445 | 0.31153 |
| 33605 | 6720 | 0.42875 | 0.40296 |
| 35705 | 7140 | 0.40092 | 0.31895 |
| 37805 | 7560 | 0.42924 | 0.32144 |
| 39905 | 7980 | 0.41918 | 0.30746 |
| 42005 | 8400 | 0.41551 | 0.4089 |
| 44105 | 8820 | 0.42262 | 0.30802 |
| 46205 | 9240 | 0.40378 | 0.31499 |
| 48305 | 9660 | 0.42243 | 0.3931 |
| 50405 | 10080 | 0.41061 | 0.31228 |
| 52505 | 10500 | 0.42131 | 0.40439 |
| 54605 | 10920 | 0.41213 | 0.41345 |
| 56705 | 11340 | 0.39773 | 0.31602 |
| 58805 | 11760 | 0.422 | 0.30912 |
| 60905 | 12180 | 0.41911 | 0.41438 |
| 63005 | 12600 | 0.41218 | 0.40322 |
| 65105 | 13020 | 0.41747 | 0.40221 |
| 67205 | 13440 | 0.39973 | 0.4124 |
| 69305 | 13860 | 0.4197 | 0.40035 |
| 71405 | 14280 | 0.39809 | 0.41229 |
| 73505 | 14700 | 0.40082 | 0.41392 |
| 75605 | 15120 | 0.40514 | 0.41329 |
| 77705 | 15540 | 0.41919 | 0.41988 |
| 79805 | 15960 | 0.41009 | 0.38875 |
| 81905 | 16380 | 0.38183 | 0.40821 |
| 84005 | 16800 | 0.41423 | 0.41727 |
| 86105 | 17220 | 0.41166 | 0.40829 |
| 88205 | 17640 | 0.4279 | 0.4157 |
| 90305 | 18060 | 0.39983 | 0.39218 |
| 92405 | 18480 | 0.40243 | 0.41343 |
| 94505 | 18900 | 0.39864 | 0.41036 |
| 96605 | 19320 | 0.39813 | 0.41875 |
| 98705 | 19740 | 0.39109 | 0.40554 |
| 100805 | 20160 | 0.41446 | 0.40715 |
| 102905 | 20580 | 0.41544 | 0.40975 |
| 105005 | 21000 | 0.41451 | 0.40355 |
| 107105 | 21420 | 0.39629 | 0.40545 |
| 109205 | 21840 | 0.40107 | 0.40307 |
| 111305 | 22260 | 0.40008 | 0.40524 |
| 113405 | 22680 | 0.3805 | 0.41095 |
| 115505 | 23100 | 0.41178 | 0.41447 |
| 117605 | 23520 | 0.40151 | 0.38898 |
| 119705 | 23940 | 0.37699 | 0.41288 |
| 121805 | 24360 | 0.39719 | 0.40928 |
| 123905 | 24780 | 0.38268 | 0.36875 |
| 126005 | 25200 | 0.37822 | 0.38266 |
| 128105 | 25620 | 0.34747 | 0.38777 |
| 130205 | 26040 | 0.38484 | 0.40284 |
| 132305 | 26460 | 0.37903 | 0.41519 |
| 134405 | 26880 | 0.37673 | 0.41594 |
| 136505 | 27300 | 0.35003 | 0.4156 |
| 138605 | 27720 | 0.36855 | 0.39911 |
| 140705 | 28140 | 0.35062 | 0.40127 |
| 142805 | 28560 | 0.3489 | 0.41477 |
| 144905 | 28980 | 0.35584 | 0.33496 |
| 147005 | 29400 | 0.34402 | 0.41732 |
| 149105 | 29820 | 0.34908 | 0.38144 |
| 151205 | 30240 | 0.34454 | 0.37242 |
| 153305 | 30660 | 0.3467 | 0.40437 |
| 155405 | 31080 | 0.34757 | 0.41808 |
| 157505 | 31500 | 0.34761 | 0.41731 |
| 159605 | 31920 | 0.34916 | 0.41538 |
| 161705 | 32340 | 0.3597 | 0.41827 |
| 163805 | 32760 | 0.35221 | 0.40388 |
| 165905 | 33180 | 0.35213 | 0.39147 |
| 168005 | 33600 | 0.34818 | 0.40329 |
| 170105 | 34020 | 0.33779 | 0.40824 |
| 172205 | 34440 | 0.36562 | 0.39927 |
| 174305 | 34860 | 0.3641 | 0.4093 |
| 176405 | 35280 | 0.36481 | 0.41658 |
| 178505 | 35700 | 0.3452 | 0.38329 |
| 180605 | 36120 | 0.35052 | 0.41407 |
| 182705 | 36540 | 0.35666 | 0.41716 |
| 184805 | 36960 | 0.3431 | 0.4158 |
| 186905 | 37380 | 0.34534 | 0.39138 |
| 189005 | 37800 | 0.34352 | 0.41842 |
| 191105 | 38220 | 0.33867 | 0.39666 |
| 193205 | 38640 | 0.33594 | 0.41635 |
| 195305 | 39060 | 0.36247 | 0.42021 |
| 197405 | 39480 | 0.35442 | 0.41201 |
| 199505 | 39900 | 0.37762 | 0.42056 |
| 201605 | 40320 | 0.36189 | 0.42138 |
| 203705 | 40740 | 0.3635 | 0.4166 |
| 205805 | 41160 | 0.37533 | 0.41616 |
| 207905 | 41580 | 0.36304 | 0.42101 |

</details>
