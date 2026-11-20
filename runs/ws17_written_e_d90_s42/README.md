# ws17_written_e_d90_s42

State: **completed**. Record made 2026-11-20 04:37:05 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_e_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | e_demos_d90.md |
| reply file sha256 | bdee80caee44c7518427342af94545cf070facd2bce119278e4f60b422087905 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1972 / 3379 / 3562154 |
| written on top of | random_init |
| largest written value | 14686 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.29116 (after 42 steps) |
| best score | 0.90286 (after 165942 steps) |
| mean of the last 10 evaluations | 0.85954 |
| lowest of the last 10 evaluations | 0.83683 |
| last evaluation | 0.8455 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99656 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 153342 steps (= epoch 3651 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.020865 / 6.5568e-05 |
| validation loss, first / lowest / last | 0.020852 / 0.0073726 / 0.075496 |
| action error of the sampling diagnostic, last | 0.63236 |
| largest gradient norm | 44.086 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | ws17 RTX A5000 |
| host name | iris-ws-17.stanford.edu |
| GPU | NVIDIA RTX A5000 24 GB (shared with another user job) |
| note | none |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-19 12:09:51 UTC |
| ended | 2026-11-19 21:01:18 UTC |
| wall-clock time (hours) | 8.8575 |
| of which training steps | 5.2529 |
| of which rollouts | 1.3725 |
| of which validation | 1.5935 |
| of which sampling diagnostic | 0.60272 |
| of which checkpoints | 0.03395 |
| in no phase (start-up, pauses, restarts) | 0.0019128 |
| steps per second while training | 11.105 |
| seconds per rollout | 49.409 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_e_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_e_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 5000 |
| batch size | 256 |
| evaluation every (epochs) | 50 |
| checkpoint every (epochs) | 50 |
| keep the last checkpoint | yes |
| validation every (epochs) | 1 |
| sampling diagnostic every (epochs) | 5 |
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
| validation every | 42 steps (1 epochs of 42 steps) |
| validation passes (spacings that differ) | 5000 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.021823 0.018924 0.025373 0.023198 0.021784 0.015468 0.020189 0.022688 0.025329 0.019204 |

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
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [e_demos_d90.md](e_demos_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.29116 | 0.33009 |
| 2142 | 50 | 0.33683 | 0.31558 |
| 4242 | 100 | 0.77862 | 0.82693 |
| 6342 | 150 | 0.86976 | 0.93965 |
| 8442 | 200 | 0.83185 | 0.95483 |
| 10542 | 250 | 0.89123 | 0.99231 |
| 12642 | 300 | 0.85189 | 0.993 |
| 14742 | 350 | 0.87468 | 0.86084 |
| 16842 | 400 | 0.89223 | 0.99697 |
| 18942 | 450 | 0.84154 | 0.99369 |
| 21042 | 500 | 0.87357 | 0.9895 |
| 23142 | 550 | 0.84091 | 0.99417 |
| 25242 | 600 | 0.8625 | 0.99623 |
| 27342 | 650 | 0.86103 | 0.99907 |
| 29442 | 700 | 0.87747 | 0.9998 |
| 31542 | 750 | 0.87801 | 0.99594 |
| 33642 | 800 | 0.87326 | 0.99737 |
| 35742 | 850 | 0.84573 | 0.99811 |
| 37842 | 900 | 0.84098 | 0.85666 |
| 39942 | 950 | 0.86149 | 0.99404 |
| 42042 | 1000 | 0.8589 | 0.9987 |
| 44142 | 1050 | 0.84073 | 0.99 |
| 46242 | 1100 | 0.8806 | 0.99105 |
| 48342 | 1150 | 0.84125 | 0.99767 |
| 50442 | 1200 | 0.86027 | 0.99483 |
| 52542 | 1250 | 0.8813 | 0.9938 |
| 54642 | 1300 | 0.88042 | 0.98843 |
| 56742 | 1350 | 0.87339 | 0.99771 |
| 58842 | 1400 | 0.86269 | 0.99309 |
| 60942 | 1450 | 0.8508 | 0.99087 |
| 63042 | 1500 | 0.85717 | 0.99476 |
| 65142 | 1550 | 0.85058 | 0.99396 |
| 67242 | 1600 | 0.87854 | 0.98927 |
| 69342 | 1650 | 0.88782 | 0.99287 |
| 71442 | 1700 | 0.87473 | 0.99511 |
| 73542 | 1750 | 0.8605 | 0.9885 |
| 75642 | 1800 | 0.8683 | 0.99648 |
| 77742 | 1850 | 0.87307 | 0.99406 |
| 79842 | 1900 | 0.85105 | 1 |
| 81942 | 1950 | 0.82479 | 1 |
| 84042 | 2000 | 0.87229 | 1 |
| 86142 | 2050 | 0.87344 | 1 |
| 88242 | 2100 | 0.86796 | 0.99371 |
| 90342 | 2150 | 0.85769 | 1 |
| 92442 | 2200 | 0.85828 | 0.99976 |
| 94542 | 2250 | 0.82575 | 0.99934 |
| 96642 | 2300 | 0.86239 | 0.9936 |
| 98742 | 2350 | 0.85285 | 0.99723 |
| 100842 | 2400 | 0.873 | 0.99636 |
| 102942 | 2450 | 0.86944 | 0.99485 |
| 105042 | 2500 | 0.85934 | 0.99169 |
| 107142 | 2550 | 0.87688 | 0.9909 |
| 109242 | 2600 | 0.83973 | 0.99385 |
| 111342 | 2650 | 0.88949 | 0.99881 |
| 113442 | 2700 | 0.85434 | 0.99727 |
| 115542 | 2750 | 0.88253 | 0.99391 |
| 117642 | 2800 | 0.87976 | 0.9906 |
| 119742 | 2850 | 0.88735 | 0.99951 |
| 121842 | 2900 | 0.86544 | 1 |
| 123942 | 2950 | 0.86762 | 0.98632 |
| 126042 | 3000 | 0.86897 | 0.9874 |
| 128142 | 3050 | 0.87441 | 0.99796 |
| 130242 | 3100 | 0.88972 | 0.99448 |
| 132342 | 3150 | 0.86606 | 0.99166 |
| 134442 | 3200 | 0.87923 | 0.99103 |
| 136542 | 3250 | 0.89534 | 1 |
| 138642 | 3300 | 0.89332 | 0.99505 |
| 140742 | 3350 | 0.89521 | 0.99803 |
| 142842 | 3400 | 0.89552 | 0.9995 |
| 144942 | 3450 | 0.88377 | 0.99906 |
| 147042 | 3500 | 0.87554 | 0.99573 |
| 149142 | 3550 | 0.89526 | 0.99367 |
| 151242 | 3600 | 0.87827 | 0.98911 |
| 153342 | 3650 | 0.90232 | 0.99082 |
| 155442 | 3700 | 0.86815 | 0.99581 |
| 157542 | 3750 | 0.86649 | 0.99116 |
| 159642 | 3800 | 0.87541 | 0.99935 |
| 161742 | 3850 | 0.88373 | 1 |
| 163842 | 3900 | 0.88684 | 0.99844 |
| 165942 | 3950 | 0.90286 | 0.98691 |
| 168042 | 4000 | 0.89566 | 0.99227 |
| 170142 | 4050 | 0.90184 | 0.99494 |
| 172242 | 4100 | 0.87375 | 1 |
| 174342 | 4150 | 0.88339 | 0.99843 |
| 176442 | 4200 | 0.88434 | 0.99932 |
| 178542 | 4250 | 0.88379 | 0.99795 |
| 180642 | 4300 | 0.87586 | 0.99697 |
| 182742 | 4350 | 0.87961 | 0.99078 |
| 184842 | 4400 | 0.87528 | 0.9847 |
| 186942 | 4450 | 0.88459 | 0.99103 |
| 189042 | 4500 | 0.8599 | 0.99883 |
| 191142 | 4550 | 0.87704 | 0.99932 |
| 193242 | 4600 | 0.87342 | 0.99769 |
| 195342 | 4650 | 0.86617 | 0.99621 |
| 197442 | 4700 | 0.85665 | 0.99923 |
| 199542 | 4750 | 0.87613 | 0.99799 |
| 201642 | 4800 | 0.84257 | 0.99599 |
| 203742 | 4850 | 0.86119 | 0.99693 |
| 205842 | 4900 | 0.83683 | 0.99837 |
| 207942 | 4950 | 0.8455 | 0.99656 |

</details>
