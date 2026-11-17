# modal_written_b_d30_s44

State: **completed**. Record made 2026-11-17 20:32:54 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/modal_written_b_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records (network written with 90-demo information, reused at this demo count) |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | b_checkpoints.md |
| reply file sha256 | e5237ea0df45ded375938a1bf557d107a3a090f448d62f8328a89255f18f7817 |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 676 / 1809 / 1800262 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12893 (after 14 steps) |
| best score | 0.59412 (after 44114 steps) |
| mean of the last 10 evaluations | 0.49479 |
| lowest of the last 10 evaluations | 0.47634 |
| last evaluation | 0.49688 (after 207914 steps) |
| score from training start positions, last evaluation | 0.76639 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.041713 / 2.3438e-05 |
| validation loss, first / lowest / last | 0.041564 / 0.01452 / 0.057693 |
| action error of the sampling diagnostic, last | 27.547 |
| largest gradient norm | 10.003 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | Modal A10G |
| host name | not recorded (this record was made from the run's files, fetched to another machine) |
| GPU | NVIDIA A10G 24 GB (one per run, not shared; 6 CPU cores, 16 GB memory) |
| note | Modal workspace modalworkspace3, launched with modal_wsw.py |
| torch / python | not recorded |
| started | 2026-11-17 12:32:28 UTC |
| ended | 2026-11-17 18:08:08 UTC |
| wall-clock time (hours) | 5.5944 |
| of which training steps | 3.8648 |
| of which rollouts | 1.1261 |
| of which validation | 0.15118 |
| of which sampling diagnostic | 0.3613 |
| of which checkpoints | 0.07669 |
| in no phase (start-up, pauses, restarts) | 0.014286 |
| steps per second while training | 15.093 |
| seconds per rollout | 40.541 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | Modal volume wsw-run (workspace modalworkspace3): runs/modal_written_b_d30_s44 |
| final checkpoint on that machine | Modal volume wsw-run (workspace modalworkspace3): runs/modal_written_b_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.043625 0.046184 0.041604 0.039887 0.042746 0.046293 0.035465 0.037545 0.042077 0.040858 |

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
- [b_checkpoints.md](b_checkpoints.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.12893 | 0.17361 |
| 2114 | 150 | 0.56843 | 0.71394 |
| 4214 | 300 | 0.58398 | 0.83035 |
| 6314 | 450 | 0.58166 | 0.9141 |
| 8414 | 600 | 0.57267 | 0.88621 |
| 10514 | 750 | 0.58493 | 0.69081 |
| 12614 | 900 | 0.54685 | 0.99307 |
| 14714 | 1050 | 0.51292 | 0.69927 |
| 16814 | 1200 | 0.56565 | 0.69661 |
| 18914 | 1350 | 0.53673 | 0.8217 |
| 21014 | 1500 | 0.55109 | 0.99685 |
| 23114 | 1650 | 0.53236 | 0.69206 |
| 25214 | 1800 | 0.54998 | 0.83192 |
| 27314 | 1950 | 0.51312 | 0.70115 |
| 29414 | 2100 | 0.57965 | 0.69701 |
| 31514 | 2250 | 0.48662 | 0.82502 |
| 33614 | 2400 | 0.5827 | 0.69312 |
| 35714 | 2550 | 0.51354 | 0.82758 |
| 37814 | 2700 | 0.5315 | 0.82303 |
| 39914 | 2850 | 0.55425 | 0.69997 |
| 42014 | 3000 | 0.5197 | 0.81258 |
| 44114 | 3150 | 0.59412 | 0.8252 |
| 46214 | 3300 | 0.57949 | 0.65877 |
| 48314 | 3450 | 0.54381 | 0.90628 |
| 50414 | 3600 | 0.54538 | 0.83422 |
| 52514 | 3750 | 0.56104 | 0.82412 |
| 54614 | 3900 | 0.56776 | 0.82844 |
| 56714 | 4050 | 0.5132 | 0.78377 |
| 58814 | 4200 | 0.56369 | 0.77324 |
| 60914 | 4350 | 0.56124 | 0.77963 |
| 63014 | 4500 | 0.52909 | 0.72116 |
| 65114 | 4650 | 0.54659 | 0.69168 |
| 67214 | 4800 | 0.56224 | 0.77119 |
| 69314 | 4950 | 0.50937 | 0.67581 |
| 71414 | 5100 | 0.50213 | 0.83072 |
| 73514 | 5250 | 0.53026 | 0.91223 |
| 75614 | 5400 | 0.53605 | 0.81444 |
| 77714 | 5550 | 0.52161 | 0.91674 |
| 79814 | 5700 | 0.50672 | 0.91208 |
| 81914 | 5850 | 0.49468 | 0.91313 |
| 84014 | 6000 | 0.5473 | 0.8364 |
| 86114 | 6150 | 0.52597 | 0.91704 |
| 88214 | 6300 | 0.52117 | 0.95559 |
| 90314 | 6450 | 0.5114 | 0.90635 |
| 92414 | 6600 | 0.49199 | 0.91199 |
| 94514 | 6750 | 0.47431 | 0.88548 |
| 96614 | 6900 | 0.50716 | 0.88747 |
| 98714 | 7050 | 0.54287 | 0.90451 |
| 100814 | 7200 | 0.5068 | 0.92794 |
| 102914 | 7350 | 0.47898 | 0.80166 |
| 105014 | 7500 | 0.49237 | 0.91008 |
| 107114 | 7650 | 0.49618 | 0.78581 |
| 109214 | 7800 | 0.5326 | 0.90445 |
| 111314 | 7950 | 0.52558 | 0.91083 |
| 113414 | 8100 | 0.51689 | 0.89546 |
| 115514 | 8250 | 0.47182 | 0.7714 |
| 117614 | 8400 | 0.52259 | 0.90004 |
| 119714 | 8550 | 0.50165 | 0.783 |
| 121814 | 8700 | 0.4818 | 0.70723 |
| 123914 | 8850 | 0.50781 | 0.88424 |
| 126014 | 9000 | 0.47684 | 0.85224 |
| 128114 | 9150 | 0.48299 | 0.89421 |
| 130214 | 9300 | 0.48924 | 0.82725 |
| 132314 | 9450 | 0.47581 | 0.79406 |
| 134414 | 9600 | 0.48673 | 0.91642 |
| 136514 | 9750 | 0.49923 | 0.7342 |
| 138614 | 9900 | 0.49167 | 0.7936 |
| 140714 | 10050 | 0.46561 | 0.80675 |
| 142814 | 10200 | 0.50575 | 0.7005 |
| 144914 | 10350 | 0.48227 | 0.84129 |
| 147014 | 10500 | 0.474 | 0.8988 |
| 149114 | 10650 | 0.49999 | 0.70774 |
| 151214 | 10800 | 0.46511 | 0.76484 |
| 153314 | 10950 | 0.4933 | 0.77271 |
| 155414 | 11100 | 0.50234 | 0.76843 |
| 157514 | 11250 | 0.49661 | 0.77303 |
| 159614 | 11400 | 0.49597 | 0.69803 |
| 161714 | 11550 | 0.47541 | 0.70118 |
| 163814 | 11700 | 0.50792 | 0.7777 |
| 165914 | 11850 | 0.49178 | 0.78105 |
| 168014 | 12000 | 0.50195 | 0.78198 |
| 170114 | 12150 | 0.49805 | 0.76857 |
| 172214 | 12300 | 0.48639 | 0.77964 |
| 174314 | 12450 | 0.49876 | 0.76956 |
| 176414 | 12600 | 0.47898 | 0.78202 |
| 178514 | 12750 | 0.47596 | 0.79138 |
| 180614 | 12900 | 0.5022 | 0.76404 |
| 182714 | 13050 | 0.49082 | 0.77173 |
| 184814 | 13200 | 0.46755 | 0.77204 |
| 186914 | 13350 | 0.47633 | 0.76997 |
| 189014 | 13500 | 0.50781 | 0.76928 |
| 191114 | 13650 | 0.47634 | 0.78334 |
| 193214 | 13800 | 0.49499 | 0.77013 |
| 195314 | 13950 | 0.49424 | 0.76698 |
| 197414 | 14100 | 0.49607 | 0.7812 |
| 199514 | 14250 | 0.47919 | 0.77359 |
| 201614 | 14400 | 0.50312 | 0.78201 |
| 203714 | 14550 | 0.49342 | 0.7833 |
| 205814 | 14700 | 0.50584 | 0.78098 |
| 207914 | 14850 | 0.49688 | 0.76639 |

</details>
