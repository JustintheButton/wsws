# modal_written_a_d30_s44

State: **completed**. Record made 2026-11-17 20:32:40 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/modal_written_a_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes (network written with 90-demo information, reused at this demo count) |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | a_all.md |
| reply file sha256 | d0d6f951e603441e8772975a995370dc425f2d61e1bc81ef4e65a9d74adbca8a |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 1725 / 1922 / 16700735 |
| written on top of | random_init |
| largest written value | 20000 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10454 (after 14 steps) |
| best score | 0.6262 (after 46214 steps) |
| mean of the last 10 evaluations | 0.49733 |
| lowest of the last 10 evaluations | 0.48484 |
| last evaluation | 0.49457 (after 207914 steps) |
| score from training start positions, last evaluation | 0.82257 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.059887 / 2.76e-05 |
| validation loss, first / lowest / last | 0.059897 / 0.013938 / 0.10319 |
| action error of the sampling diagnostic, last | 26.84 |
| largest gradient norm | 8.3488 |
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
| started | 2026-11-17 12:32:14 UTC |
| ended | 2026-11-17 18:09:33 UTC |
| wall-clock time (hours) | 5.6219 |
| of which training steps | 3.8891 |
| of which rollouts | 1.1303 |
| of which validation | 0.15261 |
| of which sampling diagnostic | 0.3623 |
| of which checkpoints | 0.072611 |
| in no phase (start-up, pauses, restarts) | 0.014996 |
| steps per second while training | 14.999 |
| seconds per rollout | 40.689 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | Modal volume wsw-run (workspace cs229aa2): runs/modal_written_a_d30_s44 |
| final checkpoint on that machine | Modal volume wsw-run (workspace cs229aa2): runs/modal_written_a_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.065503 0.06653 0.060504 0.059661 0.059932 0.058353 0.052663 0.0568 0.059416 0.057646 |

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
- [a_all.md](a_all.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.10454 | 0.15513 |
| 2114 | 150 | 0.53036 | 0.64815 |
| 4214 | 300 | 0.56371 | 0.90615 |
| 6314 | 450 | 0.55962 | 0.86501 |
| 8414 | 600 | 0.56378 | 0.84055 |
| 10514 | 750 | 0.61168 | 0.9607 |
| 12614 | 900 | 0.56415 | 0.92256 |
| 14714 | 1050 | 0.57027 | 0.8189 |
| 16814 | 1200 | 0.59456 | 0.84431 |
| 18914 | 1350 | 0.5834 | 0.70271 |
| 21014 | 1500 | 0.62394 | 0.81928 |
| 23114 | 1650 | 0.59831 | 0.82275 |
| 25214 | 1800 | 0.59804 | 0.75696 |
| 27314 | 1950 | 0.58903 | 0.81236 |
| 29414 | 2100 | 0.61177 | 0.82111 |
| 31514 | 2250 | 0.62345 | 0.82034 |
| 33614 | 2400 | 0.59019 | 0.82147 |
| 35714 | 2550 | 0.58489 | 0.82056 |
| 37814 | 2700 | 0.57965 | 0.82493 |
| 39914 | 2850 | 0.61504 | 0.83121 |
| 42014 | 3000 | 0.51368 | 0.8096 |
| 44114 | 3150 | 0.62116 | 0.81556 |
| 46214 | 3300 | 0.6262 | 0.82276 |
| 48314 | 3450 | 0.54764 | 0.82538 |
| 50414 | 3600 | 0.56706 | 0.67288 |
| 52514 | 3750 | 0.58445 | 0.82766 |
| 54614 | 3900 | 0.59813 | 0.82852 |
| 56714 | 4050 | 0.56816 | 0.81038 |
| 58814 | 4200 | 0.59037 | 0.82269 |
| 60914 | 4350 | 0.59656 | 0.82377 |
| 63014 | 4500 | 0.56642 | 0.82394 |
| 65114 | 4650 | 0.5594 | 0.82207 |
| 67214 | 4800 | 0.57813 | 0.82418 |
| 69314 | 4950 | 0.54931 | 0.81097 |
| 71414 | 5100 | 0.55265 | 0.8167 |
| 73514 | 5250 | 0.53454 | 0.8205 |
| 75614 | 5400 | 0.55722 | 0.81994 |
| 77714 | 5550 | 0.5889 | 0.82283 |
| 79814 | 5700 | 0.56602 | 0.83276 |
| 81914 | 5850 | 0.55321 | 0.82141 |
| 84014 | 6000 | 0.58523 | 0.82022 |
| 86114 | 6150 | 0.57416 | 0.81513 |
| 88214 | 6300 | 0.57024 | 0.82537 |
| 90314 | 6450 | 0.58022 | 0.82906 |
| 92414 | 6600 | 0.55947 | 0.82608 |
| 94514 | 6750 | 0.55433 | 0.82358 |
| 96614 | 6900 | 0.58941 | 0.82899 |
| 98714 | 7050 | 0.57173 | 0.82269 |
| 100814 | 7200 | 0.53674 | 0.82337 |
| 102914 | 7350 | 0.51814 | 0.81987 |
| 105014 | 7500 | 0.55625 | 0.83124 |
| 107114 | 7650 | 0.53581 | 0.81914 |
| 109214 | 7800 | 0.5601 | 0.82243 |
| 111314 | 7950 | 0.57031 | 0.82115 |
| 113414 | 8100 | 0.51949 | 0.81878 |
| 115514 | 8250 | 0.53518 | 0.81731 |
| 117614 | 8400 | 0.5402 | 0.82192 |
| 119714 | 8550 | 0.59173 | 0.81146 |
| 121814 | 8700 | 0.55093 | 0.81179 |
| 123914 | 8850 | 0.56361 | 0.8256 |
| 126014 | 9000 | 0.5608 | 0.82083 |
| 128114 | 9150 | 0.55583 | 0.82405 |
| 130214 | 9300 | 0.51823 | 0.82725 |
| 132314 | 9450 | 0.54901 | 0.83031 |
| 134414 | 9600 | 0.52169 | 0.82476 |
| 136514 | 9750 | 0.56178 | 0.81132 |
| 138614 | 9900 | 0.54018 | 0.82368 |
| 140714 | 10050 | 0.52616 | 0.82404 |
| 142814 | 10200 | 0.51602 | 0.80847 |
| 144914 | 10350 | 0.49187 | 0.82216 |
| 147014 | 10500 | 0.53348 | 0.82809 |
| 149114 | 10650 | 0.52151 | 0.81999 |
| 151214 | 10800 | 0.54513 | 0.82777 |
| 153314 | 10950 | 0.53462 | 0.81736 |
| 155414 | 11100 | 0.51543 | 0.81615 |
| 157514 | 11250 | 0.52281 | 0.8232 |
| 159614 | 11400 | 0.50985 | 0.82148 |
| 161714 | 11550 | 0.5169 | 0.82165 |
| 163814 | 11700 | 0.5397 | 0.82116 |
| 165914 | 11850 | 0.52475 | 0.83226 |
| 168014 | 12000 | 0.56792 | 0.81837 |
| 170114 | 12150 | 0.50617 | 0.82198 |
| 172214 | 12300 | 0.49845 | 0.81964 |
| 174314 | 12450 | 0.53116 | 0.82057 |
| 176414 | 12600 | 0.51283 | 0.82472 |
| 178514 | 12750 | 0.51325 | 0.81941 |
| 180614 | 12900 | 0.49085 | 0.82935 |
| 182714 | 13050 | 0.50036 | 0.82295 |
| 184814 | 13200 | 0.52854 | 0.82101 |
| 186914 | 13350 | 0.51958 | 0.82696 |
| 189014 | 13500 | 0.50971 | 0.82396 |
| 191114 | 13650 | 0.48484 | 0.82379 |
| 193214 | 13800 | 0.50656 | 0.80887 |
| 195314 | 13950 | 0.48505 | 0.82497 |
| 197414 | 14100 | 0.50729 | 0.82607 |
| 199514 | 14250 | 0.49357 | 0.82484 |
| 201614 | 14400 | 0.4932 | 0.82394 |
| 203714 | 14550 | 0.49229 | 0.81906 |
| 205814 | 14700 | 0.50617 | 0.81831 |
| 207914 | 14850 | 0.49457 | 0.82257 |

</details>
