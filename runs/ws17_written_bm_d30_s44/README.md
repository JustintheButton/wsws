# ws17_written_bm_d30_s44

State: **completed**. Record made 2026-11-18 21:10:05 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_bm_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | b_records_d30.md |
| reply file sha256 | 287f86d48fe567819d028d3bfc7c25822ed45f9673148b022fa8eb2eacccd950 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1368 / 2388 / 4603346 |
| written on top of | random_init |
| largest written value | 100 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.093518 (after 14 steps) |
| best score | 0.65101 (after 37814 steps) |
| mean of the last 10 evaluations | 0.53533 |
| lowest of the last 10 evaluations | 0.52553 |
| last evaluation | 0.54007 (after 207914 steps) |
| score from training start positions, last evaluation | 0.67099 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.093211 / 1.5953e-05 |
| validation loss, first / lowest / last | 0.090947 / 0.015417 / 0.095564 |
| action error of the sampling diagnostic, last | 0.077265 |
| largest gradient norm | 2.2319 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | ws17 RTX A5000 |
| host name | iris-ws-17.stanford.edu |
| GPU | NVIDIA RTX A5000 24 GB (shared with another user's job) |
| note | none |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-18 11:00:09 UTC |
| ended | 2026-11-18 18:24:41 UTC |
| wall-clock time (hours) | 7.4088 |
| of which training steps | 4.9822 |
| of which rollouts | 1.5863 |
| of which validation | 0.23544 |
| of which sampling diagnostic | 0.56526 |
| of which checkpoints | 0.033799 |
| in no phase (start-up, pauses, restarts) | 0.0058746 |
| steps per second while training | 11.708 |
| seconds per rollout | 57.106 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_bm_d30_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_bm_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
| training demonstrations (max_train_episodes) | 30 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 15000 |
| batch size | 256 |
| evaluation every (epochs) | 150 |
| checkpoint every (epochs) | 150 |
| keep the last checkpoint | yes |
| validation every (epochs) | 30 |
| sampling diagnostic every (epochs) | 15 |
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
| validation every | 420 steps (30 epochs of 14 steps) |
| validation passes (spacings that differ) | 500 / 0 |
| evaluation every | 2100 steps (150 epochs of 14 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (15 epochs of 14 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.10032 0.10715 0.093257 0.091983 0.095466 0.09381 0.07981 0.083844 0.095508 0.084544 |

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
- task.dataset.max_train_episodes=30
- training.num_epochs=15000
- training.rollout_every=150
- training.checkpoint_every=150
- training.val_every=30
- training.sample_every=15
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [b_records_d30.md](b_records_d30.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.093518 | 0.11145 |
| 2114 | 150 | 0.59545 | 0.57328 |
| 4214 | 300 | 0.56795 | 0.71699 |
| 6314 | 450 | 0.5816 | 0.82431 |
| 8414 | 600 | 0.54756 | 0.60996 |
| 10514 | 750 | 0.56715 | 0.70379 |
| 12614 | 900 | 0.56598 | 0.69648 |
| 14714 | 1050 | 0.63639 | 0.72631 |
| 16814 | 1200 | 0.61468 | 0.71556 |
| 18914 | 1350 | 0.62266 | 0.81629 |
| 21014 | 1500 | 0.6103 | 0.81535 |
| 23114 | 1650 | 0.60783 | 0.82714 |
| 25214 | 1800 | 0.62191 | 0.83065 |
| 27314 | 1950 | 0.54371 | 0.69574 |
| 29414 | 2100 | 0.59224 | 0.8283 |
| 31514 | 2250 | 0.62647 | 0.798 |
| 33614 | 2400 | 0.63663 | 0.81699 |
| 35714 | 2550 | 0.60983 | 0.82733 |
| 37814 | 2700 | 0.65101 | 0.8255 |
| 39914 | 2850 | 0.56603 | 0.83126 |
| 42014 | 3000 | 0.6041 | 0.83139 |
| 44114 | 3150 | 0.63128 | 0.82459 |
| 46214 | 3300 | 0.58789 | 0.69901 |
| 48314 | 3450 | 0.59601 | 0.69665 |
| 50414 | 3600 | 0.60143 | 0.80621 |
| 52514 | 3750 | 0.61351 | 0.80664 |
| 54614 | 3900 | 0.59866 | 0.83007 |
| 56714 | 4050 | 0.52441 | 0.69799 |
| 58814 | 4200 | 0.56939 | 0.83146 |
| 60914 | 4350 | 0.59844 | 0.82863 |
| 63014 | 4500 | 0.56293 | 0.83326 |
| 65114 | 4650 | 0.60032 | 0.82085 |
| 67214 | 4800 | 0.57486 | 0.83073 |
| 69314 | 4950 | 0.63534 | 0.81696 |
| 71414 | 5100 | 0.54135 | 0.81342 |
| 73514 | 5250 | 0.61633 | 0.81381 |
| 75614 | 5400 | 0.59978 | 0.82843 |
| 77714 | 5550 | 0.59921 | 0.81925 |
| 79814 | 5700 | 0.58598 | 0.83276 |
| 81914 | 5850 | 0.58414 | 0.83381 |
| 84014 | 6000 | 0.56456 | 0.82331 |
| 86114 | 6150 | 0.57484 | 0.82182 |
| 88214 | 6300 | 0.55841 | 0.82109 |
| 90314 | 6450 | 0.57846 | 0.82746 |
| 92414 | 6600 | 0.58601 | 0.81827 |
| 94514 | 6750 | 0.55328 | 0.82038 |
| 96614 | 6900 | 0.56512 | 0.81143 |
| 98714 | 7050 | 0.60535 | 0.82143 |
| 100814 | 7200 | 0.55549 | 0.82652 |
| 102914 | 7350 | 0.56188 | 0.79819 |
| 105014 | 7500 | 0.60005 | 0.81675 |
| 107114 | 7650 | 0.59724 | 0.81763 |
| 109214 | 7800 | 0.58333 | 0.81431 |
| 111314 | 7950 | 0.55491 | 0.83201 |
| 113414 | 8100 | 0.55409 | 0.80959 |
| 115514 | 8250 | 0.57489 | 0.81694 |
| 117614 | 8400 | 0.54936 | 0.81459 |
| 119714 | 8550 | 0.53461 | 0.81768 |
| 121814 | 8700 | 0.56705 | 0.83085 |
| 123914 | 8850 | 0.51913 | 0.82024 |
| 126014 | 9000 | 0.58 | 0.8278 |
| 128114 | 9150 | 0.5901 | 0.79759 |
| 130214 | 9300 | 0.60263 | 0.83416 |
| 132314 | 9450 | 0.57851 | 0.82364 |
| 134414 | 9600 | 0.58841 | 0.83069 |
| 136514 | 9750 | 0.52488 | 0.8261 |
| 138614 | 9900 | 0.55286 | 0.8299 |
| 140714 | 10050 | 0.56297 | 0.82068 |
| 142814 | 10200 | 0.58417 | 0.79217 |
| 144914 | 10350 | 0.59491 | 0.83432 |
| 147014 | 10500 | 0.56 | 0.81858 |
| 149114 | 10650 | 0.53824 | 0.82394 |
| 151214 | 10800 | 0.56741 | 0.81974 |
| 153314 | 10950 | 0.56814 | 0.81582 |
| 155414 | 11100 | 0.56833 | 0.80835 |
| 157514 | 11250 | 0.53507 | 0.80589 |
| 159614 | 11400 | 0.54953 | 0.80799 |
| 161714 | 11550 | 0.55363 | 0.83317 |
| 163814 | 11700 | 0.54657 | 0.83431 |
| 165914 | 11850 | 0.56529 | 0.82865 |
| 168014 | 12000 | 0.54932 | 0.82912 |
| 170114 | 12150 | 0.56859 | 0.8063 |
| 172214 | 12300 | 0.54015 | 0.83327 |
| 174314 | 12450 | 0.54579 | 0.80663 |
| 176414 | 12600 | 0.54615 | 0.80619 |
| 178514 | 12750 | 0.55508 | 0.8101 |
| 180614 | 12900 | 0.54917 | 0.83391 |
| 182714 | 13050 | 0.56616 | 0.83422 |
| 184814 | 13200 | 0.55815 | 0.83343 |
| 186914 | 13350 | 0.52137 | 0.83237 |
| 189014 | 13500 | 0.53801 | 0.80895 |
| 191114 | 13650 | 0.53636 | 0.81157 |
| 193214 | 13800 | 0.53409 | 0.83124 |
| 195314 | 13950 | 0.53455 | 0.71179 |
| 197414 | 14100 | 0.53784 | 0.69859 |
| 199514 | 14250 | 0.52553 | 0.73537 |
| 201614 | 14400 | 0.53255 | 0.69927 |
| 203714 | 14550 | 0.52589 | 0.69697 |
| 205814 | 14700 | 0.54838 | 0.68544 |
| 207914 | 14850 | 0.54007 | 0.67099 |

</details>
