# ws17_written_cm_d30_s44

State: **completed**. Record made 2026-11-18 21:10:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_cm_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | c_probe_d30.md |
| reply file sha256 | 384fa54869beef052d75ac88ca17934845b116d224ec4e78be2dd38598ad5085 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 827 / 983 / 1556162 |
| written on top of | random_init |
| largest written value | 5000 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12655 (after 14 steps) |
| best score | 0.70697 (after 18914 steps) |
| mean of the last 10 evaluations | 0.55154 |
| lowest of the last 10 evaluations | 0.526 |
| last evaluation | 0.54557 (after 207914 steps) |
| score from training start positions, last evaluation | 0.91328 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.070072 / 2.6314e-05 |
| validation loss, first / lowest / last | 0.06852 / 0.012598 / 0.071897 |
| action error of the sampling diagnostic, last | 0.52385 |
| largest gradient norm | 10.429 |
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
| started | 2026-11-18 03:04:07 UTC |
| ended | 2026-11-18 10:59:47 UTC |
| wall-clock time (hours) | 7.9278 |
| of which training steps | 5.402 |
| of which rollouts | 1.5799 |
| of which validation | 0.26339 |
| of which sampling diagnostic | 0.64182 |
| of which checkpoints | 0.034836 |
| in no phase (start-up, pauses, restarts) | 0.0058287 |
| steps per second while training | 10.798 |
| seconds per rollout | 56.877 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_cm_d30_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_cm_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.075298 0.082032 0.071455 0.070139 0.075854 0.07261 0.059303 0.062851 0.068086 0.065471 |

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
- [c_probe_d30.md](c_probe_d30.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.12655 | 0.11682 |
| 2114 | 150 | 0.64753 | 0.83515 |
| 4214 | 300 | 0.68193 | 0.98101 |
| 6314 | 450 | 0.61702 | 0.81308 |
| 8414 | 600 | 0.62923 | 0.79385 |
| 10514 | 750 | 0.61852 | 0.98075 |
| 12614 | 900 | 0.56967 | 0.91355 |
| 14714 | 1050 | 0.68925 | 0.73708 |
| 16814 | 1200 | 0.64685 | 0.86846 |
| 18914 | 1350 | 0.70697 | 0.83816 |
| 21014 | 1500 | 0.68076 | 0.98608 |
| 23114 | 1650 | 0.63388 | 0.99806 |
| 25214 | 1800 | 0.58933 | 0.91148 |
| 27314 | 1950 | 0.62752 | 0.9956 |
| 29414 | 2100 | 0.59319 | 0.9991 |
| 31514 | 2250 | 0.5838 | 0.99564 |
| 33614 | 2400 | 0.58598 | 0.99392 |
| 35714 | 2550 | 0.61045 | 0.997 |
| 37814 | 2700 | 0.61026 | 0.98463 |
| 39914 | 2850 | 0.60464 | 0.86484 |
| 42014 | 3000 | 0.60369 | 0.92363 |
| 44114 | 3150 | 0.63548 | 0.99492 |
| 46214 | 3300 | 0.60274 | 0.9914 |
| 48314 | 3450 | 0.54905 | 0.98681 |
| 50414 | 3600 | 0.62084 | 0.92175 |
| 52514 | 3750 | 0.59281 | 0.99413 |
| 54614 | 3900 | 0.55848 | 0.99366 |
| 56714 | 4050 | 0.55896 | 0.99883 |
| 58814 | 4200 | 0.57412 | 0.91589 |
| 60914 | 4350 | 0.58105 | 0.98687 |
| 63014 | 4500 | 0.61146 | 0.98542 |
| 65114 | 4650 | 0.56452 | 0.91369 |
| 67214 | 4800 | 0.55001 | 0.91584 |
| 69314 | 4950 | 0.58897 | 0.99119 |
| 71414 | 5100 | 0.6111 | 0.97905 |
| 73514 | 5250 | 0.61759 | 0.92419 |
| 75614 | 5400 | 0.55191 | 0.92552 |
| 77714 | 5550 | 0.60267 | 0.93094 |
| 79814 | 5700 | 0.61468 | 0.92142 |
| 81914 | 5850 | 0.57954 | 0.99592 |
| 84014 | 6000 | 0.62457 | 0.98788 |
| 86114 | 6150 | 0.6045 | 0.99543 |
| 88214 | 6300 | 0.57832 | 0.99447 |
| 90314 | 6450 | 0.59552 | 0.9951 |
| 92414 | 6600 | 0.57908 | 1 |
| 94514 | 6750 | 0.54436 | 0.99699 |
| 96614 | 6900 | 0.57749 | 0.99856 |
| 98714 | 7050 | 0.53766 | 0.98664 |
| 100814 | 7200 | 0.56069 | 0.98003 |
| 102914 | 7350 | 0.5879 | 0.93582 |
| 105014 | 7500 | 0.57834 | 0.99536 |
| 107114 | 7650 | 0.59386 | 0.98632 |
| 109214 | 7800 | 0.60355 | 0.93765 |
| 111314 | 7950 | 0.58642 | 0.99121 |
| 113414 | 8100 | 0.56503 | 0.99269 |
| 115514 | 8250 | 0.5997 | 0.99107 |
| 117614 | 8400 | 0.54939 | 0.98839 |
| 119714 | 8550 | 0.59236 | 0.92049 |
| 121814 | 8700 | 0.58773 | 0.9866 |
| 123914 | 8850 | 0.56902 | 0.99311 |
| 126014 | 9000 | 0.5532 | 0.983 |
| 128114 | 9150 | 0.57003 | 0.94045 |
| 130214 | 9300 | 0.58531 | 0.98569 |
| 132314 | 9450 | 0.55108 | 0.98896 |
| 134414 | 9600 | 0.56621 | 0.99018 |
| 136514 | 9750 | 0.50753 | 0.99465 |
| 138614 | 9900 | 0.53848 | 0.98991 |
| 140714 | 10050 | 0.56449 | 0.98958 |
| 142814 | 10200 | 0.52688 | 0.999 |
| 144914 | 10350 | 0.52172 | 0.92944 |
| 147014 | 10500 | 0.56415 | 0.92434 |
| 149114 | 10650 | 0.52996 | 0.98411 |
| 151214 | 10800 | 0.54961 | 0.99444 |
| 153314 | 10950 | 0.51511 | 0.99461 |
| 155414 | 11100 | 0.55862 | 0.97978 |
| 157514 | 11250 | 0.52274 | 0.9981 |
| 159614 | 11400 | 0.53964 | 0.93608 |
| 161714 | 11550 | 0.55061 | 0.99592 |
| 163814 | 11700 | 0.58357 | 0.99257 |
| 165914 | 11850 | 0.55609 | 0.99258 |
| 168014 | 12000 | 0.538 | 0.9906 |
| 170114 | 12150 | 0.55381 | 0.99767 |
| 172214 | 12300 | 0.53538 | 0.97965 |
| 174314 | 12450 | 0.52891 | 0.99904 |
| 176414 | 12600 | 0.51662 | 0.98306 |
| 178514 | 12750 | 0.52148 | 0.94158 |
| 180614 | 12900 | 0.51973 | 0.99761 |
| 182714 | 13050 | 0.55379 | 0.93811 |
| 184814 | 13200 | 0.54566 | 0.95522 |
| 186914 | 13350 | 0.5482 | 0.98787 |
| 189014 | 13500 | 0.52957 | 0.98827 |
| 191114 | 13650 | 0.526 | 0.98841 |
| 193214 | 13800 | 0.56779 | 0.87725 |
| 195314 | 13950 | 0.57947 | 0.9623 |
| 197414 | 14100 | 0.54426 | 0.98915 |
| 199514 | 14250 | 0.56945 | 0.99288 |
| 201614 | 14400 | 0.52758 | 0.93938 |
| 203714 | 14550 | 0.54907 | 0.99474 |
| 205814 | 14700 | 0.57663 | 0.95383 |
| 207914 | 14850 | 0.54557 | 0.91328 |

</details>
