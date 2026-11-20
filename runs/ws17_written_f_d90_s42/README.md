# ws17_written_f_d90_s42

State: **completed**. Record made 2026-11-20 11:47:21 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_f_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | f_pilot.md |
| reply file sha256 | f767629532aabd03775954f64df3a2395ccda6168448ae3f7e555d8aa80fc32c |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 688 / 1821 / 1803985 |
| written on top of | random_init |
| largest written value | 90 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12757 (after 42 steps) |
| best score | 0.95879 (after 81942 steps) |
| mean of the last 10 evaluations | 0.92915 |
| lowest of the last 10 evaluations | 0.91832 |
| last evaluation | 0.93245 (after 207942 steps) |
| score from training start positions, last evaluation | 0.99464 |
| first reached 0.5 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.040233 / 6.0475e-05 |
| validation loss, first / lowest / last | 0.039639 / 0.0089087 / 0.042904 |
| action error of the sampling diagnostic, last | 8.6846 |
| largest gradient norm | 5.2359 |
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
| started | 2026-11-19 22:26:10 UTC |
| ended | 2026-11-20 07:19:03 UTC |
| wall-clock time (hours) | 8.8814 |
| of which training steps | 5.3907 |
| of which rollouts | 1.222 |
| of which validation | 1.6224 |
| of which sampling diagnostic | 0.61062 |
| of which checkpoints | 0.033816 |
| in no phase (start-up, pauses, restarts) | 0.0019581 |
| steps per second while training | 10.821 |
| seconds per rollout | 43.993 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_f_d90_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_f_d90_s42/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.043537 0.035083 0.044955 0.046223 0.042396 0.032678 0.041268 0.041287 0.049173 0.038265 |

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
- [f_pilot.md](f_pilot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12757 | 0.20618 |
| 2142 | 50 | 0.91595 | 0.96962 |
| 4242 | 100 | 0.93269 | 0.98802 |
| 6342 | 150 | 0.95174 | 0.98756 |
| 8442 | 200 | 0.95474 | 0.989 |
| 10542 | 250 | 0.93666 | 1 |
| 12642 | 300 | 0.93529 | 0.99853 |
| 14742 | 350 | 0.95487 | 0.99897 |
| 16842 | 400 | 0.93616 | 0.99955 |
| 18942 | 450 | 0.9511 | 1 |
| 21042 | 500 | 0.9379 | 0.99923 |
| 23142 | 550 | 0.91689 | 0.99675 |
| 25242 | 600 | 0.93664 | 0.99488 |
| 27342 | 650 | 0.93463 | 0.99649 |
| 29442 | 700 | 0.95441 | 1 |
| 31542 | 750 | 0.91844 | 0.98023 |
| 33642 | 800 | 0.93624 | 0.99591 |
| 35742 | 850 | 0.9329 | 0.9929 |
| 37842 | 900 | 0.91584 | 0.99633 |
| 39942 | 950 | 0.95124 | 0.9975 |
| 42042 | 1000 | 0.95675 | 0.99857 |
| 44142 | 1050 | 0.91477 | 1 |
| 46242 | 1100 | 0.94016 | 0.99918 |
| 48342 | 1150 | 0.90304 | 0.99684 |
| 50442 | 1200 | 0.93744 | 0.99876 |
| 52542 | 1250 | 0.91734 | 0.99915 |
| 54642 | 1300 | 0.93823 | 0.99753 |
| 56742 | 1350 | 0.93041 | 0.99712 |
| 58842 | 1400 | 0.93216 | 1 |
| 60942 | 1450 | 0.93746 | 0.99965 |
| 63042 | 1500 | 0.93572 | 0.99343 |
| 65142 | 1550 | 0.93507 | 0.99802 |
| 67242 | 1600 | 0.9281 | 0.99688 |
| 69342 | 1650 | 0.93741 | 1 |
| 71442 | 1700 | 0.94006 | 1 |
| 73542 | 1750 | 0.9376 | 1 |
| 75642 | 1800 | 0.9378 | 1 |
| 77742 | 1850 | 0.95744 | 0.99957 |
| 79842 | 1900 | 0.93857 | 0.99991 |
| 81942 | 1950 | 0.95879 | 0.99987 |
| 84042 | 2000 | 0.93751 | 0.99891 |
| 86142 | 2050 | 0.93755 | 0.99852 |
| 88242 | 2100 | 0.95412 | 0.99811 |
| 90342 | 2150 | 0.95457 | 0.99548 |
| 92442 | 2200 | 0.95123 | 0.99989 |
| 94542 | 2250 | 0.9303 | 1 |
| 96642 | 2300 | 0.93455 | 0.99369 |
| 98742 | 2350 | 0.93774 | 1 |
| 100842 | 2400 | 0.93711 | 0.99929 |
| 102942 | 2450 | 0.93702 | 1 |
| 105042 | 2500 | 0.94639 | 0.99981 |
| 107142 | 2550 | 0.91963 | 1 |
| 109242 | 2600 | 0.95668 | 1 |
| 111342 | 2650 | 0.94677 | 0.99995 |
| 113442 | 2700 | 0.93751 | 1 |
| 115542 | 2750 | 0.94812 | 0.99889 |
| 117642 | 2800 | 0.93763 | 1 |
| 119742 | 2850 | 0.93851 | 1 |
| 121842 | 2900 | 0.93807 | 0.99991 |
| 123942 | 2950 | 0.95782 | 0.99943 |
| 126042 | 3000 | 0.95636 | 1 |
| 128142 | 3050 | 0.9583 | 1 |
| 130242 | 3100 | 0.95583 | 1 |
| 132342 | 3150 | 0.93773 | 0.99772 |
| 134442 | 3200 | 0.93547 | 0.99846 |
| 136542 | 3250 | 0.93606 | 0.9993 |
| 138642 | 3300 | 0.95391 | 1 |
| 140742 | 3350 | 0.9368 | 0.99055 |
| 142842 | 3400 | 0.9382 | 1 |
| 144942 | 3450 | 0.9341 | 1 |
| 147042 | 3500 | 0.93904 | 0.99369 |
| 149142 | 3550 | 0.93624 | 1 |
| 151242 | 3600 | 0.93628 | 1 |
| 153342 | 3650 | 0.93593 | 0.99922 |
| 155442 | 3700 | 0.93439 | 1 |
| 157542 | 3750 | 0.95744 | 1 |
| 159642 | 3800 | 0.93567 | 0.99576 |
| 161742 | 3850 | 0.9351 | 1 |
| 163842 | 3900 | 0.93887 | 1 |
| 165942 | 3950 | 0.93673 | 1 |
| 168042 | 4000 | 0.93276 | 0.9993 |
| 170142 | 4050 | 0.93328 | 0.9975 |
| 172242 | 4100 | 0.93587 | 1 |
| 174342 | 4150 | 0.93723 | 0.99675 |
| 176442 | 4200 | 0.92936 | 1 |
| 178542 | 4250 | 0.92896 | 0.99144 |
| 180642 | 4300 | 0.92947 | 0.99887 |
| 182742 | 4350 | 0.92787 | 1 |
| 184842 | 4400 | 0.93038 | 1 |
| 186942 | 4450 | 0.93018 | 1 |
| 189042 | 4500 | 0.9316 | 0.99587 |
| 191142 | 4550 | 0.93004 | 1 |
| 193242 | 4600 | 0.92871 | 1 |
| 195342 | 4650 | 0.91832 | 0.98164 |
| 197442 | 4700 | 0.92901 | 0.99844 |
| 199542 | 4750 | 0.93011 | 0.99743 |
| 201642 | 4800 | 0.92988 | 0.99869 |
| 203742 | 4850 | 0.92881 | 1 |
| 205842 | 4900 | 0.93254 | 0.99863 |
| 207942 | 4950 | 0.93245 | 0.99464 |

</details>
