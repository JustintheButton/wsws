# modal_written_c_d30_s44

State: **completed**. Record made 2026-11-17 20:33:07 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/modal_written_c_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs (network written with 90-demo information, reused at this demo count) |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | c_probe.md |
| reply file sha256 | 2972199435be51f923dffb2b66e306ae6362391a2da7b9598bc27fd624191974 |
| sha256 taken from | the file plan.py names for this condition (not recorded by the run itself) |
| statements read / numbers written / weights changed | 478 / 486 / 1305553 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10772 (after 14 steps) |
| best score | 0.67159 (after 12614 steps) |
| mean of the last 10 evaluations | 0.56676 |
| lowest of the last 10 evaluations | 0.54067 |
| last evaluation | 0.56609 (after 207914 steps) |
| score from training start positions, last evaluation | 0.8532 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.094917 / 2.2176e-05 |
| validation loss, first / lowest / last | 0.094218 / 0.014106 / 0.068854 |
| action error of the sampling diagnostic, last | 0.2091 |
| largest gradient norm | 26.435 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | Modal A10G |
| host name | not recorded (this record was made from the run's files, fetched to another machine) |
| GPU | NVIDIA A10G 24 GB (one per run, not shared; 6 CPU cores, 16 GB memory) |
| note | Modal workspace modalworkspace3, launched with modal_wsw.py |
| torch / python | not recorded |
| started | 2026-11-17 12:32:18 UTC |
| ended | 2026-11-17 17:25:39 UTC |
| wall-clock time (hours) | 4.8892 |
| of which training steps | 3.5042 |
| of which rollouts | 0.85171 |
| of which validation | 0.13633 |
| of which sampling diagnostic | 0.32725 |
| of which checkpoints | 0.058754 |
| in no phase (start-up, pauses, restarts) | 0.010906 |
| steps per second while training | 16.647 |
| seconds per rollout | 30.662 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | not recorded |
| output directory on that machine | Modal volume wsw-run (workspace modalworkspace3): runs/modal_written_c_d30_s44 |
| final checkpoint on that machine | Modal volume wsw-run (workspace modalworkspace3): runs/modal_written_c_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
| training demonstrations (max_train_episodes) | 30 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 15000 |
| batch size | 256 |
| evaluation every (epochs) | 150 |
| checkpoint every (epochs) | 150 |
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
| first 10 training losses | 0.096869 0.11362 0.096221 0.090354 0.099997 0.10488 0.078611 0.085737 0.090511 0.084451 |

## Overrides on the command line

```
- training.seed=44
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/vol/pusht_dp/data/pusht/pusht_cchi_v7_replay.zarr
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
- [c_probe.md](c_probe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.10772 | 0.1153 |
| 2114 | 150 | 0.61747 | 0.60003 |
| 4214 | 300 | 0.60586 | 0.94457 |
| 6314 | 450 | 0.64192 | 0.91712 |
| 8414 | 600 | 0.62224 | 0.73895 |
| 10514 | 750 | 0.65107 | 0.8482 |
| 12614 | 900 | 0.67159 | 0.67755 |
| 14714 | 1050 | 0.64827 | 0.60971 |
| 16814 | 1200 | 0.65315 | 0.75612 |
| 18914 | 1350 | 0.61179 | 0.76916 |
| 21014 | 1500 | 0.60636 | 0.80304 |
| 23114 | 1650 | 0.58955 | 0.74801 |
| 25214 | 1800 | 0.58212 | 0.68549 |
| 27314 | 1950 | 0.62485 | 0.83197 |
| 29414 | 2100 | 0.59072 | 0.71148 |
| 31514 | 2250 | 0.57722 | 0.67347 |
| 33614 | 2400 | 0.66504 | 0.79373 |
| 35714 | 2550 | 0.61252 | 0.78307 |
| 37814 | 2700 | 0.62426 | 0.84119 |
| 39914 | 2850 | 0.61844 | 0.66221 |
| 42014 | 3000 | 0.63675 | 0.75958 |
| 44114 | 3150 | 0.54256 | 0.84955 |
| 46214 | 3300 | 0.59772 | 0.71695 |
| 48314 | 3450 | 0.64895 | 0.86205 |
| 50414 | 3600 | 0.6165 | 0.86606 |
| 52514 | 3750 | 0.62914 | 0.8144 |
| 54614 | 3900 | 0.62019 | 0.9208 |
| 56714 | 4050 | 0.60759 | 0.99338 |
| 58814 | 4200 | 0.6047 | 0.95873 |
| 60914 | 4350 | 0.61945 | 0.86106 |
| 63014 | 4500 | 0.645 | 0.71271 |
| 65114 | 4650 | 0.63994 | 0.78545 |
| 67214 | 4800 | 0.61138 | 0.77733 |
| 69314 | 4950 | 0.62743 | 0.91211 |
| 71414 | 5100 | 0.64227 | 0.9104 |
| 73514 | 5250 | 0.6405 | 0.63317 |
| 75614 | 5400 | 0.57111 | 0.77536 |
| 77714 | 5550 | 0.6044 | 0.80436 |
| 79814 | 5700 | 0.6126 | 0.84726 |
| 81914 | 5850 | 0.61861 | 0.72734 |
| 84014 | 6000 | 0.63559 | 0.82713 |
| 86114 | 6150 | 0.63024 | 0.89185 |
| 88214 | 6300 | 0.56932 | 0.81739 |
| 90314 | 6450 | 0.63405 | 0.85768 |
| 92414 | 6600 | 0.6012 | 0.75166 |
| 94514 | 6750 | 0.59397 | 0.8706 |
| 96614 | 6900 | 0.60915 | 0.91496 |
| 98714 | 7050 | 0.60538 | 0.93141 |
| 100814 | 7200 | 0.62837 | 0.85089 |
| 102914 | 7350 | 0.6224 | 0.90911 |
| 105014 | 7500 | 0.5939 | 0.81547 |
| 107114 | 7650 | 0.62849 | 0.86484 |
| 109214 | 7800 | 0.63695 | 0.92525 |
| 111314 | 7950 | 0.59428 | 0.90222 |
| 113414 | 8100 | 0.57908 | 0.87978 |
| 115514 | 8250 | 0.64777 | 0.91848 |
| 117614 | 8400 | 0.63187 | 0.91885 |
| 119714 | 8550 | 0.57252 | 0.75901 |
| 121814 | 8700 | 0.60359 | 0.80793 |
| 123914 | 8850 | 0.59835 | 0.91034 |
| 126014 | 9000 | 0.57152 | 0.81986 |
| 128114 | 9150 | 0.57985 | 0.92117 |
| 130214 | 9300 | 0.57475 | 0.91086 |
| 132314 | 9450 | 0.62208 | 0.78441 |
| 134414 | 9600 | 0.53951 | 0.81018 |
| 136514 | 9750 | 0.60621 | 0.86621 |
| 138614 | 9900 | 0.5584 | 0.82187 |
| 140714 | 10050 | 0.5712 | 0.86667 |
| 142814 | 10200 | 0.54432 | 0.82269 |
| 144914 | 10350 | 0.60767 | 0.81781 |
| 147014 | 10500 | 0.61832 | 0.82894 |
| 149114 | 10650 | 0.53392 | 0.7013 |
| 151214 | 10800 | 0.58909 | 0.85026 |
| 153314 | 10950 | 0.56338 | 0.90206 |
| 155414 | 11100 | 0.52521 | 0.9641 |
| 157514 | 11250 | 0.53983 | 0.78294 |
| 159614 | 11400 | 0.53863 | 0.81202 |
| 161714 | 11550 | 0.55201 | 0.9209 |
| 163814 | 11700 | 0.55731 | 0.82235 |
| 165914 | 11850 | 0.54785 | 0.79957 |
| 168014 | 12000 | 0.55143 | 0.8505 |
| 170114 | 12150 | 0.5362 | 0.81074 |
| 172214 | 12300 | 0.54671 | 0.90612 |
| 174314 | 12450 | 0.54122 | 0.91448 |
| 176414 | 12600 | 0.54855 | 0.925 |
| 178514 | 12750 | 0.57034 | 0.91317 |
| 180614 | 12900 | 0.54017 | 0.85293 |
| 182714 | 13050 | 0.55785 | 0.76157 |
| 184814 | 13200 | 0.54311 | 0.75758 |
| 186914 | 13350 | 0.5599 | 0.7584 |
| 189014 | 13500 | 0.54994 | 0.75526 |
| 191114 | 13650 | 0.54067 | 0.85289 |
| 193214 | 13800 | 0.58783 | 0.85126 |
| 195314 | 13950 | 0.57177 | 0.84592 |
| 197414 | 14100 | 0.56987 | 0.85226 |
| 199514 | 14250 | 0.56746 | 0.77671 |
| 201614 | 14400 | 0.57258 | 0.78244 |
| 203714 | 14550 | 0.55132 | 0.75458 |
| 205814 | 14700 | 0.59004 | 0.77149 |
| 207914 | 14850 | 0.56609 | 0.8532 |

</details>
