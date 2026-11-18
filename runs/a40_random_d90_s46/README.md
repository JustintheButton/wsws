# a40_random_d90_s46

State: **completed**. Record made 2026-11-18 21:10:46 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_random_d90_s46

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 46 |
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
| score at the first evaluation | 0.12535 (after 42 steps) |
| best score | 0.9489 (after 151242 steps) |
| mean of the last 10 evaluations | 0.89917 |
| lowest of the last 10 evaluations | 0.89151 |
| last evaluation | 0.8968 (after 207942 steps) |
| score from training start positions, last evaluation | 0.98269 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 6342 steps (= epoch 151 of a 90-demonstration run) |
| first reached 0.9 | 10542 steps (= epoch 251 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.94707 / 8.3994e-05 |
| validation loss, first / lowest / last | 0.89335 / 0.009422 / 0.074817 |
| action error of the sampling diagnostic, last | 31.862 |
| largest gradient norm | 5.3368 |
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
| started | 2026-11-17 05:49:35 UTC |
| ended | 2026-11-18 20:11:16 UTC |
| wall-clock time (hours) | 38.361 |
| of which training steps | 21.499 |
| of which rollouts | 7.7246 |
| of which validation | 6.6376 |
| of which sampling diagnostic | 2.3729 |
| of which checkpoints | 0.11989 |
| in no phase (start-up, pauses, restarts) | 0.0067566 |
| steps per second while training | 2.7132 |
| seconds per rollout | 278.09 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s46 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_random_d90_s46/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 1.0321 1.0272 1.0317 1.0316 1.0203 1.0128 1.0157 1.0011 0.99794 0.97607 |

## Overrides on the command line

```
- training.seed=46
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
| 42 | 0 | 0.12535 | 0.10103 |
| 2142 | 50 | 0.28648 | 0.42074 |
| 4242 | 100 | 0.67184 | 0.68461 |
| 6342 | 150 | 0.85485 | 0.698 |
| 8442 | 200 | 0.86171 | 0.97367 |
| 10542 | 250 | 0.91535 | 0.97161 |
| 12642 | 300 | 0.84875 | 0.98541 |
| 14742 | 350 | 0.87838 | 0.81513 |
| 16842 | 400 | 0.90658 | 0.83229 |
| 18942 | 450 | 0.89128 | 0.99308 |
| 21042 | 500 | 0.91309 | 0.96549 |
| 23142 | 550 | 0.8634 | 0.82135 |
| 25242 | 600 | 0.86031 | 1 |
| 27342 | 650 | 0.87529 | 0.9228 |
| 29442 | 700 | 0.89153 | 0.92191 |
| 31542 | 750 | 0.85001 | 0.92106 |
| 33642 | 800 | 0.8635 | 0.95501 |
| 35742 | 850 | 0.85732 | 0.82499 |
| 37842 | 900 | 0.89707 | 0.99566 |
| 39942 | 950 | 0.85837 | 0.99481 |
| 42042 | 1000 | 0.89711 | 0.9968 |
| 44142 | 1050 | 0.89452 | 1 |
| 46242 | 1100 | 0.85683 | 0.99635 |
| 48342 | 1150 | 0.85664 | 0.98647 |
| 50442 | 1200 | 0.89634 | 0.99945 |
| 52542 | 1250 | 0.93358 | 0.99977 |
| 54642 | 1300 | 0.90633 | 0.99254 |
| 56742 | 1350 | 0.90748 | 0.99951 |
| 58842 | 1400 | 0.91534 | 0.99871 |
| 60942 | 1450 | 0.9297 | 0.99828 |
| 63042 | 1500 | 0.89839 | 0.99562 |
| 65142 | 1550 | 0.91828 | 1 |
| 67242 | 1600 | 0.89696 | 0.99999 |
| 69342 | 1650 | 0.91554 | 0.99835 |
| 71442 | 1700 | 0.90709 | 0.99408 |
| 73542 | 1750 | 0.89323 | 0.99584 |
| 75642 | 1800 | 0.91549 | 1 |
| 77742 | 1850 | 0.91845 | 0.99957 |
| 79842 | 1900 | 0.87638 | 0.99309 |
| 81942 | 1950 | 0.91732 | 0.99703 |
| 84042 | 2000 | 0.91838 | 1 |
| 86142 | 2050 | 0.91853 | 0.99615 |
| 88242 | 2100 | 0.87736 | 1 |
| 90342 | 2150 | 0.92669 | 0.99662 |
| 92442 | 2200 | 0.89735 | 0.99833 |
| 94542 | 2250 | 0.92964 | 0.99512 |
| 96642 | 2300 | 0.90842 | 0.99113 |
| 98742 | 2350 | 0.89935 | 0.99937 |
| 100842 | 2400 | 0.89752 | 0.99816 |
| 102942 | 2450 | 0.91582 | 1 |
| 105042 | 2500 | 0.90776 | 1 |
| 107142 | 2550 | 0.90614 | 0.99862 |
| 109242 | 2600 | 0.92781 | 0.99961 |
| 111342 | 2650 | 0.91034 | 1 |
| 113442 | 2700 | 0.89756 | 0.99624 |
| 115542 | 2750 | 0.89699 | 0.9961 |
| 117642 | 2800 | 0.91479 | 0.99696 |
| 119742 | 2850 | 0.9183 | 0.98889 |
| 121842 | 2900 | 0.88704 | 0.99322 |
| 123942 | 2950 | 0.8965 | 1 |
| 126042 | 3000 | 0.91566 | 0.99666 |
| 128142 | 3050 | 0.89728 | 0.99586 |
| 130242 | 3100 | 0.92699 | 0.99798 |
| 132342 | 3150 | 0.87797 | 0.98654 |
| 134442 | 3200 | 0.92049 | 0.9779 |
| 136542 | 3250 | 0.89898 | 1 |
| 138642 | 3300 | 0.90678 | 0.99875 |
| 140742 | 3350 | 0.89812 | 0.98838 |
| 142842 | 3400 | 0.92115 | 0.99258 |
| 144942 | 3450 | 0.89861 | 1 |
| 147042 | 3500 | 0.86754 | 0.99827 |
| 149142 | 3550 | 0.90896 | 1 |
| 151242 | 3600 | 0.9489 | 1 |
| 153342 | 3650 | 0.88864 | 0.98008 |
| 155442 | 3700 | 0.91564 | 1 |
| 157542 | 3750 | 0.87694 | 0.99228 |
| 159642 | 3800 | 0.89542 | 0.99939 |
| 161742 | 3850 | 0.91898 | 0.99149 |
| 163842 | 3900 | 0.89601 | 0.98635 |
| 165942 | 3950 | 0.8938 | 0.99559 |
| 168042 | 4000 | 0.89635 | 0.9955 |
| 170142 | 4050 | 0.89294 | 0.98407 |
| 172242 | 4100 | 0.91552 | 1 |
| 174342 | 4150 | 0.89492 | 1 |
| 176442 | 4200 | 0.89454 | 0.99821 |
| 178542 | 4250 | 0.8974 | 0.99605 |
| 180642 | 4300 | 0.91147 | 1 |
| 182742 | 4350 | 0.8972 | 1 |
| 184842 | 4400 | 0.91331 | 1 |
| 186942 | 4450 | 0.91522 | 0.99697 |
| 189042 | 4500 | 0.89151 | 0.98688 |
| 191142 | 4550 | 0.91151 | 0.99779 |
| 193242 | 4600 | 0.89237 | 0.98765 |
| 195342 | 4650 | 0.91181 | 0.99195 |
| 197442 | 4700 | 0.89578 | 0.98021 |
| 199542 | 4750 | 0.89316 | 0.99638 |
| 201642 | 4800 | 0.89425 | 0.98662 |
| 203742 | 4850 | 0.89311 | 0.98758 |
| 205842 | 4900 | 0.91136 | 0.98633 |
| 207942 | 4950 | 0.8968 | 0.98269 |

</details>
