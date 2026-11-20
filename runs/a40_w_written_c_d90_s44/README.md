# a40_w_written_c_d90_s44

State: **completed**. Record made 2026-11-20 11:46:53 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_c_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | c_d90_s44.md |
| reply file sha256 | d551b86d1300e14495069ed268dfddc0debe8b47c64c061a2bdc570c882e6ac6 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 586 / 675 / 583438 |
| written on top of | random_init |
| largest written value | 20 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12732 (after 42 steps) |
| best score | 0.95747 (after 67242 steps) |
| mean of the last 10 evaluations | 0.90494 |
| lowest of the last 10 evaluations | 0.88557 |
| last evaluation | 0.91557 (after 207942 steps) |
| score from training start positions, last evaluation | 0.91971 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.9 | 14742 steps (= epoch 351 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.11286 / 6.8571e-05 |
| validation loss, first / lowest / last | 0.10658 / 0.0088364 / 0.067482 |
| action error of the sampling diagnostic, last | 9.0791 |
| largest gradient norm | 4.6349 |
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
| started | 2026-11-18 21:27:51 UTC |
| ended | 2026-11-20 11:15:21 UTC |
| wall-clock time (hours) | 37.792 |
| of which training steps | 21.149 |
| of which rollouts | 7.6463 |
| of which validation | 6.5189 |
| of which sampling diagnostic | 2.3256 |
| of which checkpoints | 0.14214 |
| in no phase (start-up, pauses, restarts) | 0.0091317 |
| steps per second while training | 2.7581 |
| seconds per rollout | 275.27 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_c_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_c_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.13226 0.1311 0.11962 0.12142 0.1257 0.12429 0.11307 0.11838 0.11489 0.11724 |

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
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [c_d90_s44.md](c_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12732 | 0.1604 |
| 2142 | 50 | 0.71335 | 0.82539 |
| 4242 | 100 | 0.838 | 0.9707 |
| 6342 | 150 | 0.89961 | 0.86215 |
| 8442 | 200 | 0.86804 | 0.99454 |
| 10542 | 250 | 0.88378 | 0.85525 |
| 12642 | 300 | 0.87208 | 0.98869 |
| 14742 | 350 | 0.91595 | 0.84842 |
| 16842 | 400 | 0.89341 | 0.85134 |
| 18942 | 450 | 0.93645 | 0.84854 |
| 21042 | 500 | 0.89204 | 0.99203 |
| 23142 | 550 | 0.93537 | 0.99292 |
| 25242 | 600 | 0.89363 | 0.98898 |
| 27342 | 650 | 0.91768 | 0.99889 |
| 29442 | 700 | 0.89373 | 1 |
| 31542 | 750 | 0.9354 | 0.8468 |
| 33642 | 800 | 0.93329 | 0.99942 |
| 35742 | 850 | 0.95317 | 0.99432 |
| 37842 | 900 | 0.91598 | 0.99936 |
| 39942 | 950 | 0.93342 | 0.99739 |
| 42042 | 1000 | 0.93334 | 0.99379 |
| 44142 | 1050 | 0.95015 | 0.8514 |
| 46242 | 1100 | 0.93699 | 0.85004 |
| 48342 | 1150 | 0.91597 | 0.8475 |
| 50442 | 1200 | 0.9359 | 0.85399 |
| 52542 | 1250 | 0.93111 | 0.85316 |
| 54642 | 1300 | 0.95324 | 0.99477 |
| 56742 | 1350 | 0.90914 | 1 |
| 58842 | 1400 | 0.93419 | 0.99977 |
| 60942 | 1450 | 0.8841 | 0.85236 |
| 63042 | 1500 | 0.89474 | 1 |
| 65142 | 1550 | 0.9159 | 0.99334 |
| 67242 | 1600 | 0.95747 | 1 |
| 69342 | 1650 | 0.91879 | 0.98821 |
| 71442 | 1700 | 0.93421 | 0.98501 |
| 73542 | 1750 | 0.93565 | 0.9892 |
| 75642 | 1800 | 0.91016 | 0.99568 |
| 77742 | 1850 | 0.9515 | 0.98586 |
| 79842 | 1900 | 0.89235 | 0.99712 |
| 81942 | 1950 | 0.93633 | 0.9998 |
| 84042 | 2000 | 0.93179 | 0.99967 |
| 86142 | 2050 | 0.91729 | 0.9996 |
| 88242 | 2100 | 0.94307 | 1 |
| 90342 | 2150 | 0.92885 | 0.99756 |
| 92442 | 2200 | 0.92693 | 0.99772 |
| 94542 | 2250 | 0.93746 | 0.99829 |
| 96642 | 2300 | 0.90899 | 0.99854 |
| 98742 | 2350 | 0.9303 | 0.98197 |
| 100842 | 2400 | 0.93117 | 0.99002 |
| 102942 | 2450 | 0.89543 | 1 |
| 105042 | 2500 | 0.936 | 0.99027 |
| 107142 | 2550 | 0.93765 | 0.99713 |
| 109242 | 2600 | 0.9175 | 1 |
| 111342 | 2650 | 0.89761 | 0.99898 |
| 113442 | 2700 | 0.92771 | 1 |
| 115542 | 2750 | 0.89361 | 0.98938 |
| 117642 | 2800 | 0.90749 | 0.99731 |
| 119742 | 2850 | 0.9125 | 0.99956 |
| 121842 | 2900 | 0.91468 | 0.99567 |
| 123942 | 2950 | 0.89885 | 0.99667 |
| 126042 | 3000 | 0.89537 | 0.99801 |
| 128142 | 3050 | 0.88849 | 0.99744 |
| 130242 | 3100 | 0.91744 | 0.99371 |
| 132342 | 3150 | 0.90153 | 0.9999 |
| 134442 | 3200 | 0.88886 | 0.98817 |
| 136542 | 3250 | 0.88686 | 0.98737 |
| 138642 | 3300 | 0.91786 | 0.99498 |
| 140742 | 3350 | 0.90516 | 0.99488 |
| 142842 | 3400 | 0.89163 | 1 |
| 144942 | 3450 | 0.89732 | 0.99664 |
| 147042 | 3500 | 0.90991 | 0.98891 |
| 149142 | 3550 | 0.89097 | 0.99999 |
| 151242 | 3600 | 0.89096 | 0.9926 |
| 153342 | 3650 | 0.90886 | 1 |
| 155442 | 3700 | 0.88943 | 0.98704 |
| 157542 | 3750 | 0.88191 | 0.98848 |
| 159642 | 3800 | 0.88478 | 0.98148 |
| 161742 | 3850 | 0.8649 | 0.99106 |
| 163842 | 3900 | 0.90362 | 0.99122 |
| 165942 | 3950 | 0.89459 | 0.98601 |
| 168042 | 4000 | 0.8838 | 0.97445 |
| 170142 | 4050 | 0.88384 | 0.98338 |
| 172242 | 4100 | 0.88479 | 0.98734 |
| 174342 | 4150 | 0.88305 | 0.98855 |
| 176442 | 4200 | 0.88442 | 0.98829 |
| 178542 | 4250 | 0.87648 | 0.9918 |
| 180642 | 4300 | 0.89678 | 0.98428 |
| 182742 | 4350 | 0.9023 | 0.98971 |
| 184842 | 4400 | 0.89935 | 1 |
| 186942 | 4450 | 0.89593 | 0.98805 |
| 189042 | 4500 | 0.89246 | 0.99733 |
| 191142 | 4550 | 0.91668 | 0.99112 |
| 193242 | 4600 | 0.89594 | 0.98716 |
| 195342 | 4650 | 0.91433 | 0.99003 |
| 197442 | 4700 | 0.88557 | 0.9999 |
| 199542 | 4750 | 0.91054 | 1 |
| 201642 | 4800 | 0.91084 | 0.99879 |
| 203742 | 4850 | 0.91441 | 0.99404 |
| 205842 | 4900 | 0.89308 | 0.99161 |
| 207942 | 4950 | 0.91557 | 0.91971 |

</details>
