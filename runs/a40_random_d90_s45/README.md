# a40_random_d90_s45

State: **completed**. Record made 2026-11-18 21:10:43 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d90_s45

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10768 (after 42 steps) |
| best score | 0.93601 (after 60942 steps) |
| mean of the last 10 evaluations | 0.88689 |
| lowest of the last 10 evaluations | 0.85276 |
| last evaluation | 0.85276 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99048 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 8442 steps (= epoch 201 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.93585 / 8.4463e-05 |
| validation loss, first / lowest / last | 0.89364 / 0.0094275 / 0.066175 |
| action error of the sampling diagnostic, last | 1.3467 |
| largest gradient norm | 5.1005 |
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
| started | 2026-11-17 05:49:38 UTC |
| ended | 2026-11-18 20:16:41 UTC |
| wall-clock time (hours) | 38.451 |
| of which training steps | 21.419 |
| of which rollouts | 7.9273 |
| of which validation | 6.5951 |
| of which sampling diagnostic | 2.3784 |
| of which checkpoints | 0.12506 |
| in no phase (start-up, pauses, restarts) | 0.0064386 |
| steps per second while training | 2.7235 |
| seconds per rollout | 285.38 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s45 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s45/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 1.0024 1.0004 0.99716 1.0053 0.99334 0.99706 0.98361 0.97204 0.97664 0.97169 |

## Overrides on the command line

```
- training.seed=45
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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10768 | 0.20114 |
| 2142 | 50 | 0.28047 | 0.28507 |
| 4242 | 100 | 0.72365 | 0.75403 |
| 6342 | 150 | 0.89349 | 0.97829 |
| 8442 | 200 | 0.90884 | 0.97865 |
| 10542 | 250 | 0.85037 | 0.98124 |
| 12642 | 300 | 0.86881 | 0.97511 |
| 14742 | 350 | 0.84753 | 0.9907 |
| 16842 | 400 | 0.89292 | 0.99954 |
| 18942 | 450 | 0.85052 | 0.98612 |
| 21042 | 500 | 0.85096 | 0.99431 |
| 23142 | 550 | 0.8483 | 0.99818 |
| 25242 | 600 | 0.86354 | 0.9977 |
| 27342 | 650 | 0.87828 | 1 |
| 29442 | 700 | 0.84426 | 0.99956 |
| 31542 | 750 | 0.85293 | 1 |
| 33642 | 800 | 0.85158 | 0.99725 |
| 35742 | 850 | 0.85682 | 0.99411 |
| 37842 | 900 | 0.8591 | 0.97683 |
| 39942 | 950 | 0.89168 | 0.99185 |
| 42042 | 1000 | 0.88217 | 1 |
| 44142 | 1050 | 0.89562 | 0.99886 |
| 46242 | 1100 | 0.88072 | 0.99501 |
| 48342 | 1150 | 0.87797 | 0.98696 |
| 50442 | 1200 | 0.86859 | 0.99405 |
| 52542 | 1250 | 0.89648 | 1 |
| 54642 | 1300 | 0.86326 | 0.99906 |
| 56742 | 1350 | 0.90241 | 0.99949 |
| 58842 | 1400 | 0.89158 | 0.99868 |
| 60942 | 1450 | 0.93601 | 0.99423 |
| 63042 | 1500 | 0.89269 | 0.9985 |
| 65142 | 1550 | 0.87708 | 0.99737 |
| 67242 | 1600 | 0.88686 | 1 |
| 69342 | 1650 | 0.91395 | 0.83843 |
| 71442 | 1700 | 0.88675 | 0.99994 |
| 73542 | 1750 | 0.86477 | 1 |
| 75642 | 1800 | 0.85916 | 0.99851 |
| 77742 | 1850 | 0.87174 | 1 |
| 79842 | 1900 | 0.87807 | 0.99778 |
| 81942 | 1950 | 0.86677 | 0.99571 |
| 84042 | 2000 | 0.83466 | 0.84758 |
| 86142 | 2050 | 0.8789 | 0.98663 |
| 88242 | 2100 | 0.85885 | 0.99846 |
| 90342 | 2150 | 0.9089 | 1 |
| 92442 | 2200 | 0.91124 | 1 |
| 94542 | 2250 | 0.88047 | 0.99946 |
| 96642 | 2300 | 0.89447 | 0.998 |
| 98742 | 2350 | 0.88023 | 1 |
| 100842 | 2400 | 0.89362 | 0.99408 |
| 102942 | 2450 | 0.88891 | 0.84602 |
| 105042 | 2500 | 0.89065 | 1 |
| 107142 | 2550 | 0.8765 | 0.99916 |
| 109242 | 2600 | 0.85243 | 1 |
| 111342 | 2650 | 0.839 | 0.99667 |
| 113442 | 2700 | 0.87891 | 0.99874 |
| 115542 | 2750 | 0.88795 | 0.99983 |
| 117642 | 2800 | 0.85126 | 0.98935 |
| 119742 | 2850 | 0.88593 | 0.98814 |
| 121842 | 2900 | 0.87875 | 0.99935 |
| 123942 | 2950 | 0.85658 | 0.84553 |
| 126042 | 3000 | 0.89161 | 0.97897 |
| 128142 | 3050 | 0.89518 | 0.99578 |
| 130242 | 3100 | 0.86226 | 1 |
| 132342 | 3150 | 0.85586 | 0.99957 |
| 134442 | 3200 | 0.86634 | 1 |
| 136542 | 3250 | 0.85253 | 0.99921 |
| 138642 | 3300 | 0.88033 | 0.99822 |
| 140742 | 3350 | 0.84842 | 1 |
| 142842 | 3400 | 0.85993 | 0.99889 |
| 144942 | 3450 | 0.86472 | 0.9887 |
| 147042 | 3500 | 0.86562 | 1 |
| 149142 | 3550 | 0.85747 | 1 |
| 151242 | 3600 | 0.8524 | 0.99513 |
| 153342 | 3650 | 0.87508 | 0.99945 |
| 155442 | 3700 | 0.86686 | 0.99065 |
| 157542 | 3750 | 0.87941 | 0.84749 |
| 159642 | 3800 | 0.87574 | 0.99288 |
| 161742 | 3850 | 0.88088 | 0.9936 |
| 163842 | 3900 | 0.89539 | 0.9991 |
| 165942 | 3950 | 0.86309 | 0.9965 |
| 168042 | 4000 | 0.87902 | 0.84641 |
| 170142 | 4050 | 0.88158 | 0.99652 |
| 172242 | 4100 | 0.8588 | 0.84894 |
| 174342 | 4150 | 0.89356 | 0.99585 |
| 176442 | 4200 | 0.84021 | 0.99497 |
| 178542 | 4250 | 0.9097 | 1 |
| 180642 | 4300 | 0.84339 | 0.99467 |
| 182742 | 4350 | 0.83872 | 0.99909 |
| 184842 | 4400 | 0.87596 | 0.84912 |
| 186942 | 4450 | 0.87139 | 1 |
| 189042 | 4500 | 0.86669 | 0.99698 |
| 191142 | 4550 | 0.88891 | 0.9853 |
| 193242 | 4600 | 0.86891 | 0.84492 |
| 195342 | 4650 | 0.89898 | 1 |
| 197442 | 4700 | 0.91001 | 0.87947 |
| 199542 | 4750 | 0.9114 | 0.99541 |
| 201642 | 4800 | 0.88278 | 0.99844 |
| 203742 | 4850 | 0.89211 | 0.99594 |
| 205842 | 4900 | 0.89631 | 0.99335 |
| 207942 | 4950 | 0.85276 | 0.99048 |

</details>
