# modal_written_p_d30_s44

State: **completed**. Record made 2026-11-17 17:39:21 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/modal_written_p_d30_s44

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | p_plain.md |
| reply file sha256 | bc12b55c6a0821b827cc6ad06d784dc8e01c30e2a06667f4d0074afe13afb6fd |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 115 / 461 / 1351 |
| written on top of | zero |
| largest written value | 56568 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.22009 (after 14 steps) |
| best score | 0.22009 (after 14 steps) |
| mean of the last 10 evaluations | 0.097629 |
| lowest of the last 10 evaluations | 0.088004 |
| last evaluation | 0.10658 (after 207914 steps) |
| score from training start positions, last evaluation | 0.21796 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 82.77 / 0.81314 |
| validation loss, first / lowest / last | 82.458 / 0.81297 / 0.81461 |
| action error of the sampling diagnostic, last | 15494 |
| largest gradient norm | 2144.4 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | Modal A10G |
| host name | not recorded (this record was made from the run's files, fetched to another machine) |
| GPU | NVIDIA A10G 24 GB (one per run, not shared; 6 CPU cores, 16 GB memory) |
| note | Modal workspace cs229aa2, launched with modal_wsw.py |
| torch / python | not recorded |
| started | 2026-11-17 12:31:52 UTC |
| ended | 2026-11-17 17:27:06 UTC |
| wall-clock time (hours) | 4.9205 |
| of which training steps | 3.5353 |
| of which rollouts | 0.83106 |
| of which validation | 0.12555 |
| of which sampling diagnostic | 0.30002 |
| of which checkpoints | 0.059864 |
| in no phase (start-up, pauses, restarts) | 0.068639 |
| steps per second while training | 16.5 |
| seconds per rollout | 29.918 |
| restarts from a checkpoint | 1 |
| restart times | 2026-11-17 14:58:34 UTC |
| attempts counted by the queue | not recorded |
| output directory on that machine | Modal volume wsw-run (workspace cs229aa2): runs/modal_written_p_d30_s44 |
| final checkpoint on that machine | Modal volume wsw-run (workspace cs229aa2): runs/modal_written_p_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 77.725 78.5 82.142 87.471 83.114 85.347 84.215 83.209 84.612 82.592 |

## Overrides on the command line

```
- training.seed=44
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/vol/pusht_dp/data/pusht/pusht_cchi_v7_replay.zarr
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
- [restarts.jsonl](restarts.jsonl)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [p_plain.md](p_plain.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.22009 | 0.31722 |
| 2114 | 150 | 0.18935 | 0.15498 |
| 4214 | 300 | 0.14355 | 0.084497 |
| 6314 | 450 | 0.12287 | 0.2114 |
| 8414 | 600 | 0.12996 | 0.072274 |
| 10514 | 750 | 0.12013 | 0.15945 |
| 12614 | 900 | 0.10422 | 0.11123 |
| 14714 | 1050 | 0.10376 | 0.22331 |
| 16814 | 1200 | 0.1218 | 0.1092 |
| 18914 | 1350 | 0.10272 | 0.2767 |
| 21014 | 1500 | 0.12587 | 0.14607 |
| 23114 | 1650 | 0.085789 | 0.14831 |
| 25214 | 1800 | 0.11219 | 0.15044 |
| 27314 | 1950 | 0.10136 | 0.15192 |
| 29414 | 2100 | 0.10446 | 0.24741 |
| 31514 | 2250 | 0.10684 | 0.12865 |
| 33614 | 2400 | 0.10083 | 0.13883 |
| 35714 | 2550 | 0.12466 | 0.19573 |
| 37814 | 2700 | 0.11053 | 0.12831 |
| 39914 | 2850 | 0.10125 | 0.25249 |
| 42014 | 3000 | 0.12323 | 0.16586 |
| 44114 | 3150 | 0.11731 | 0.11459 |
| 46214 | 3300 | 0.073157 | 0.17478 |
| 48314 | 3450 | 0.087492 | 0.20047 |
| 50414 | 3600 | 0.11402 | 0.07737 |
| 52514 | 3750 | 0.1114 | 0.13267 |
| 54614 | 3900 | 0.10221 | 0.20691 |
| 56714 | 4050 | 0.094208 | 0.13292 |
| 58814 | 4200 | 0.13509 | 0.22367 |
| 60914 | 4350 | 0.086051 | 0.17258 |
| 63014 | 4500 | 0.10381 | 0.11206 |
| 65114 | 4650 | 0.1136 | 0.16756 |
| 67214 | 4800 | 0.090779 | 0.11263 |
| 69314 | 4950 | 0.11165 | 0.13449 |
| 71414 | 5100 | 0.098624 | 0.18939 |
| 73514 | 5250 | 0.08644 | 0.14051 |
| 75614 | 5400 | 0.094633 | 0.26316 |
| 77714 | 5550 | 0.11252 | 0.14219 |
| 79814 | 5700 | 0.085456 | 0.1186 |
| 81914 | 5850 | 0.11504 | 0.17293 |
| 84014 | 6000 | 0.11294 | 0.11001 |
| 86114 | 6150 | 0.10817 | 0.18964 |
| 88214 | 6300 | 0.10497 | 0.1383 |
| 90314 | 6450 | 0.10548 | 0.16714 |
| 92414 | 6600 | 0.093734 | 0.24864 |
| 94514 | 6750 | 0.10251 | 0.13151 |
| 96614 | 6900 | 0.084868 | 0.14819 |
| 98714 | 7050 | 0.097686 | 0.1333 |
| 100814 | 7200 | 0.10704 | 0.17418 |
| 102914 | 7350 | 0.095141 | 0.14851 |
| 105014 | 7500 | 0.086729 | 0.12226 |
| 107114 | 7650 | 0.10961 | 0.13606 |
| 109214 | 7800 | 0.091886 | 0.15767 |
| 111314 | 7950 | 0.10224 | 0.090152 |
| 113414 | 8100 | 0.10842 | 0.12709 |
| 115514 | 8250 | 0.11009 | 0.12052 |
| 117614 | 8400 | 0.08719 | 0.076199 |
| 119714 | 8550 | 0.10699 | 0.14832 |
| 121814 | 8700 | 0.087305 | 0.12554 |
| 123914 | 8850 | 0.11217 | 0.084019 |
| 126014 | 9000 | 0.10162 | 0.13199 |
| 128114 | 9150 | 0.092145 | 0.19321 |
| 130214 | 9300 | 0.11202 | 0.20632 |
| 132314 | 9450 | 0.10535 | 0.1282 |
| 134414 | 9600 | 0.10793 | 0.13928 |
| 136514 | 9750 | 0.10685 | 0.17602 |
| 138614 | 9900 | 0.092112 | 0.18971 |
| 140714 | 10050 | 0.099914 | 0.13096 |
| 142814 | 10200 | 0.096635 | 0.18244 |
| 144914 | 10350 | 0.079243 | 0.18468 |
| 147014 | 10500 | 0.11335 | 0.13809 |
| 149114 | 10650 | 0.11125 | 0.14133 |
| 151214 | 10800 | 0.11589 | 0.15893 |
| 153314 | 10950 | 0.1173 | 0.14954 |
| 155414 | 11100 | 0.10557 | 0.16107 |
| 157514 | 11250 | 0.094832 | 0.13564 |
| 159614 | 11400 | 0.096062 | 0.15953 |
| 161714 | 11550 | 0.10038 | 0.24249 |
| 163814 | 11700 | 0.10264 | 0.14251 |
| 165914 | 11850 | 0.11505 | 0.11162 |
| 168014 | 12000 | 0.11036 | 0.089607 |
| 170114 | 12150 | 0.09419 | 0.17987 |
| 172214 | 12300 | 0.090677 | 0.18443 |
| 174314 | 12450 | 0.094366 | 0.10563 |
| 176414 | 12600 | 0.10827 | 0.13961 |
| 178514 | 12750 | 0.11578 | 0.12599 |
| 180614 | 12900 | 0.089063 | 0.086276 |
| 182714 | 13050 | 0.10836 | 0.19618 |
| 184814 | 13200 | 0.11358 | 0.14571 |
| 186914 | 13350 | 0.092217 | 0.093504 |
| 189014 | 13500 | 0.094012 | 0.13917 |
| 191114 | 13650 | 0.10739 | 0.15876 |
| 193214 | 13800 | 0.088004 | 0.22417 |
| 195314 | 13950 | 0.095175 | 0.15287 |
| 197414 | 14100 | 0.095962 | 0.0758 |
| 199514 | 14250 | 0.098084 | 0.16172 |
| 201614 | 14400 | 0.095928 | 0.14596 |
| 203714 | 14550 | 0.10336 | 0.099866 |
| 205814 | 14700 | 0.091792 | 0.11126 |
| 207914 | 14850 | 0.10658 | 0.21796 |

</details>
