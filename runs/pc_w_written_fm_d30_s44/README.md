# pc_w_written_fm_d30_s44

State: **completed**. Record made 2026-11-21 19:49:22 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_written_fm_d30_s44

## What was run

|  |  |
|---|---|
| condition | arm F: writer saw the pilot's written networks and curves (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | fm_d30_s44.md |
| reply file sha256 | ca3293a30a8f4f2f856a9dfeaf098e6558389dbdd5928a11d356e7935f3a8dc9 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 877 / 1033 / 57218722 |
| written on top of | random_init |
| largest written value | 5000 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12781 (after 14 steps) |
| best score | 0.72175 (after 90314 steps) |
| mean of the last 10 evaluations | 0.61077 |
| lowest of the last 10 evaluations | 0.56695 |
| last evaluation | 0.64595 (after 207914 steps) |
| score from training start positions, last evaluation | 0.72021 |
| first reached 0.5 | 4214 steps (= epoch 100.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.070185 / 6.6945e-05 |
| validation loss, first / lowest / last | 0.068797 / 0.011785 / 0.072164 |
| action error of the sampling diagnostic, last | 0.92046 |
| largest gradient norm | 10.318 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | PC RTX 5070 Ti |
| host name | DESKTOP-OJLBDBK |
| GPU | NVIDIA GeForce RTX 5070 Ti, 16303 MiB, 610.88 |
| note | up to 3 runs shared the GPU; no MPS; paused while Valorant is open |
| torch / python | 2.7.1+cu128 / 3.9.25 |
| started | 2026-11-21 06:22:16 UTC |
| ended | 2026-11-21 19:20:00 UTC |
| wall-clock time (hours) | 12.962 |
| of which training steps | 9.0583 |
| of which rollouts | 2.5698 |
| of which validation | 0.37933 |
| of which sampling diagnostic | 0.90657 |
| of which checkpoints | 0.040859 |
| in no phase (start-up, pauses, restarts) | 0.0076591 |
| steps per second while training | 6.4398 |
| seconds per rollout | 92.511 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d30_s44 |
| final checkpoint on that machine | /home/justin/wsw_dp/runs/pc_w_written_fm_d30_s44/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.0753 0.082033 0.071468 0.070186 0.075944 0.072755 0.059479 0.063034 0.068273 0.065635 |

## Overrides on the command line

```
- training.seed=44
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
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
- [fm_d30_s44.md](fm_d30_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.12781 | 0.11283 |
| 2114 | 150 | 0.49307 | 0.58924 |
| 4214 | 300 | 0.65534 | 0.80212 |
| 6314 | 450 | 0.61776 | 0.76405 |
| 8414 | 600 | 0.53185 | 0.76172 |
| 10514 | 750 | 0.62645 | 0.88775 |
| 12614 | 900 | 0.62712 | 0.98858 |
| 14714 | 1050 | 0.60063 | 0.76102 |
| 16814 | 1200 | 0.59108 | 0.74005 |
| 18914 | 1350 | 0.66156 | 0.77292 |
| 21014 | 1500 | 0.618 | 0.68786 |
| 23114 | 1650 | 0.60953 | 0.88406 |
| 25214 | 1800 | 0.55961 | 0.73247 |
| 27314 | 1950 | 0.6534 | 0.80062 |
| 29414 | 2100 | 0.6745 | 0.87365 |
| 31514 | 2250 | 0.58683 | 0.87282 |
| 33614 | 2400 | 0.63771 | 0.88443 |
| 35714 | 2550 | 0.61933 | 0.77973 |
| 37814 | 2700 | 0.6564 | 0.83609 |
| 39914 | 2850 | 0.69701 | 0.79554 |
| 42014 | 3000 | 0.70342 | 0.8064 |
| 44114 | 3150 | 0.67435 | 0.86946 |
| 46214 | 3300 | 0.67866 | 0.79055 |
| 48314 | 3450 | 0.67018 | 0.99548 |
| 50414 | 3600 | 0.66208 | 0.80204 |
| 52514 | 3750 | 0.60096 | 0.86109 |
| 54614 | 3900 | 0.70156 | 0.86939 |
| 56714 | 4050 | 0.65295 | 0.80709 |
| 58814 | 4200 | 0.65432 | 0.80497 |
| 60914 | 4350 | 0.66366 | 0.87786 |
| 63014 | 4500 | 0.68398 | 0.82533 |
| 65114 | 4650 | 0.6493 | 0.89055 |
| 67214 | 4800 | 0.64048 | 0.97495 |
| 69314 | 4950 | 0.62607 | 0.80319 |
| 71414 | 5100 | 0.66561 | 0.97563 |
| 73514 | 5250 | 0.68432 | 0.64714 |
| 75614 | 5400 | 0.62101 | 0.73639 |
| 77714 | 5550 | 0.62211 | 0.98149 |
| 79814 | 5700 | 0.67382 | 0.82042 |
| 81914 | 5850 | 0.71318 | 0.81226 |
| 84014 | 6000 | 0.64031 | 0.98434 |
| 86114 | 6150 | 0.67405 | 0.92479 |
| 88214 | 6300 | 0.65517 | 0.81668 |
| 90314 | 6450 | 0.72175 | 0.91996 |
| 92414 | 6600 | 0.659 | 0.92465 |
| 94514 | 6750 | 0.65404 | 0.8519 |
| 96614 | 6900 | 0.67782 | 0.85554 |
| 98714 | 7050 | 0.63244 | 0.90329 |
| 100814 | 7200 | 0.61904 | 0.81457 |
| 102914 | 7350 | 0.64643 | 0.8549 |
| 105014 | 7500 | 0.62731 | 0.85318 |
| 107114 | 7650 | 0.65596 | 0.85135 |
| 109214 | 7800 | 0.64559 | 0.79861 |
| 111314 | 7950 | 0.63356 | 0.74996 |
| 113414 | 8100 | 0.68267 | 0.85962 |
| 115514 | 8250 | 0.63439 | 0.8466 |
| 117614 | 8400 | 0.6455 | 0.76477 |
| 119714 | 8550 | 0.60967 | 0.91161 |
| 121814 | 8700 | 0.62373 | 0.75526 |
| 123914 | 8850 | 0.64407 | 0.84709 |
| 126014 | 9000 | 0.64833 | 0.74685 |
| 128114 | 9150 | 0.63534 | 0.85496 |
| 130214 | 9300 | 0.61287 | 0.7641 |
| 132314 | 9450 | 0.64371 | 0.8544 |
| 134414 | 9600 | 0.61459 | 0.64913 |
| 136514 | 9750 | 0.60173 | 0.92579 |
| 138614 | 9900 | 0.61939 | 0.6572 |
| 140714 | 10050 | 0.58424 | 0.90702 |
| 142814 | 10200 | 0.60601 | 0.82744 |
| 144914 | 10350 | 0.63883 | 0.74181 |
| 147014 | 10500 | 0.64286 | 0.85124 |
| 149114 | 10650 | 0.63637 | 0.9236 |
| 151214 | 10800 | 0.62772 | 0.7883 |
| 153314 | 10950 | 0.61974 | 0.71973 |
| 155414 | 11100 | 0.62133 | 0.73602 |
| 157514 | 11250 | 0.63668 | 0.78685 |
| 159614 | 11400 | 0.6084 | 0.78787 |
| 161714 | 11550 | 0.62314 | 0.63415 |
| 163814 | 11700 | 0.59576 | 0.79037 |
| 165914 | 11850 | 0.59826 | 0.84465 |
| 168014 | 12000 | 0.60248 | 0.791 |
| 170114 | 12150 | 0.59032 | 0.67029 |
| 172214 | 12300 | 0.6422 | 0.6304 |
| 174314 | 12450 | 0.63352 | 0.72387 |
| 176414 | 12600 | 0.64296 | 0.72386 |
| 178514 | 12750 | 0.64172 | 0.79183 |
| 180614 | 12900 | 0.5979 | 0.62956 |
| 182714 | 13050 | 0.63335 | 0.71737 |
| 184814 | 13200 | 0.60548 | 0.71974 |
| 186914 | 13350 | 0.62195 | 0.72417 |
| 189014 | 13500 | 0.59337 | 0.62954 |
| 191114 | 13650 | 0.63467 | 0.71501 |
| 193214 | 13800 | 0.60842 | 0.74598 |
| 195314 | 13950 | 0.6076 | 0.62821 |
| 197414 | 14100 | 0.60865 | 0.72105 |
| 199514 | 14250 | 0.60504 | 0.72304 |
| 201614 | 14400 | 0.63703 | 0.62777 |
| 203714 | 14550 | 0.56695 | 0.62795 |
| 205814 | 14700 | 0.60001 | 0.62525 |
| 207914 | 14850 | 0.64595 | 0.72021 |

</details>
