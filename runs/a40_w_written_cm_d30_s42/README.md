# a40_w_written_cm_d30_s42

State: **completed**. Record made 2026-11-20 19:12:50 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_cm_d30_s42

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | cm_d30_s42.md |
| reply file sha256 | b34b417166af92033921ef5bce6707a52930adb2731352c9afc1a530786695cd |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 404 / 728 / 331260 |
| written on top of | random_init |
| largest written value | 1 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.17813 (after 14 steps) |
| best score | 0.68833 (after 31514 steps) |
| mean of the last 10 evaluations | 0.59167 |
| lowest of the last 10 evaluations | 0.56676 |
| last evaluation | 0.59456 (after 207914 steps) |
| score from training start positions, last evaluation | 0.68782 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.090137 / 3.1481e-05 |
| validation loss, first / lowest / last | 0.085989 / 0.014301 / 0.077269 |
| action error of the sampling diagnostic, last | 1.1311 |
| largest gradient norm | 5.3099 |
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
| started | 2026-11-20 01:33:47 UTC |
| ended | 2026-11-20 19:11:26 UTC |
| wall-clock time (hours) | 17.627 |
| of which training steps | 11.93 |
| of which rollouts | 3.7239 |
| of which validation | 0.5537 |
| of which sampling diagnostic | 1.3048 |
| of which checkpoints | 0.099039 |
| in no phase (start-up, pauses, restarts) | 0.016426 |
| steps per second while training | 4.8898 |
| seconds per rollout | 134.06 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_cm_d30_s42 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_cm_d30_s42/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.092811 0.089828 0.099305 0.096054 0.093362 0.08309 0.085831 0.090684 0.093927 0.083597 |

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
- [cm_d30_s42.md](cm_d30_s42.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.17813 | 0.14404 |
| 2114 | 150 | 0.59144 | 0.5765 |
| 4214 | 300 | 0.6027 | 0.89639 |
| 6314 | 450 | 0.60842 | 0.84017 |
| 8414 | 600 | 0.64064 | 0.87448 |
| 10514 | 750 | 0.60986 | 0.86212 |
| 12614 | 900 | 0.62171 | 0.83461 |
| 14714 | 1050 | 0.55282 | 0.82031 |
| 16814 | 1200 | 0.61008 | 0.83587 |
| 18914 | 1350 | 0.57917 | 0.62492 |
| 21014 | 1500 | 0.61984 | 0.70715 |
| 23114 | 1650 | 0.66811 | 0.79959 |
| 25214 | 1800 | 0.6294 | 0.69927 |
| 27314 | 1950 | 0.61683 | 0.67505 |
| 29414 | 2100 | 0.54588 | 0.69052 |
| 31514 | 2250 | 0.68833 | 0.82317 |
| 33614 | 2400 | 0.62931 | 0.69915 |
| 35714 | 2550 | 0.64392 | 0.69199 |
| 37814 | 2700 | 0.63274 | 0.68952 |
| 39914 | 2850 | 0.62529 | 0.83033 |
| 42014 | 3000 | 0.63799 | 0.68331 |
| 44114 | 3150 | 0.65784 | 0.68622 |
| 46214 | 3300 | 0.66382 | 0.69683 |
| 48314 | 3450 | 0.68261 | 0.68823 |
| 50414 | 3600 | 0.65291 | 0.83171 |
| 52514 | 3750 | 0.62214 | 0.68957 |
| 54614 | 3900 | 0.65736 | 0.67956 |
| 56714 | 4050 | 0.65018 | 0.66588 |
| 58814 | 4200 | 0.62553 | 0.68845 |
| 60914 | 4350 | 0.6625 | 0.69128 |
| 63014 | 4500 | 0.66475 | 0.67751 |
| 65114 | 4650 | 0.65027 | 0.81241 |
| 67214 | 4800 | 0.66714 | 0.6961 |
| 69314 | 4950 | 0.65663 | 0.67495 |
| 71414 | 5100 | 0.66686 | 0.6755 |
| 73514 | 5250 | 0.60918 | 0.6823 |
| 75614 | 5400 | 0.64911 | 0.68247 |
| 77714 | 5550 | 0.61895 | 0.68845 |
| 79814 | 5700 | 0.63738 | 0.67944 |
| 81914 | 5850 | 0.67807 | 0.68529 |
| 84014 | 6000 | 0.67091 | 0.68096 |
| 86114 | 6150 | 0.65531 | 0.68592 |
| 88214 | 6300 | 0.66189 | 0.68196 |
| 90314 | 6450 | 0.65257 | 0.69467 |
| 92414 | 6600 | 0.6355 | 0.68467 |
| 94514 | 6750 | 0.65251 | 0.68392 |
| 96614 | 6900 | 0.64453 | 0.68598 |
| 98714 | 7050 | 0.65741 | 0.68835 |
| 100814 | 7200 | 0.64344 | 0.69026 |
| 102914 | 7350 | 0.67984 | 0.69233 |
| 105014 | 7500 | 0.65607 | 0.68822 |
| 107114 | 7650 | 0.6431 | 0.69141 |
| 109214 | 7800 | 0.66417 | 0.68154 |
| 111314 | 7950 | 0.65187 | 0.67638 |
| 113414 | 8100 | 0.63489 | 0.68188 |
| 115514 | 8250 | 0.64443 | 0.6835 |
| 117614 | 8400 | 0.6337 | 0.67936 |
| 119714 | 8550 | 0.67555 | 0.68504 |
| 121814 | 8700 | 0.61003 | 0.68592 |
| 123914 | 8850 | 0.62513 | 0.68388 |
| 126014 | 9000 | 0.64196 | 0.69028 |
| 128114 | 9150 | 0.65396 | 0.68744 |
| 130214 | 9300 | 0.61062 | 0.6908 |
| 132314 | 9450 | 0.64728 | 0.69073 |
| 134414 | 9600 | 0.64302 | 0.6902 |
| 136514 | 9750 | 0.63063 | 0.68186 |
| 138614 | 9900 | 0.66177 | 0.6849 |
| 140714 | 10050 | 0.68227 | 0.68162 |
| 142814 | 10200 | 0.6359 | 0.68378 |
| 144914 | 10350 | 0.61884 | 0.68643 |
| 147014 | 10500 | 0.64763 | 0.68378 |
| 149114 | 10650 | 0.64327 | 0.6879 |
| 151214 | 10800 | 0.63687 | 0.68982 |
| 153314 | 10950 | 0.62792 | 0.68859 |
| 155414 | 11100 | 0.64915 | 0.65086 |
| 157514 | 11250 | 0.65848 | 0.69013 |
| 159614 | 11400 | 0.61113 | 0.69037 |
| 161714 | 11550 | 0.6606 | 0.69463 |
| 163814 | 11700 | 0.65663 | 0.69392 |
| 165914 | 11850 | 0.63554 | 0.69484 |
| 168014 | 12000 | 0.65076 | 0.69475 |
| 170114 | 12150 | 0.66703 | 0.68991 |
| 172214 | 12300 | 0.64727 | 0.6937 |
| 174314 | 12450 | 0.65492 | 0.68748 |
| 176414 | 12600 | 0.62341 | 0.68912 |
| 178514 | 12750 | 0.61341 | 0.69239 |
| 180614 | 12900 | 0.62291 | 0.69229 |
| 182714 | 13050 | 0.6104 | 0.69899 |
| 184814 | 13200 | 0.59709 | 0.68725 |
| 186914 | 13350 | 0.63442 | 0.69214 |
| 189014 | 13500 | 0.60355 | 0.69069 |
| 191114 | 13650 | 0.59092 | 0.69615 |
| 193214 | 13800 | 0.58618 | 0.69226 |
| 195314 | 13950 | 0.60194 | 0.68799 |
| 197414 | 14100 | 0.61176 | 0.68992 |
| 199514 | 14250 | 0.60566 | 0.69235 |
| 201614 | 14400 | 0.58334 | 0.69277 |
| 203714 | 14550 | 0.56676 | 0.68735 |
| 205814 | 14700 | 0.57206 | 0.69389 |
| 207914 | 14850 | 0.59456 | 0.68782 |

</details>
