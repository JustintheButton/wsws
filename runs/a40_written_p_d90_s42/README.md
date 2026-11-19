# a40_written_p_d90_s42

State: **completed**. Record made 2026-11-19 09:09:03 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_written_p_d90_s42

## What was run

|  |  |
|---|---|
| condition | plain written control (writer not told about training) |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | p_plain.md |
| reply file sha256 | bc12b55c6a0821b827cc6ad06d784dc8e01c30e2a06667f4d0074afe13afb6fd |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 115 / 461 / 1351 |
| written on top of | zero |
| largest written value | 56568 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.18962 (after 42 steps) |
| best score | 0.18962 (after 42 steps) |
| mean of the last 10 evaluations | 0.10708 |
| lowest of the last 10 evaluations | 0.093577 |
| last evaluation | 0.11267 (after 207942 steps) |
| score from training start positions, last evaluation | 0.17636 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 81.53 / 0.8127 |
| validation loss, first / lowest / last | 81.213 / 0.81054 / 0.81351 |
| action error of the sampling diagnostic, last | 12975 |
| largest gradient norm | 2092.2 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 0 of 2, shared under MPS) |
| note | up to 14 training runs at once, 10 pinned CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-17 11:05:32 UTC |
| ended | 2026-11-19 07:07:01 UTC |
| wall-clock time (hours) | 44.025 |
| of which training steps | 23.985 |
| of which rollouts | 9.8227 |
| of which validation | 7.4041 |
| of which sampling diagnostic | 2.6736 |
| of which checkpoints | 0.13091 |
| in no phase (start-up, pauses, restarts) | 0.0085134 |
| steps per second while training | 2.4321 |
| seconds per rollout | 353.62 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_p_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_written_p_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 80.769 84.94 82.752 82.589 79.396 86.292 81.552 78.417 78.675 86.605 |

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
- [p_plain.md](p_plain.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.18962 | 0.21713 |
| 2142 | 50 | 0.14008 | 0.17097 |
| 4242 | 100 | 0.094085 | 0.12981 |
| 6342 | 150 | 0.12764 | 0.20232 |
| 8442 | 200 | 0.11895 | 0.19979 |
| 10542 | 250 | 0.087562 | 0.1095 |
| 12642 | 300 | 0.11675 | 0.10068 |
| 14742 | 350 | 0.092627 | 0.11702 |
| 16842 | 400 | 0.12323 | 0.10158 |
| 18942 | 450 | 0.10914 | 0.15449 |
| 21042 | 500 | 0.10948 | 0.092246 |
| 23142 | 550 | 0.10291 | 0.16501 |
| 25242 | 600 | 0.090443 | 0.086396 |
| 27342 | 650 | 0.11066 | 0.12603 |
| 29442 | 700 | 0.10566 | 0.13126 |
| 31542 | 750 | 0.1138 | 0.28101 |
| 33642 | 800 | 0.08796 | 0.12908 |
| 35742 | 850 | 0.10572 | 0.13417 |
| 37842 | 900 | 0.12269 | 0.11522 |
| 39942 | 950 | 0.11907 | 0.19037 |
| 42042 | 1000 | 0.11578 | 0.15838 |
| 44142 | 1050 | 0.096655 | 0.15406 |
| 46242 | 1100 | 0.11962 | 0.23293 |
| 48342 | 1150 | 0.11735 | 0.20067 |
| 50442 | 1200 | 0.10421 | 0.27705 |
| 52542 | 1250 | 0.11454 | 0.085548 |
| 54642 | 1300 | 0.12182 | 0.15619 |
| 56742 | 1350 | 0.10616 | 0.20706 |
| 58842 | 1400 | 0.11637 | 0.14491 |
| 60942 | 1450 | 0.12436 | 0.15498 |
| 63042 | 1500 | 0.096069 | 0.18037 |
| 65142 | 1550 | 0.10531 | 0.072462 |
| 67242 | 1600 | 0.10004 | 0.15791 |
| 69342 | 1650 | 0.1361 | 0.18454 |
| 71442 | 1700 | 0.1152 | 0.12625 |
| 73542 | 1750 | 0.12026 | 0.17271 |
| 75642 | 1800 | 0.12263 | 0.13972 |
| 77742 | 1850 | 0.11935 | 0.21289 |
| 79842 | 1900 | 0.11471 | 0.22072 |
| 81942 | 1950 | 0.1424 | 0.11031 |
| 84042 | 2000 | 0.11322 | 0.086343 |
| 86142 | 2050 | 0.11267 | 0.11233 |
| 88242 | 2100 | 0.1205 | 0.17146 |
| 90342 | 2150 | 0.11443 | 0.19173 |
| 92442 | 2200 | 0.095119 | 0.13179 |
| 94542 | 2250 | 0.10573 | 0.16331 |
| 96642 | 2300 | 0.10157 | 0.14928 |
| 98742 | 2350 | 0.12336 | 0.18287 |
| 100842 | 2400 | 0.11458 | 0.15964 |
| 102942 | 2450 | 0.13544 | 0.11831 |
| 105042 | 2500 | 0.096859 | 0.15784 |
| 107142 | 2550 | 0.097829 | 0.17178 |
| 109242 | 2600 | 0.12044 | 0.18355 |
| 111342 | 2650 | 0.10332 | 0.22357 |
| 113442 | 2700 | 0.1052 | 0.13727 |
| 115542 | 2750 | 0.097834 | 0.1166 |
| 117642 | 2800 | 0.11552 | 0.16034 |
| 119742 | 2850 | 0.12766 | 0.13724 |
| 121842 | 2900 | 0.10071 | 0.1827 |
| 123942 | 2950 | 0.10347 | 0.16473 |
| 126042 | 3000 | 0.10186 | 0.12388 |
| 128142 | 3050 | 0.10201 | 0.17156 |
| 130242 | 3100 | 0.10446 | 0.099453 |
| 132342 | 3150 | 0.090683 | 0.18853 |
| 134442 | 3200 | 0.11491 | 0.1513 |
| 136542 | 3250 | 0.099854 | 0.07348 |
| 138642 | 3300 | 0.11333 | 0.13762 |
| 140742 | 3350 | 0.10345 | 0.097958 |
| 142842 | 3400 | 0.10342 | 0.14242 |
| 144942 | 3450 | 0.1286 | 0.11645 |
| 147042 | 3500 | 0.10221 | 0.14791 |
| 149142 | 3550 | 0.099296 | 0.16742 |
| 151242 | 3600 | 0.10908 | 0.078152 |
| 153342 | 3650 | 0.12201 | 0.16339 |
| 155442 | 3700 | 0.097946 | 0.15006 |
| 157542 | 3750 | 0.11626 | 0.090347 |
| 159642 | 3800 | 0.10489 | 0.12033 |
| 161742 | 3850 | 0.099544 | 0.15821 |
| 163842 | 3900 | 0.087971 | 0.13113 |
| 165942 | 3950 | 0.095291 | 0.12633 |
| 168042 | 4000 | 0.10527 | 0.13998 |
| 170142 | 4050 | 0.10526 | 0.10076 |
| 172242 | 4100 | 0.11938 | 0.14517 |
| 174342 | 4150 | 0.11267 | 0.12762 |
| 176442 | 4200 | 0.10135 | 0.12863 |
| 178542 | 4250 | 0.10484 | 0.19994 |
| 180642 | 4300 | 0.10128 | 0.12299 |
| 182742 | 4350 | 0.094129 | 0.12539 |
| 184842 | 4400 | 0.094337 | 0.098861 |
| 186942 | 4450 | 0.10718 | 0.13915 |
| 189042 | 4500 | 0.093577 | 0.12624 |
| 191142 | 4550 | 0.1107 | 0.23576 |
| 193242 | 4600 | 0.10077 | 0.14301 |
| 195342 | 4650 | 0.10592 | 0.1504 |
| 197442 | 4700 | 0.1073 | 0.12622 |
| 199542 | 4750 | 0.10317 | 0.18093 |
| 201642 | 4800 | 0.11904 | 0.13666 |
| 203742 | 4850 | 0.11044 | 0.20347 |
| 205842 | 4900 | 0.10721 | 0.12597 |
| 207942 | 4950 | 0.11267 | 0.17636 |

</details>
