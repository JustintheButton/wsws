# a40_w_written_e_d90_s44

State: **completed**. Record made 2026-11-20 11:47:10 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_e_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | e_d90_s44.md |
| reply file sha256 | d57b6cc402b495a231e2c5b881d7207cf135a3d8349e95d83e734fe17754546c |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 498 / 1170 / 1766581 |
| written on top of | random_init |
| largest written value | 50.361 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10417 (after 42 steps) |
| best score | 0.99887 (after 84042 steps) |
| mean of the last 10 evaluations | 0.95628 |
| lowest of the last 10 evaluations | 0.95351 |
| last evaluation | 0.95688 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99251 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.050549 / 6.4146e-05 |
| validation loss, first / lowest / last | 0.050616 / 0.0081208 / 0.057357 |
| action error of the sampling diagnostic, last | 15.83 |
| largest gradient norm | 7.4147 |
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
| started | 2026-11-18 21:27:50 UTC |
| ended | 2026-11-20 11:20:52 UTC |
| wall-clock time (hours) | 37.884 |
| of which training steps | 21.456 |
| of which rollouts | 7.2994 |
| of which validation | 6.6109 |
| of which sampling diagnostic | 2.3725 |
| of which checkpoints | 0.1362 |
| in no phase (start-up, pauses, restarts) | 0.0092635 |
| steps per second while training | 2.7188 |
| seconds per rollout | 262.78 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d90_s44 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d90_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.057713 0.058416 0.050909 0.05282 0.052927 0.051959 0.047029 0.049631 0.054633 0.047935 |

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
- [e_d90_s44.md](e_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10417 | 0.26353 |
| 2142 | 50 | 0.80723 | 0.8665 |
| 4242 | 100 | 0.87726 | 0.99086 |
| 6342 | 150 | 0.90263 | 0.99822 |
| 8442 | 200 | 0.96269 | 0.99272 |
| 10542 | 250 | 0.97516 | 0.99235 |
| 12642 | 300 | 0.94632 | 0.9823 |
| 14742 | 350 | 0.95259 | 0.99817 |
| 16842 | 400 | 0.9732 | 0.98583 |
| 18942 | 450 | 0.93269 | 0.9972 |
| 21042 | 500 | 0.93627 | 0.99739 |
| 23142 | 550 | 0.93394 | 0.99737 |
| 25242 | 600 | 0.95222 | 0.99176 |
| 27342 | 650 | 0.96134 | 0.99536 |
| 29442 | 700 | 0.95538 | 0.99692 |
| 31542 | 750 | 0.95591 | 0.99604 |
| 33642 | 800 | 0.9594 | 0.99623 |
| 35742 | 850 | 0.96968 | 0.9993 |
| 37842 | 900 | 0.95657 | 0.99558 |
| 39942 | 950 | 0.95944 | 1 |
| 42042 | 1000 | 0.95733 | 0.99325 |
| 44142 | 1050 | 0.9778 | 0.99615 |
| 46242 | 1100 | 0.95126 | 1 |
| 48342 | 1150 | 0.97222 | 0.99892 |
| 50442 | 1200 | 0.95599 | 0.99887 |
| 52542 | 1250 | 0.9775 | 0.99421 |
| 54642 | 1300 | 0.96689 | 0.99761 |
| 56742 | 1350 | 0.97498 | 1 |
| 58842 | 1400 | 0.95825 | 0.99295 |
| 60942 | 1450 | 0.97604 | 1 |
| 63042 | 1500 | 0.97753 | 0.99883 |
| 65142 | 1550 | 0.97835 | 1 |
| 67242 | 1600 | 0.95853 | 0.99919 |
| 69342 | 1650 | 0.97727 | 0.99921 |
| 71442 | 1700 | 0.97746 | 0.99916 |
| 73542 | 1750 | 0.95764 | 0.99824 |
| 75642 | 1800 | 0.99686 | 0.9971 |
| 77742 | 1850 | 0.97768 | 1 |
| 79842 | 1900 | 0.95709 | 1 |
| 81942 | 1950 | 0.95707 | 1 |
| 84042 | 2000 | 0.99887 | 1 |
| 86142 | 2050 | 0.9779 | 0.99907 |
| 88242 | 2100 | 0.95682 | 0.99907 |
| 90342 | 2150 | 0.97764 | 1 |
| 92442 | 2200 | 0.93804 | 0.99483 |
| 94542 | 2250 | 0.97673 | 1 |
| 96642 | 2300 | 0.9795 | 0.99997 |
| 98742 | 2350 | 0.95545 | 0.99843 |
| 100842 | 2400 | 0.95834 | 0.99976 |
| 102942 | 2450 | 0.95746 | 1 |
| 105042 | 2500 | 0.99517 | 0.99821 |
| 107142 | 2550 | 0.99802 | 1 |
| 109242 | 2600 | 0.97762 | 0.99504 |
| 111342 | 2650 | 0.9585 | 0.99932 |
| 113442 | 2700 | 0.97772 | 1 |
| 115542 | 2750 | 0.95853 | 1 |
| 117642 | 2800 | 0.95693 | 0.99922 |
| 119742 | 2850 | 0.95931 | 0.9982 |
| 121842 | 2900 | 0.97859 | 0.99787 |
| 123942 | 2950 | 0.95672 | 0.99807 |
| 126042 | 3000 | 0.95613 | 0.99789 |
| 128142 | 3050 | 0.97659 | 0.99419 |
| 130242 | 3100 | 0.97501 | 1 |
| 132342 | 3150 | 0.95882 | 1 |
| 134442 | 3200 | 0.978 | 1 |
| 136542 | 3250 | 0.95878 | 0.99695 |
| 138642 | 3300 | 0.97928 | 0.99944 |
| 140742 | 3350 | 0.97862 | 0.99828 |
| 142842 | 3400 | 0.97817 | 1 |
| 144942 | 3450 | 0.9596 | 1 |
| 147042 | 3500 | 0.99823 | 1 |
| 149142 | 3550 | 0.97768 | 0.99777 |
| 151242 | 3600 | 0.95729 | 0.9943 |
| 153342 | 3650 | 0.97729 | 0.99845 |
| 155442 | 3700 | 0.95873 | 0.99705 |
| 157542 | 3750 | 0.95804 | 1 |
| 159642 | 3800 | 0.95756 | 0.99904 |
| 161742 | 3850 | 0.95781 | 0.99746 |
| 163842 | 3900 | 0.95251 | 0.997 |
| 165942 | 3950 | 0.95855 | 0.9998 |
| 168042 | 4000 | 0.95827 | 1 |
| 170142 | 4050 | 0.95809 | 0.98913 |
| 172242 | 4100 | 0.958 | 1 |
| 174342 | 4150 | 0.95611 | 0.9979 |
| 176442 | 4200 | 0.95782 | 0.99518 |
| 178542 | 4250 | 0.95702 | 0.99725 |
| 180642 | 4300 | 0.95761 | 0.99069 |
| 182742 | 4350 | 0.95623 | 0.98562 |
| 184842 | 4400 | 0.95758 | 1 |
| 186942 | 4450 | 0.94984 | 0.99548 |
| 189042 | 4500 | 0.95755 | 0.99834 |
| 191142 | 4550 | 0.95351 | 0.99508 |
| 193242 | 4600 | 0.95708 | 0.99539 |
| 195342 | 4650 | 0.95631 | 0.99276 |
| 197442 | 4700 | 0.95456 | 0.99648 |
| 199542 | 4750 | 0.95598 | 0.99608 |
| 201642 | 4800 | 0.95584 | 0.99573 |
| 203742 | 4850 | 0.95763 | 0.99279 |
| 205842 | 4900 | 0.95743 | 0.99588 |
| 207942 | 4950 | 0.95688 | 0.99251 |

</details>
