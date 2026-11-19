# pc_w_sb201_written_b_d90_s46

State: **completed**. Record made 2026-11-19 18:10:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_b_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | b_d90_s46.md |
| reply file sha256 | edcf926c9cfcd0481b1566ab6ae83ec3b939a4bdce9786069a4595b0893622c3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1833 / 2145 / 4629358 |
| written on top of | random_init |
| largest written value | 30 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.17815 (after 42 steps) |
| best score | 0.94073 (after 5922 steps) |
| mean of the last 10 evaluations | 0.88038 |
| lowest of the last 10 evaluations | 0.83783 |
| last evaluation | 0.87309 (after 8442 steps) |
| score from training start positions, last evaluation | 0.96623 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.075092 / 0.0019195 |
| validation loss, first / lowest / last | 0.067966 / 0.007391 / 0.012316 |
| action error of the sampling diagnostic, last | 273.89 |
| largest gradient norm | 5.2366 |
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
| started | 2026-11-19 16:00:26 UTC |
| ended | 2026-11-19 17:15:16 UTC |
| wall-clock time (hours) | 1.2472 |
| of which training steps | 0.24711 |
| of which rollouts | 0.90064 |
| of which validation | 0.070527 |
| of which sampling diagnostic | 0.028791 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.2414e-05 |
| steps per second while training | 9.4899 |
| seconds per rollout | 79.081 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_b_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 201 |
| batch size | 256 |
| evaluation every (epochs) | 5 |
| checkpoint every (epochs) | 50 |
| keep the last checkpoint | no |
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
| validation passes (spacings that differ) | 201 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 8442 |
| first 10 training losses | 0.06511 0.080544 0.077685 0.065226 0.083399 0.088269 0.075294 0.069613 0.08569 0.082165 |

## Overrides on the command line

```
- training.seed=46
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/home/justin/wsw_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- training.num_epochs=201
- training.rollout_every=5
- training.lr_warmup_steps=500
- checkpoint.save_last_ckpt=False
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [b_d90_s46.md](b_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.17815 | 0.26096 |
| 252 | 5 | 0.22297 | 0.4252 |
| 462 | 10 | 0.29802 | 0.39013 |
| 672 | 15 | 0.28317 | 0.46106 |
| 882 | 20 | 0.23769 | 0.3914 |
| 1092 | 25 | 0.31607 | 0.44042 |
| 1302 | 30 | 0.37591 | 0.25331 |
| 1512 | 35 | 0.57832 | 0.63813 |
| 1722 | 40 | 0.68526 | 0.58761 |
| 1932 | 45 | 0.73502 | 0.73308 |
| 2142 | 50 | 0.7956 | 0.73088 |
| 2352 | 55 | 0.85227 | 0.79037 |
| 2562 | 60 | 0.79671 | 0.89221 |
| 2772 | 65 | 0.80192 | 0.92026 |
| 2982 | 70 | 0.921 | 0.96826 |
| 3192 | 75 | 0.90205 | 0.88547 |
| 3402 | 80 | 0.93667 | 0.95062 |
| 3612 | 85 | 0.87605 | 0.85214 |
| 3822 | 90 | 0.89264 | 0.96421 |
| 4032 | 95 | 0.93286 | 0.9689 |
| 4242 | 100 | 0.93191 | 0.98686 |
| 4452 | 105 | 0.9156 | 0.99368 |
| 4662 | 110 | 0.93228 | 0.83827 |
| 4872 | 115 | 0.88616 | 0.97289 |
| 5082 | 120 | 0.89 | 0.9976 |
| 5292 | 125 | 0.92321 | 0.99403 |
| 5502 | 130 | 0.91012 | 0.98801 |
| 5712 | 135 | 0.93367 | 0.97797 |
| 5922 | 140 | 0.94073 | 0.98819 |
| 6132 | 145 | 0.87732 | 0.962 |
| 6342 | 150 | 0.92696 | 0.96925 |
| 6552 | 155 | 0.92496 | 0.98221 |
| 6762 | 160 | 0.89454 | 0.98919 |
| 6972 | 165 | 0.91491 | 0.99753 |
| 7182 | 170 | 0.88598 | 0.97628 |
| 7392 | 175 | 0.8888 | 0.99041 |
| 7602 | 180 | 0.87326 | 0.99316 |
| 7812 | 185 | 0.83783 | 0.99914 |
| 8022 | 190 | 0.85332 | 0.98645 |
| 8232 | 195 | 0.85709 | 0.97831 |
| 8442 | 200 | 0.87309 | 0.96623 |

</details>
