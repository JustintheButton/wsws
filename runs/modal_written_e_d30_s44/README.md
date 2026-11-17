# modal_written_e_d30_s44

State: **completed**. Record made 2026-11-17 20:46:14 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/modal_written_e_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | e_demos_d30.md |
| reply file sha256 | ce4e9d51b9866ca092a84f5b56c2b43e68887a261abec938849282d3cb749acf |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 1095 / 1095 / 2435255 |
| written on top of | random_init |
| largest written value | 1e+05 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10426 (after 14 steps) |
| best score | 0.61573 (after 4214 steps) |
| mean of the last 10 evaluations | 0.4999 |
| lowest of the last 10 evaluations | 0.47874 |
| last evaluation | 0.47874 (after 207914 steps) |
| score from training start positions, last evaluation | 0.80115 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.083247 / 2.3405e-05 |
| validation loss, first / lowest / last | 0.081501 / 0.0144 / 0.10591 |
| action error of the sampling diagnostic, last | 26.172 |
| largest gradient norm | 20.751 |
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
| started | 2026-11-17 15:50:28 UTC |
| ended | 2026-11-17 20:42:47 UTC |
| wall-clock time (hours) | 4.8717 |
| of which training steps | 3.4951 |
| of which rollouts | 0.8462 |
| of which validation | 0.13636 |
| of which sampling diagnostic | 0.32668 |
| of which checkpoints | 0.056883 |
| in no phase (start-up, pauses, restarts) | 0.010459 |
| steps per second while training | 16.69 |
| seconds per rollout | 30.463 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | Modal volume wsw-run (workspace cs229aa2): runs/modal_written_e_d30_s44 |
| final checkpoint on that machine | Modal volume wsw-run (workspace cs229aa2): runs/modal_written_e_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.087966 0.099777 0.08312 0.078715 0.086114 0.087827 0.069776 0.074907 0.083586 0.073609 |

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
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [e_demos_d30.md](e_demos_d30.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.10426 | 0.21806 |
| 2114 | 150 | 0.60695 | 0.73024 |
| 4214 | 300 | 0.61573 | 0.81092 |
| 6314 | 450 | 0.55001 | 0.68059 |
| 8414 | 600 | 0.5275 | 0.66767 |
| 10514 | 750 | 0.59663 | 0.83162 |
| 12614 | 900 | 0.55173 | 0.82785 |
| 14714 | 1050 | 0.55956 | 0.72349 |
| 16814 | 1200 | 0.56261 | 0.82946 |
| 18914 | 1350 | 0.49792 | 0.82355 |
| 21014 | 1500 | 0.57772 | 0.72059 |
| 23114 | 1650 | 0.57172 | 0.74774 |
| 25214 | 1800 | 0.54826 | 0.8306 |
| 27314 | 1950 | 0.55592 | 0.75371 |
| 29414 | 2100 | 0.52329 | 0.82698 |
| 31514 | 2250 | 0.55085 | 0.83302 |
| 33614 | 2400 | 0.53369 | 0.82865 |
| 35714 | 2550 | 0.52038 | 0.83181 |
| 37814 | 2700 | 0.52804 | 0.75866 |
| 39914 | 2850 | 0.54384 | 0.81216 |
| 42014 | 3000 | 0.52908 | 0.76226 |
| 44114 | 3150 | 0.52554 | 0.8124 |
| 46214 | 3300 | 0.56653 | 0.82161 |
| 48314 | 3450 | 0.5283 | 0.83366 |
| 50414 | 3600 | 0.54314 | 0.82858 |
| 52514 | 3750 | 0.60003 | 0.82778 |
| 54614 | 3900 | 0.51697 | 0.82899 |
| 56714 | 4050 | 0.52421 | 0.8256 |
| 58814 | 4200 | 0.542 | 0.83471 |
| 60914 | 4350 | 0.56206 | 0.83306 |
| 63014 | 4500 | 0.54147 | 0.82553 |
| 65114 | 4650 | 0.51935 | 0.83381 |
| 67214 | 4800 | 0.55331 | 0.8283 |
| 69314 | 4950 | 0.51999 | 0.82262 |
| 71414 | 5100 | 0.50909 | 0.825 |
| 73514 | 5250 | 0.51163 | 0.82334 |
| 75614 | 5400 | 0.56126 | 0.82747 |
| 77714 | 5550 | 0.52718 | 0.83329 |
| 79814 | 5700 | 0.52963 | 0.82983 |
| 81914 | 5850 | 0.5417 | 0.82605 |
| 84014 | 6000 | 0.54704 | 0.83096 |
| 86114 | 6150 | 0.51764 | 0.83127 |
| 88214 | 6300 | 0.51929 | 0.82403 |
| 90314 | 6450 | 0.50474 | 0.82959 |
| 92414 | 6600 | 0.49397 | 0.82501 |
| 94514 | 6750 | 0.52366 | 0.8324 |
| 96614 | 6900 | 0.52269 | 0.81708 |
| 98714 | 7050 | 0.56694 | 0.82487 |
| 100814 | 7200 | 0.53566 | 0.82748 |
| 102914 | 7350 | 0.48147 | 0.83013 |
| 105014 | 7500 | 0.53689 | 0.83201 |
| 107114 | 7650 | 0.52293 | 0.77007 |
| 109214 | 7800 | 0.51752 | 0.8237 |
| 111314 | 7950 | 0.5119 | 0.83428 |
| 113414 | 8100 | 0.51767 | 0.82664 |
| 115514 | 8250 | 0.50717 | 0.81855 |
| 117614 | 8400 | 0.54679 | 0.71472 |
| 119714 | 8550 | 0.50271 | 0.82095 |
| 121814 | 8700 | 0.51664 | 0.82387 |
| 123914 | 8850 | 0.5165 | 0.82602 |
| 126014 | 9000 | 0.50392 | 0.82534 |
| 128114 | 9150 | 0.50087 | 0.70055 |
| 130214 | 9300 | 0.52289 | 0.82888 |
| 132314 | 9450 | 0.50579 | 0.82321 |
| 134414 | 9600 | 0.52885 | 0.82616 |
| 136514 | 9750 | 0.5062 | 0.83239 |
| 138614 | 9900 | 0.52536 | 0.81801 |
| 140714 | 10050 | 0.51751 | 0.83255 |
| 142814 | 10200 | 0.5052 | 0.80788 |
| 144914 | 10350 | 0.51358 | 0.83041 |
| 147014 | 10500 | 0.5103 | 0.83067 |
| 149114 | 10650 | 0.52295 | 0.7041 |
| 151214 | 10800 | 0.52037 | 0.82723 |
| 153314 | 10950 | 0.51829 | 0.82016 |
| 155414 | 11100 | 0.53833 | 0.81282 |
| 157514 | 11250 | 0.50602 | 0.79937 |
| 159614 | 11400 | 0.48984 | 0.69297 |
| 161714 | 11550 | 0.54334 | 0.82278 |
| 163814 | 11700 | 0.50276 | 0.69174 |
| 165914 | 11850 | 0.51288 | 0.8194 |
| 168014 | 12000 | 0.4963 | 0.8246 |
| 170114 | 12150 | 0.53242 | 0.8231 |
| 172214 | 12300 | 0.49688 | 0.82028 |
| 174314 | 12450 | 0.51614 | 0.80527 |
| 176414 | 12600 | 0.5073 | 0.80969 |
| 178514 | 12750 | 0.49956 | 0.69797 |
| 180614 | 12900 | 0.52242 | 0.62953 |
| 182714 | 13050 | 0.49003 | 0.7475 |
| 184814 | 13200 | 0.5212 | 0.74082 |
| 186914 | 13350 | 0.5213 | 0.62227 |
| 189014 | 13500 | 0.50693 | 0.74049 |
| 191114 | 13650 | 0.50824 | 0.76452 |
| 193214 | 13800 | 0.5255 | 0.74245 |
| 195314 | 13950 | 0.49669 | 0.62066 |
| 197414 | 14100 | 0.48192 | 0.69114 |
| 199514 | 14250 | 0.49872 | 0.76316 |
| 201614 | 14400 | 0.49442 | 0.62757 |
| 203714 | 14550 | 0.51489 | 0.62964 |
| 205814 | 14700 | 0.49296 | 0.81394 |
| 207914 | 14850 | 0.47874 | 0.80115 |

</details>
