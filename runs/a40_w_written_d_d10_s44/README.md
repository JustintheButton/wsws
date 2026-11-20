# a40_w_written_d_d10_s44

State: **completed**. Record made 2026-11-20 04:39:12 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_d_d10_s44

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 10 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | d_d10_s44.md |
| reply file sha256 | 701c58aea3c44189a76e34fc7431dcccdb971d14a2a5590a8a9bdeccc7ce1693 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 124 / 124 / 1392766 |
| written on top of | random_init |
| largest written value | 14 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 42000 / 42000 |
| steps per epoch | 5 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.084148 (after 5 steps) |
| best score | 0.50319 (after 10505 steps) |
| mean of the last 10 evaluations | 0.29185 |
| lowest of the last 10 evaluations | 0.2815 |
| last evaluation | 0.29151 (after 207905 steps) |
| score from training start positions, last evaluation | 0.2452 |
| first reached 0.5 | 10505 steps (= epoch 250.12 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 1.1195 / 1.5661e-05 |
| validation loss, first / lowest / last | 1.1083 / 0.026656 / 0.17102 |
| action error of the sampling diagnostic, last | 0.023327 |
| largest gradient norm | 14.028 |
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
| started | 2026-11-18 23:19:44 UTC |
| ended | 2026-11-19 11:07:34 UTC |
| wall-clock time (hours) | 11.797 |
| of which training steps | 7.9807 |
| of which rollouts | 2.3588 |
| of which validation | 0.40881 |
| of which sampling diagnostic | 0.89085 |
| of which checkpoints | 0.10406 |
| in no phase (start-up, pauses, restarts) | 0.05418 |
| steps per second while training | 7.3093 |
| seconds per rollout | 84.915 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_d_d10_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_d_d10_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 1.1224 1.1241 1.1138 1.119 1.118 1.1241 1.112 1.0994 1.1121 1.1133 |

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
- [d_d10_s44.md](d_d10_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 5 | 0 | 0.084148 | 0.066041 |
| 2105 | 420 | 0.36671 | 0.21745 |
| 4205 | 840 | 0.3995 | 0.29064 |
| 6305 | 1260 | 0.40689 | 0.28798 |
| 8405 | 1680 | 0.44757 | 0.28484 |
| 10505 | 2100 | 0.50319 | 0.27814 |
| 12605 | 2520 | 0.43945 | 0.27526 |
| 14705 | 2940 | 0.42601 | 0.27758 |
| 16805 | 3360 | 0.47211 | 0.23005 |
| 18905 | 3780 | 0.4266 | 0.27669 |
| 21005 | 4200 | 0.40704 | 0.28312 |
| 23105 | 4620 | 0.42424 | 0.26819 |
| 25205 | 5040 | 0.41347 | 0.29449 |
| 27305 | 5460 | 0.42887 | 0.28462 |
| 29405 | 5880 | 0.40643 | 0.27981 |
| 31505 | 6300 | 0.42253 | 0.29897 |
| 33605 | 6720 | 0.39995 | 0.29447 |
| 35705 | 7140 | 0.41774 | 0.29373 |
| 37805 | 7560 | 0.40154 | 0.29139 |
| 39905 | 7980 | 0.39882 | 0.29121 |
| 42005 | 8400 | 0.40078 | 0.30674 |
| 44105 | 8820 | 0.38337 | 0.29503 |
| 46205 | 9240 | 0.35697 | 0.29416 |
| 48305 | 9660 | 0.36115 | 0.29961 |
| 50405 | 10080 | 0.37969 | 0.29681 |
| 52505 | 10500 | 0.38798 | 0.29063 |
| 54605 | 10920 | 0.38029 | 0.28804 |
| 56705 | 11340 | 0.35381 | 0.29664 |
| 58805 | 11760 | 0.35447 | 0.29314 |
| 60905 | 12180 | 0.35965 | 0.28776 |
| 63005 | 12600 | 0.39469 | 0.29075 |
| 65105 | 13020 | 0.34606 | 0.2928 |
| 67205 | 13440 | 0.32469 | 0.29299 |
| 69305 | 13860 | 0.34214 | 0.29394 |
| 71405 | 14280 | 0.37435 | 0.29466 |
| 73505 | 14700 | 0.34495 | 0.29421 |
| 75605 | 15120 | 0.3462 | 0.2954 |
| 77705 | 15540 | 0.38161 | 0.28928 |
| 79805 | 15960 | 0.38675 | 0.29727 |
| 81905 | 16380 | 0.3725 | 0.29724 |
| 84005 | 16800 | 0.36328 | 0.29427 |
| 86105 | 17220 | 0.35676 | 0.29333 |
| 88205 | 17640 | 0.35453 | 0.29714 |
| 90305 | 18060 | 0.36296 | 0.29295 |
| 92405 | 18480 | 0.37978 | 0.29232 |
| 94505 | 18900 | 0.37023 | 0.29315 |
| 96605 | 19320 | 0.35124 | 0.2933 |
| 98705 | 19740 | 0.37025 | 0.29535 |
| 100805 | 20160 | 0.34029 | 0.28747 |
| 102905 | 20580 | 0.35435 | 0.294 |
| 105005 | 21000 | 0.31295 | 0.29218 |
| 107105 | 21420 | 0.36244 | 0.2946 |
| 109205 | 21840 | 0.31041 | 0.29458 |
| 111305 | 22260 | 0.31671 | 0.28767 |
| 113405 | 22680 | 0.32096 | 0.28759 |
| 115505 | 23100 | 0.30653 | 0.29436 |
| 117605 | 23520 | 0.30442 | 0.29393 |
| 119705 | 23940 | 0.31541 | 0.29183 |
| 121805 | 24360 | 0.29597 | 0.29268 |
| 123905 | 24780 | 0.3077 | 0.28982 |
| 126005 | 25200 | 0.28995 | 0.29573 |
| 128105 | 25620 | 0.29667 | 0.29656 |
| 130205 | 26040 | 0.30013 | 0.28906 |
| 132305 | 26460 | 0.29442 | 0.29333 |
| 134405 | 26880 | 0.29242 | 0.29744 |
| 136505 | 27300 | 0.29119 | 0.25495 |
| 138605 | 27720 | 0.28785 | 0.25558 |
| 140705 | 28140 | 0.29315 | 0.29836 |
| 142805 | 28560 | 0.27892 | 0.25443 |
| 144905 | 28980 | 0.29212 | 0.24871 |
| 147005 | 29400 | 0.29762 | 0.252 |
| 149105 | 29820 | 0.30127 | 0.25121 |
| 151205 | 30240 | 0.29715 | 0.25034 |
| 153305 | 30660 | 0.29332 | 0.2526 |
| 155405 | 31080 | 0.29687 | 0.25112 |
| 157505 | 31500 | 0.30096 | 0.24929 |
| 159605 | 31920 | 0.29537 | 0.25427 |
| 161705 | 32340 | 0.29134 | 0.25327 |
| 163805 | 32760 | 0.2982 | 0.2435 |
| 165905 | 33180 | 0.2945 | 0.24604 |
| 168005 | 33600 | 0.28142 | 0.24331 |
| 170105 | 34020 | 0.29962 | 0.243 |
| 172205 | 34440 | 0.30129 | 0.23958 |
| 174305 | 34860 | 0.30734 | 0.24286 |
| 176405 | 35280 | 0.29742 | 0.23985 |
| 178505 | 35700 | 0.30303 | 0.24124 |
| 180605 | 36120 | 0.30054 | 0.2472 |
| 182705 | 36540 | 0.29709 | 0.23776 |
| 184805 | 36960 | 0.29578 | 0.25303 |
| 186905 | 37380 | 0.29982 | 0.24913 |
| 189005 | 37800 | 0.29572 | 0.24043 |
| 191105 | 38220 | 0.29695 | 0.24356 |
| 193205 | 38640 | 0.2905 | 0.24327 |
| 195305 | 39060 | 0.29544 | 0.24758 |
| 197405 | 39480 | 0.29867 | 0.25063 |
| 199505 | 39900 | 0.29744 | 0.2433 |
| 201605 | 40320 | 0.28734 | 0.24802 |
| 203705 | 40740 | 0.28348 | 0.24088 |
| 205805 | 41160 | 0.2815 | 0.25218 |
| 207905 | 41580 | 0.29151 | 0.2452 |

</details>
