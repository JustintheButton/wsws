# a40_written_e_d10_s42

State: **completed**. Record made 2026-11-19 02:51:53 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_e_d10_s42

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 10 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | e_demos_d10.md |
| reply file sha256 | a56409139aa771fed7ff62278402e1a111f23c3dd5cb08528c4a2dd1e97b6f8d |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1485 / 2431 / 4295378 |
| written on top of | random_init |
| largest written value | 14573 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10288 (after 5 steps) |
| best score | 0.44113 (after 18905 steps) |
| mean of the last 10 evaluations | 0.34458 |
| lowest of the last 10 evaluations | 0.33757 |
| last evaluation | 0.34635 (after 207905 steps) |
| score from training start positions, last evaluation | 0.32349 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.022682 / 6.1621e-06 |
| validation loss, first / lowest / last | 0.0208 / 0.016973 / 0.2018 |
| action error of the sampling diagnostic, last | 0.039486 |
| largest gradient norm | 34.545 |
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
| ended | 2026-11-18 23:18:48 UTC |
| wall-clock time (hours) | 11.973 |
| of which training steps | 8.326 |
| of which rollouts | 2.1304 |
| of which validation | 0.42461 |
| of which sampling diagnostic | 0.93724 |
| of which checkpoints | 0.099462 |
| in no phase (start-up, pauses, restarts) | 0.0551 |
| steps per second while training | 7.0062 |
| seconds per rollout | 76.695 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_e_d10_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_e_d10_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.020527 0.019895 0.02489 0.024966 0.023132 0.020821 0.022683 0.024293 0.01744 0.020292 |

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
- [e_demos_d10.md](e_demos_d10.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.10288 | 0.18083 |
| 2105 | 420 | 0.38298 | 0.2754 |
| 4205 | 840 | 0.41877 | 0.22069 |
| 6305 | 1260 | 0.4096 | 0.28681 |
| 8405 | 1680 | 0.40237 | 0.30554 |
| 10505 | 2100 | 0.42591 | 0.33685 |
| 12605 | 2520 | 0.40269 | 0.29748 |
| 14705 | 2940 | 0.39576 | 0.33201 |
| 16805 | 3360 | 0.42443 | 0.32753 |
| 18905 | 3780 | 0.44113 | 0.32915 |
| 21005 | 4200 | 0.40191 | 0.31303 |
| 23105 | 4620 | 0.41845 | 0.31731 |
| 25205 | 5040 | 0.42952 | 0.32855 |
| 27305 | 5460 | 0.41822 | 0.31644 |
| 29405 | 5880 | 0.39728 | 0.31843 |
| 31505 | 6300 | 0.40846 | 0.32583 |
| 33605 | 6720 | 0.43284 | 0.31815 |
| 35705 | 7140 | 0.36815 | 0.32651 |
| 37805 | 7560 | 0.41167 | 0.33195 |
| 39905 | 7980 | 0.41203 | 0.32059 |
| 42005 | 8400 | 0.39505 | 0.30789 |
| 44105 | 8820 | 0.41913 | 0.3128 |
| 46205 | 9240 | 0.43693 | 0.32034 |
| 48305 | 9660 | 0.37722 | 0.30498 |
| 50405 | 10080 | 0.40276 | 0.31457 |
| 52505 | 10500 | 0.3912 | 0.309 |
| 54605 | 10920 | 0.4044 | 0.31106 |
| 56705 | 11340 | 0.36753 | 0.33596 |
| 58805 | 11760 | 0.39304 | 0.31502 |
| 60905 | 12180 | 0.36871 | 0.31937 |
| 63005 | 12600 | 0.3822 | 0.31021 |
| 65105 | 13020 | 0.39962 | 0.3011 |
| 67205 | 13440 | 0.40025 | 0.30807 |
| 69305 | 13860 | 0.38039 | 0.30052 |
| 71405 | 14280 | 0.39943 | 0.3131 |
| 73505 | 14700 | 0.37781 | 0.31214 |
| 75605 | 15120 | 0.40226 | 0.34868 |
| 77705 | 15540 | 0.38989 | 0.30514 |
| 79805 | 15960 | 0.39663 | 0.28807 |
| 81905 | 16380 | 0.40216 | 0.27789 |
| 84005 | 16800 | 0.38749 | 0.29387 |
| 86105 | 17220 | 0.3851 | 0.29712 |
| 88205 | 17640 | 0.41175 | 0.30789 |
| 90305 | 18060 | 0.39961 | 0.30777 |
| 92405 | 18480 | 0.40568 | 0.309 |
| 94505 | 18900 | 0.39139 | 0.30272 |
| 96605 | 19320 | 0.39939 | 0.30135 |
| 98705 | 19740 | 0.40931 | 0.30559 |
| 100805 | 20160 | 0.38029 | 0.30247 |
| 102905 | 20580 | 0.36712 | 0.29928 |
| 105005 | 21000 | 0.38474 | 0.30265 |
| 107105 | 21420 | 0.35746 | 0.30137 |
| 109205 | 21840 | 0.38508 | 0.30358 |
| 111305 | 22260 | 0.41162 | 0.30465 |
| 113405 | 22680 | 0.36731 | 0.29118 |
| 115505 | 23100 | 0.37676 | 0.30173 |
| 117605 | 23520 | 0.36528 | 0.29987 |
| 119705 | 23940 | 0.42573 | 0.30089 |
| 121805 | 24360 | 0.36647 | 0.29829 |
| 123905 | 24780 | 0.36727 | 0.30747 |
| 126005 | 25200 | 0.38322 | 0.29023 |
| 128105 | 25620 | 0.36177 | 0.30265 |
| 130205 | 26040 | 0.37685 | 0.2963 |
| 132305 | 26460 | 0.3486 | 0.29912 |
| 134405 | 26880 | 0.36652 | 0.29586 |
| 136505 | 27300 | 0.35446 | 0.29158 |
| 138605 | 27720 | 0.36249 | 0.28858 |
| 140705 | 28140 | 0.35665 | 0.29069 |
| 142805 | 28560 | 0.36228 | 0.29391 |
| 144905 | 28980 | 0.35498 | 0.28924 |
| 147005 | 29400 | 0.37991 | 0.29575 |
| 149105 | 29820 | 0.38364 | 0.30399 |
| 151205 | 30240 | 0.35558 | 0.28922 |
| 153305 | 30660 | 0.34579 | 0.29166 |
| 155405 | 31080 | 0.33959 | 0.28914 |
| 157505 | 31500 | 0.35874 | 0.2892 |
| 159605 | 31920 | 0.3409 | 0.29411 |
| 161705 | 32340 | 0.34527 | 0.30016 |
| 163805 | 32760 | 0.35307 | 0.28959 |
| 165905 | 33180 | 0.34191 | 0.2939 |
| 168005 | 33600 | 0.34425 | 0.2882 |
| 170105 | 34020 | 0.34192 | 0.28815 |
| 172205 | 34440 | 0.33749 | 0.29186 |
| 174305 | 34860 | 0.35227 | 0.28525 |
| 176405 | 35280 | 0.33944 | 0.28892 |
| 178505 | 35700 | 0.34168 | 0.29931 |
| 180605 | 36120 | 0.34074 | 0.30054 |
| 182705 | 36540 | 0.34148 | 0.30041 |
| 184805 | 36960 | 0.35512 | 0.3024 |
| 186905 | 37380 | 0.35248 | 0.3072 |
| 189005 | 37800 | 0.36176 | 0.30276 |
| 191105 | 38220 | 0.34079 | 0.31678 |
| 193205 | 38640 | 0.33757 | 0.31014 |
| 195305 | 39060 | 0.34545 | 0.31677 |
| 197405 | 39480 | 0.33813 | 0.31608 |
| 199505 | 39900 | 0.34953 | 0.31778 |
| 201605 | 40320 | 0.33793 | 0.32608 |
| 203705 | 40740 | 0.34087 | 0.33504 |
| 205805 | 41160 | 0.34745 | 0.32094 |
| 207905 | 41580 | 0.34635 | 0.32349 |

</details>
