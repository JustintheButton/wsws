# ws17_w_written_d_d90_s43

State: **completed**. Record made 2026-11-19 09:08:05 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_w_written_d_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | d_d90_s43.md |
| reply file sha256 | a065f56b7d912b70d4e6a9d7572ca181b9efeab319dd10624d7560c672de3e91 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 381 / 469 / 319752 |
| written on top of | random_init |
| largest written value | 2.205 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.17065 (after 42 steps) |
| best score | 0.94357 (after 75642 steps) |
| mean of the last 10 evaluations | 0.8244 |
| lowest of the last 10 evaluations | 0.81337 |
| last evaluation | 0.82145 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99975 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.9 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.22361 / 9.274e-05 |
| validation loss, first / lowest / last | 0.22014 / 0.0087012 / 0.062828 |
| action error of the sampling diagnostic, last | 8.7317 |
| largest gradient norm | 5.9983 |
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
| started | 2026-11-18 18:25:08 UTC |
| ended | 2026-11-19 03:15:26 UTC |
| wall-clock time (hours) | 8.8382 |
| of which training steps | 5.2165 |
| of which rollouts | 1.404 |
| of which validation | 1.5832 |
| of which sampling diagnostic | 0.59899 |
| of which checkpoints | 0.033533 |
| in no phase (start-up, pauses, restarts) | 0.0020168 |
| steps per second while training | 11.182 |
| seconds per rollout | 50.544 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_d_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_w_written_d_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.22193 0.22347 0.22595 0.22173 0.22563 0.2283 0.22424 0.22776 0.2225 0.22717 |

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
- [d_d90_s43.md](d_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.17065 | 0.31282 |
| 2142 | 50 | 0.45065 | 0.45869 |
| 4242 | 100 | 0.90254 | 0.88089 |
| 6342 | 150 | 0.8685 | 0.98032 |
| 8442 | 200 | 0.92224 | 0.99088 |
| 10542 | 250 | 0.90175 | 0.99115 |
| 12642 | 300 | 0.92958 | 0.98929 |
| 14742 | 350 | 0.94294 | 0.99038 |
| 16842 | 400 | 0.91892 | 0.91705 |
| 18942 | 450 | 0.91566 | 0.99411 |
| 21042 | 500 | 0.93495 | 1 |
| 23142 | 550 | 0.91687 | 0.99248 |
| 25242 | 600 | 0.9278 | 0.99487 |
| 27342 | 650 | 0.93362 | 0.98786 |
| 29442 | 700 | 0.90025 | 0.96398 |
| 31542 | 750 | 0.90136 | 0.98618 |
| 33642 | 800 | 0.90193 | 0.99769 |
| 35742 | 850 | 0.92406 | 0.99509 |
| 37842 | 900 | 0.88424 | 0.99989 |
| 39942 | 950 | 0.91558 | 0.9933 |
| 42042 | 1000 | 0.93928 | 0.99761 |
| 44142 | 1050 | 0.91602 | 0.99743 |
| 46242 | 1100 | 0.92544 | 0.98231 |
| 48342 | 1150 | 0.92964 | 0.99509 |
| 50442 | 1200 | 0.9003 | 0.99699 |
| 52542 | 1250 | 0.91402 | 0.99753 |
| 54642 | 1300 | 0.9347 | 0.99728 |
| 56742 | 1350 | 0.89381 | 0.9966 |
| 58842 | 1400 | 0.90671 | 0.9976 |
| 60942 | 1450 | 0.91341 | 0.9981 |
| 63042 | 1500 | 0.9132 | 1 |
| 65142 | 1550 | 0.93664 | 0.99384 |
| 67242 | 1600 | 0.93493 | 0.99861 |
| 69342 | 1650 | 0.93302 | 0.99999 |
| 71442 | 1700 | 0.922 | 1 |
| 73542 | 1750 | 0.92119 | 0.9987 |
| 75642 | 1800 | 0.94357 | 1 |
| 77742 | 1850 | 0.9164 | 0.99989 |
| 79842 | 1900 | 0.91218 | 0.99297 |
| 81942 | 1950 | 0.90506 | 1 |
| 84042 | 2000 | 0.90865 | 1 |
| 86142 | 2050 | 0.92781 | 0.99826 |
| 88242 | 2100 | 0.90972 | 0.99882 |
| 90342 | 2150 | 0.88116 | 0.99693 |
| 92442 | 2200 | 0.90796 | 0.99942 |
| 94542 | 2250 | 0.89602 | 0.99346 |
| 96642 | 2300 | 0.93169 | 1 |
| 98742 | 2350 | 0.90502 | 0.99968 |
| 100842 | 2400 | 0.89412 | 0.99752 |
| 102942 | 2450 | 0.85206 | 0.99838 |
| 105042 | 2500 | 0.88335 | 0.99624 |
| 107142 | 2550 | 0.89334 | 0.9988 |
| 109242 | 2600 | 0.91978 | 1 |
| 111342 | 2650 | 0.89191 | 0.99754 |
| 113442 | 2700 | 0.90516 | 0.99768 |
| 115542 | 2750 | 0.91574 | 0.99755 |
| 117642 | 2800 | 0.88831 | 0.99822 |
| 119742 | 2850 | 0.90621 | 0.99443 |
| 121842 | 2900 | 0.8993 | 0.99765 |
| 123942 | 2950 | 0.8998 | 0.99947 |
| 126042 | 3000 | 0.90062 | 0.99583 |
| 128142 | 3050 | 0.89682 | 0.99714 |
| 130242 | 3100 | 0.89599 | 0.99585 |
| 132342 | 3150 | 0.85549 | 0.99624 |
| 134442 | 3200 | 0.90495 | 1 |
| 136542 | 3250 | 0.88939 | 0.99933 |
| 138642 | 3300 | 0.86719 | 0.99774 |
| 140742 | 3350 | 0.87873 | 0.99661 |
| 142842 | 3400 | 0.8721 | 1 |
| 144942 | 3450 | 0.83774 | 0.99724 |
| 147042 | 3500 | 0.87685 | 0.99875 |
| 149142 | 3550 | 0.87024 | 0.99817 |
| 151242 | 3600 | 0.87392 | 1 |
| 153342 | 3650 | 0.86661 | 0.99935 |
| 155442 | 3700 | 0.88422 | 0.99333 |
| 157542 | 3750 | 0.90448 | 0.99922 |
| 159642 | 3800 | 0.83354 | 0.99754 |
| 161742 | 3850 | 0.85125 | 1 |
| 163842 | 3900 | 0.8552 | 0.99891 |
| 165942 | 3950 | 0.8634 | 0.99517 |
| 168042 | 4000 | 0.86385 | 1 |
| 170142 | 4050 | 0.83163 | 0.9997 |
| 172242 | 4100 | 0.86126 | 1 |
| 174342 | 4150 | 0.85466 | 1 |
| 176442 | 4200 | 0.83952 | 0.99635 |
| 178542 | 4250 | 0.8375 | 0.99457 |
| 180642 | 4300 | 0.82167 | 1 |
| 182742 | 4350 | 0.84465 | 0.99892 |
| 184842 | 4400 | 0.83082 | 1 |
| 186942 | 4450 | 0.82821 | 0.99864 |
| 189042 | 4500 | 0.84457 | 1 |
| 191142 | 4550 | 0.82855 | 0.99947 |
| 193242 | 4600 | 0.82284 | 1 |
| 195342 | 4650 | 0.81337 | 0.99932 |
| 197442 | 4700 | 0.82046 | 1 |
| 199542 | 4750 | 0.82829 | 0.99592 |
| 201642 | 4800 | 0.82047 | 1 |
| 203742 | 4850 | 0.81906 | 1 |
| 205842 | 4900 | 0.82496 | 0.99974 |
| 207942 | 4950 | 0.82145 | 0.99975 |

</details>
