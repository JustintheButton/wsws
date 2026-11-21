# pc_w_written_fm_d30_s43

State: **completed**. Record made 2026-11-21 19:49:20 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_fm_d30_s43

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | fm_d30_s43.md |
| reply file sha256 | 60e73dcb3461ddde340e3c129b8806019f7227206f1077a55969d07fabb48123 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 338 / 1663 / 204036 |
| written on top of | random_init |
| largest written value | 4 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.09593 (after 14 steps) |
| best score | 0.66353 (after 69314 steps) |
| mean of the last 10 evaluations | 0.55878 |
| lowest of the last 10 evaluations | 0.52921 |
| last evaluation | 0.54914 (after 207914 steps) |
| score from training start positions, last evaluation | 0.6882 |
| first reached 0.5 | 4214 steps (= epoch 100.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.13756 / 1.8529e-05 |
| validation loss, first / lowest / last | 0.13507 / 0.016594 / 0.11778 |
| action error of the sampling diagnostic, last | 0.11789 |
| largest gradient norm | 7.4083 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | PC RTX 5070 Ti |
| host name | DESKTOP-OJLBDBK |
| GPU | NVIDIA GeForce RTX 5070 Ti, 16303 MiB, 610.88 |
| note | up to 3 runs shared the GPU; no MPS; paused while Valorant is open |
| torch / python | 2.7.1+cu128 / 3.9.25 |
| started | 2026-11-21 06:22:16 UTC |
| ended | 2026-11-21 19:20:19 UTC |
| wall-clock time (hours) | 12.968 |
| of which training steps | 8.9357 |
| of which rollouts | 2.6751 |
| of which validation | 0.39969 |
| of which sampling diagnostic | 0.90686 |
| of which checkpoints | 0.042668 |
| in no phase (start-up, pauses, restarts) | 0.0074942 |
| steps per second while training | 6.5281 |
| seconds per rollout | 96.305 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d30_s43 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d30_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.12577 0.13089 0.14359 0.1365 0.13874 0.13941 0.15463 0.14723 0.1259 0.1381 |

## Overrides on the command line

```
- training.seed=43
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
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
- [fm_d30_s43.md](fm_d30_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.09593 | 0.16012 |
| 2114 | 150 | 0.4769 | 0.59445 |
| 4214 | 300 | 0.59656 | 0.89235 |
| 6314 | 450 | 0.64144 | 0.83505 |
| 8414 | 600 | 0.55221 | 0.86202 |
| 10514 | 750 | 0.57496 | 0.86911 |
| 12614 | 900 | 0.59891 | 0.70873 |
| 14714 | 1050 | 0.62153 | 0.81619 |
| 16814 | 1200 | 0.5718 | 0.67064 |
| 18914 | 1350 | 0.63265 | 0.53647 |
| 21014 | 1500 | 0.58988 | 0.66832 |
| 23114 | 1650 | 0.57039 | 0.81372 |
| 25214 | 1800 | 0.56015 | 0.68174 |
| 27314 | 1950 | 0.62001 | 0.66461 |
| 29414 | 2100 | 0.62948 | 0.69312 |
| 31514 | 2250 | 0.6267 | 0.7104 |
| 33614 | 2400 | 0.61625 | 0.69187 |
| 35714 | 2550 | 0.64182 | 0.82844 |
| 37814 | 2700 | 0.62619 | 0.82873 |
| 39914 | 2850 | 0.62073 | 0.70899 |
| 42014 | 3000 | 0.65931 | 0.7409 |
| 44114 | 3150 | 0.61433 | 0.80648 |
| 46214 | 3300 | 0.62206 | 0.82059 |
| 48314 | 3450 | 0.65466 | 0.82571 |
| 50414 | 3600 | 0.61436 | 0.82099 |
| 52514 | 3750 | 0.65745 | 0.69079 |
| 54614 | 3900 | 0.65753 | 0.8283 |
| 56714 | 4050 | 0.62961 | 0.82774 |
| 58814 | 4200 | 0.61911 | 0.82651 |
| 60914 | 4350 | 0.61025 | 0.81821 |
| 63014 | 4500 | 0.60716 | 0.68625 |
| 65114 | 4650 | 0.64253 | 0.82355 |
| 67214 | 4800 | 0.64825 | 0.81734 |
| 69314 | 4950 | 0.66353 | 0.82422 |
| 71414 | 5100 | 0.62658 | 0.82456 |
| 73514 | 5250 | 0.64001 | 0.81592 |
| 75614 | 5400 | 0.62795 | 0.81 |
| 77714 | 5550 | 0.62778 | 0.82505 |
| 79814 | 5700 | 0.61266 | 0.82178 |
| 81914 | 5850 | 0.6474 | 0.82367 |
| 84014 | 6000 | 0.62363 | 0.69671 |
| 86114 | 6150 | 0.61271 | 0.82366 |
| 88214 | 6300 | 0.62631 | 0.82727 |
| 90314 | 6450 | 0.64456 | 0.72043 |
| 92414 | 6600 | 0.61684 | 0.74069 |
| 94514 | 6750 | 0.60826 | 0.82533 |
| 96614 | 6900 | 0.63543 | 0.82841 |
| 98714 | 7050 | 0.59366 | 0.82538 |
| 100814 | 7200 | 0.59091 | 0.82497 |
| 102914 | 7350 | 0.64419 | 0.77459 |
| 105014 | 7500 | 0.617 | 0.8282 |
| 107114 | 7650 | 0.56736 | 0.82208 |
| 109214 | 7800 | 0.56749 | 0.70882 |
| 111314 | 7950 | 0.55108 | 0.81649 |
| 113414 | 8100 | 0.6048 | 0.69479 |
| 115514 | 8250 | 0.58895 | 0.83091 |
| 117614 | 8400 | 0.57462 | 0.69884 |
| 119714 | 8550 | 0.5841 | 0.82593 |
| 121814 | 8700 | 0.57914 | 0.82165 |
| 123914 | 8850 | 0.58411 | 0.8168 |
| 126014 | 9000 | 0.58323 | 0.73763 |
| 128114 | 9150 | 0.58835 | 0.76504 |
| 130214 | 9300 | 0.56905 | 0.79805 |
| 132314 | 9450 | 0.5694 | 0.81132 |
| 134414 | 9600 | 0.59561 | 0.79627 |
| 136514 | 9750 | 0.61655 | 0.82777 |
| 138614 | 9900 | 0.57287 | 0.83083 |
| 140714 | 10050 | 0.6162 | 0.74917 |
| 142814 | 10200 | 0.53487 | 0.76352 |
| 144914 | 10350 | 0.54292 | 0.81551 |
| 147014 | 10500 | 0.54887 | 0.83311 |
| 149114 | 10650 | 0.57149 | 0.69847 |
| 151214 | 10800 | 0.57505 | 0.69853 |
| 153314 | 10950 | 0.54965 | 0.69932 |
| 155414 | 11100 | 0.5645 | 0.68896 |
| 157514 | 11250 | 0.54631 | 0.6859 |
| 159614 | 11400 | 0.54835 | 0.81644 |
| 161714 | 11550 | 0.55938 | 0.69927 |
| 163814 | 11700 | 0.58212 | 0.698 |
| 165914 | 11850 | 0.53855 | 0.69046 |
| 168014 | 12000 | 0.55 | 0.68473 |
| 170114 | 12150 | 0.581 | 0.68103 |
| 172214 | 12300 | 0.56666 | 0.68685 |
| 174314 | 12450 | 0.52214 | 0.69047 |
| 176414 | 12600 | 0.52595 | 0.67852 |
| 178514 | 12750 | 0.54162 | 0.67815 |
| 180614 | 12900 | 0.55409 | 0.68426 |
| 182714 | 13050 | 0.56499 | 0.67812 |
| 184814 | 13200 | 0.54222 | 0.67739 |
| 186914 | 13350 | 0.5464 | 0.68326 |
| 189014 | 13500 | 0.55588 | 0.68534 |
| 191114 | 13650 | 0.52921 | 0.6864 |
| 193214 | 13800 | 0.57144 | 0.68673 |
| 195314 | 13950 | 0.58095 | 0.68763 |
| 197414 | 14100 | 0.52999 | 0.68701 |
| 199514 | 14250 | 0.57953 | 0.68699 |
| 201614 | 14400 | 0.53898 | 0.6848 |
| 203714 | 14550 | 0.57417 | 0.68754 |
| 205814 | 14700 | 0.57849 | 0.68724 |
| 207914 | 14850 | 0.54914 | 0.6882 |

</details>
