# a40_w_written_e_d90_s43

State: **completed**. Record made 2026-11-20 11:47:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_e_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | e_d90_s43.md |
| reply file sha256 | 2473a5be0a1642404a7b96adf3d9a64f37fb17742ed444dd40b9235d303a3103 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1248 / 2031 / 1777295 |
| written on top of | random_init |
| largest written value | 22 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.16237 (after 42 steps) |
| best score | 0.93074 (after 172242 steps) |
| mean of the last 10 evaluations | 0.89742 |
| lowest of the last 10 evaluations | 0.86668 |
| last evaluation | 0.91026 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99676 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 8442 steps (= epoch 201 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.037138 / 7.3566e-05 |
| validation loss, first / lowest / last | 0.04008 / 0.0080371 / 0.046961 |
| action error of the sampling diagnostic, last | 0.77521 |
| largest gradient norm | 121.16 |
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
| started | 2026-11-18 21:27:48 UTC |
| ended | 2026-11-20 11:21:03 UTC |
| wall-clock time (hours) | 37.887 |
| of which training steps | 21.414 |
| of which rollouts | 7.3311 |
| of which validation | 6.6089 |
| of which sampling diagnostic | 2.3845 |
| of which checkpoints | 0.13932 |
| in no phase (start-up, pauses, restarts) | 0.0092607 |
| steps per second while training | 2.724 |
| seconds per rollout | 263.92 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.024419 0.027278 0.031536 0.031432 0.031672 0.037102 0.040788 0.042584 0.032235 0.038847 |

## Overrides on the command line

```
- training.seed=43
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
- [e_d90_s43.md](e_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.16237 | 0.12415 |
| 2142 | 50 | 0.88618 | 0.94658 |
| 4242 | 100 | 0.89875 | 0.99554 |
| 6342 | 150 | 0.88464 | 0.98071 |
| 8442 | 200 | 0.9165 | 0.9971 |
| 10542 | 250 | 0.86342 | 0.99936 |
| 12642 | 300 | 0.86367 | 0.97708 |
| 14742 | 350 | 0.91359 | 0.90805 |
| 16842 | 400 | 0.86123 | 0.9942 |
| 18942 | 450 | 0.8629 | 0.99561 |
| 21042 | 500 | 0.88843 | 0.9165 |
| 23142 | 550 | 0.86335 | 1 |
| 25242 | 600 | 0.8573 | 0.98527 |
| 27342 | 650 | 0.89755 | 0.99372 |
| 29442 | 700 | 0.85629 | 0.92249 |
| 31542 | 750 | 0.89078 | 0.99648 |
| 33642 | 800 | 0.88216 | 1 |
| 35742 | 850 | 0.88103 | 0.85275 |
| 37842 | 900 | 0.90905 | 0.99947 |
| 39942 | 950 | 0.89147 | 0.89745 |
| 42042 | 1000 | 0.89808 | 0.84857 |
| 44142 | 1050 | 0.92157 | 1 |
| 46242 | 1100 | 0.91653 | 0.99155 |
| 48342 | 1150 | 0.89802 | 0.91962 |
| 50442 | 1200 | 0.88786 | 0.99833 |
| 52542 | 1250 | 0.86747 | 1 |
| 54642 | 1300 | 0.88278 | 1 |
| 56742 | 1350 | 0.87513 | 0.9886 |
| 58842 | 1400 | 0.8702 | 0.99521 |
| 60942 | 1450 | 0.86933 | 0.99366 |
| 63042 | 1500 | 0.87874 | 0.99664 |
| 65142 | 1550 | 0.88259 | 1 |
| 67242 | 1600 | 0.86551 | 0.9962 |
| 69342 | 1650 | 0.8986 | 0.99448 |
| 71442 | 1700 | 0.8934 | 0.91611 |
| 73542 | 1750 | 0.89602 | 1 |
| 75642 | 1800 | 0.87738 | 1 |
| 77742 | 1850 | 0.89469 | 0.99389 |
| 79842 | 1900 | 0.89559 | 0.98075 |
| 81942 | 1950 | 0.88684 | 0.99697 |
| 84042 | 2000 | 0.91862 | 1 |
| 86142 | 2050 | 0.88787 | 0.98262 |
| 88242 | 2100 | 0.8903 | 0.99834 |
| 90342 | 2150 | 0.90695 | 0.99834 |
| 92442 | 2200 | 0.8968 | 0.99669 |
| 94542 | 2250 | 0.88532 | 0.99613 |
| 96642 | 2300 | 0.92567 | 0.99107 |
| 98742 | 2350 | 0.88603 | 1 |
| 100842 | 2400 | 0.89618 | 0.9984 |
| 102942 | 2450 | 0.90373 | 0.99495 |
| 105042 | 2500 | 0.88699 | 0.99522 |
| 107142 | 2550 | 0.90698 | 0.99926 |
| 109242 | 2600 | 0.89645 | 1 |
| 111342 | 2650 | 0.89132 | 0.99788 |
| 113442 | 2700 | 0.88695 | 0.99119 |
| 115542 | 2750 | 0.88774 | 0.99889 |
| 117642 | 2800 | 0.8844 | 0.99286 |
| 119742 | 2850 | 0.889 | 0.9985 |
| 121842 | 2900 | 0.88623 | 1 |
| 123942 | 2950 | 0.88667 | 0.99909 |
| 126042 | 3000 | 0.89449 | 0.99938 |
| 128142 | 3050 | 0.88901 | 1 |
| 130242 | 3100 | 0.88694 | 0.99841 |
| 132342 | 3150 | 0.89544 | 1 |
| 134442 | 3200 | 0.88852 | 0.99977 |
| 136542 | 3250 | 0.88884 | 0.99638 |
| 138642 | 3300 | 0.88647 | 0.99723 |
| 140742 | 3350 | 0.88606 | 0.99971 |
| 142842 | 3400 | 0.88696 | 0.9979 |
| 144942 | 3450 | 0.8876 | 1 |
| 147042 | 3500 | 0.8885 | 0.99591 |
| 149142 | 3550 | 0.89629 | 1 |
| 151242 | 3600 | 0.8908 | 0.9972 |
| 153342 | 3650 | 0.88768 | 0.99592 |
| 155442 | 3700 | 0.88567 | 0.99807 |
| 157542 | 3750 | 0.89451 | 0.9985 |
| 159642 | 3800 | 0.89751 | 0.99862 |
| 161742 | 3850 | 0.88754 | 0.99491 |
| 163842 | 3900 | 0.89347 | 0.99797 |
| 165942 | 3950 | 0.89848 | 0.99934 |
| 168042 | 4000 | 0.88646 | 0.9931 |
| 170142 | 4050 | 0.89847 | 0.99792 |
| 172242 | 4100 | 0.93074 | 0.9979 |
| 174342 | 4150 | 0.8998 | 0.99458 |
| 176442 | 4200 | 0.90371 | 0.99925 |
| 178542 | 4250 | 0.88107 | 0.99816 |
| 180642 | 4300 | 0.90945 | 0.99756 |
| 182742 | 4350 | 0.88377 | 0.99799 |
| 184842 | 4400 | 0.89847 | 0.99871 |
| 186942 | 4450 | 0.90078 | 0.99221 |
| 189042 | 4500 | 0.90193 | 0.99724 |
| 191142 | 4550 | 0.89816 | 0.99953 |
| 193242 | 4600 | 0.91394 | 0.99634 |
| 195342 | 4650 | 0.89576 | 0.99418 |
| 197442 | 4700 | 0.91204 | 0.99541 |
| 199542 | 4750 | 0.90268 | 0.99802 |
| 201642 | 4800 | 0.86781 | 0.99961 |
| 203742 | 4850 | 0.86668 | 0.99646 |
| 205842 | 4900 | 0.90494 | 0.99895 |
| 207942 | 4950 | 0.91026 | 0.99676 |

</details>
