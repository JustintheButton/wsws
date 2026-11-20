# a40_w_written_cm_d10_s44

State: **completed**. Record made 2026-11-20 11:46:35 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_cm_d10_s44

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs (network written from this demo count's own information) |
| training demonstrations | 10 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | cm_d10_s44.md |
| reply file sha256 | a4498058b9c7f2039ee3fccd066794dc4409977432b21dbd0714e32875109ceb |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 338 / 470 / 165816 |
| written on top of | random_init |
| largest written value | 7 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.17661 (after 5 steps) |
| best score | 0.52655 (after 6305 steps) |
| mean of the last 10 evaluations | 0.313 |
| lowest of the last 10 evaluations | 0.30087 |
| last evaluation | 0.30204 (after 207905 steps) |
| score from training start positions, last evaluation | 0.40787 |
| first reached 0.5 | 6305 steps (= epoch 150.12 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.09018 / 7.2784e-06 |
| validation loss, first / lowest / last | 0.089595 / 0.024838 / 0.10339 |
| action error of the sampling diagnostic, last | 0.019517 |
| largest gradient norm | 3.247 |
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
| started | 2026-11-19 22:49:18 UTC |
| ended | 2026-11-20 10:30:24 UTC |
| wall-clock time (hours) | 11.685 |
| of which training steps | 7.8903 |
| of which rollouts | 2.3438 |
| of which validation | 0.41146 |
| of which sampling diagnostic | 0.88789 |
| of which checkpoints | 0.096672 |
| in no phase (start-up, pauses, restarts) | 0.054734 |
| steps per second while training | 7.3931 |
| seconds per rollout | 84.378 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_cm_d10_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_cm_d10_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.09047 0.09132 0.086922 0.091523 0.090662 0.083772 0.094526 0.077825 0.080031 0.086345 |

## Overrides on the command line

```
- training.seed=44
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
- [cm_d10_s44.md](cm_d10_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.17661 | 0.27722 |
| 2105 | 420 | 0.46897 | 0.41958 |
| 4205 | 840 | 0.47442 | 0.27098 |
| 6305 | 1260 | 0.52655 | 0.42273 |
| 8405 | 1680 | 0.48448 | 0.43473 |
| 10505 | 2100 | 0.51206 | 0.42327 |
| 12605 | 2520 | 0.4977 | 0.48538 |
| 14705 | 2940 | 0.49865 | 0.36267 |
| 16805 | 3360 | 0.4725 | 0.43453 |
| 18905 | 3780 | 0.47103 | 0.35041 |
| 21005 | 4200 | 0.45867 | 0.34332 |
| 23105 | 4620 | 0.49392 | 0.52742 |
| 25205 | 5040 | 0.44329 | 0.5417 |
| 27305 | 5460 | 0.44483 | 0.53031 |
| 29405 | 5880 | 0.45917 | 0.54798 |
| 31505 | 6300 | 0.44853 | 0.44398 |
| 33605 | 6720 | 0.44771 | 0.54174 |
| 35705 | 7140 | 0.43105 | 0.5046 |
| 37805 | 7560 | 0.45935 | 0.53303 |
| 39905 | 7980 | 0.45458 | 0.53939 |
| 42005 | 8400 | 0.44951 | 0.40646 |
| 44105 | 8820 | 0.41568 | 0.48332 |
| 46205 | 9240 | 0.45998 | 0.43019 |
| 48305 | 9660 | 0.46985 | 0.41047 |
| 50405 | 10080 | 0.42058 | 0.41782 |
| 52505 | 10500 | 0.39977 | 0.41623 |
| 54605 | 10920 | 0.42239 | 0.40561 |
| 56705 | 11340 | 0.36869 | 0.41214 |
| 58805 | 11760 | 0.41138 | 0.40775 |
| 60905 | 12180 | 0.39609 | 0.38588 |
| 63005 | 12600 | 0.37879 | 0.41526 |
| 65105 | 13020 | 0.41117 | 0.41955 |
| 67205 | 13440 | 0.39066 | 0.40994 |
| 69305 | 13860 | 0.39756 | 0.41666 |
| 71405 | 14280 | 0.35405 | 0.40687 |
| 73505 | 14700 | 0.38086 | 0.40593 |
| 75605 | 15120 | 0.37759 | 0.40877 |
| 77705 | 15540 | 0.37024 | 0.4055 |
| 79805 | 15960 | 0.38008 | 0.40969 |
| 81905 | 16380 | 0.32761 | 0.41328 |
| 84005 | 16800 | 0.38221 | 0.40302 |
| 86105 | 17220 | 0.37672 | 0.40894 |
| 88205 | 17640 | 0.35946 | 0.4159 |
| 90305 | 18060 | 0.36852 | 0.40175 |
| 92405 | 18480 | 0.36002 | 0.40895 |
| 94505 | 18900 | 0.36027 | 0.39974 |
| 96605 | 19320 | 0.34491 | 0.4073 |
| 98705 | 19740 | 0.33184 | 0.40862 |
| 100805 | 20160 | 0.35404 | 0.40629 |
| 102905 | 20580 | 0.34096 | 0.40551 |
| 105005 | 21000 | 0.33185 | 0.40804 |
| 107105 | 21420 | 0.33627 | 0.40366 |
| 109205 | 21840 | 0.34157 | 0.40181 |
| 111305 | 22260 | 0.32716 | 0.40819 |
| 113405 | 22680 | 0.32734 | 0.40538 |
| 115505 | 23100 | 0.33508 | 0.40415 |
| 117605 | 23520 | 0.31199 | 0.40447 |
| 119705 | 23940 | 0.35979 | 0.40782 |
| 121805 | 24360 | 0.33455 | 0.407 |
| 123905 | 24780 | 0.33259 | 0.40533 |
| 126005 | 25200 | 0.35951 | 0.40565 |
| 128105 | 25620 | 0.32995 | 0.40481 |
| 130205 | 26040 | 0.33056 | 0.40787 |
| 132305 | 26460 | 0.34425 | 0.40488 |
| 134405 | 26880 | 0.33593 | 0.40632 |
| 136505 | 27300 | 0.3408 | 0.40557 |
| 138605 | 27720 | 0.3542 | 0.40659 |
| 140705 | 28140 | 0.32122 | 0.40298 |
| 142805 | 28560 | 0.33112 | 0.41116 |
| 144905 | 28980 | 0.33278 | 0.40362 |
| 147005 | 29400 | 0.32974 | 0.40488 |
| 149105 | 29820 | 0.33463 | 0.40571 |
| 151205 | 30240 | 0.33058 | 0.40188 |
| 153305 | 30660 | 0.32965 | 0.40914 |
| 155405 | 31080 | 0.32881 | 0.4108 |
| 157505 | 31500 | 0.33241 | 0.40805 |
| 159605 | 31920 | 0.32619 | 0.40499 |
| 161705 | 32340 | 0.33452 | 0.41056 |
| 163805 | 32760 | 0.34692 | 0.41418 |
| 165905 | 33180 | 0.33049 | 0.40786 |
| 168005 | 33600 | 0.33488 | 0.40822 |
| 170105 | 34020 | 0.33154 | 0.40825 |
| 172205 | 34440 | 0.33158 | 0.40666 |
| 174305 | 34860 | 0.33427 | 0.41064 |
| 176405 | 35280 | 0.32463 | 0.40799 |
| 178505 | 35700 | 0.32015 | 0.41068 |
| 180605 | 36120 | 0.32072 | 0.40633 |
| 182705 | 36540 | 0.32591 | 0.40915 |
| 184805 | 36960 | 0.32137 | 0.41418 |
| 186905 | 37380 | 0.31738 | 0.40589 |
| 189005 | 37800 | 0.31642 | 0.40853 |
| 191105 | 38220 | 0.31556 | 0.41265 |
| 193205 | 38640 | 0.31295 | 0.41275 |
| 195305 | 39060 | 0.31283 | 0.41246 |
| 197405 | 39480 | 0.32442 | 0.40707 |
| 199505 | 39900 | 0.30983 | 0.41005 |
| 201605 | 40320 | 0.32244 | 0.41019 |
| 203705 | 40740 | 0.31266 | 0.41026 |
| 205805 | 41160 | 0.30087 | 0.40978 |
| 207905 | 41580 | 0.30204 | 0.40787 |

</details>
