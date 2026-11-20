# pc_w_sb201_written_cl_d90_s44

State: **completed**. Record made 2026-11-20 04:21:31 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_cl_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | cl_d90_s44.md |
| reply file sha256 | bcc4aa62677163466d80ce781c3f01c31ed3944040a0f11dd4d1b21d9faded75 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 499 / 1006 / 312822 |
| written on top of | random_init |
| largest written value | 4 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10329 (after 42 steps) |
| best score | 0.93024 (after 6342 steps) |
| mean of the last 10 evaluations | 0.89576 |
| lowest of the last 10 evaluations | 0.86705 |
| last evaluation | 0.87474 (after 8442 steps) |
| score from training start positions, last evaluation | 0.96252 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.12867 / 0.0023217 |
| validation loss, first / lowest / last | 0.12287 / 0.0088785 / 0.016253 |
| action error of the sampling diagnostic, last | 245.58 |
| largest gradient norm | 4.7812 |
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
| started | 2026-11-20 02:46:19 UTC |
| ended | 2026-11-20 04:01:03 UTC |
| wall-clock time (hours) | 1.2455 |
| of which training steps | 0.2395 |
| of which rollouts | 0.91348 |
| of which validation | 0.066922 |
| of which sampling diagnostic | 0.025472 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.295e-05 |
| steps per second while training | 9.7912 |
| seconds per rollout | 80.208 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_cl_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.15375 0.15306 0.13402 0.13637 0.13987 0.13216 0.12564 0.1413 0.12686 0.13563 |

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
- [cl_d90_s44.md](cl_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10329 | 0.11891 |
| 252 | 5 | 0.14517 | 0.22282 |
| 462 | 10 | 0.24483 | 0.28915 |
| 672 | 15 | 0.3083 | 0.30221 |
| 882 | 20 | 0.27794 | 0.51312 |
| 1092 | 25 | 0.28772 | 0.34393 |
| 1302 | 30 | 0.32538 | 0.32954 |
| 1512 | 35 | 0.38129 | 0.5377 |
| 1722 | 40 | 0.53316 | 0.59709 |
| 1932 | 45 | 0.65652 | 0.71791 |
| 2142 | 50 | 0.74309 | 0.79267 |
| 2352 | 55 | 0.75672 | 0.88773 |
| 2562 | 60 | 0.84329 | 0.94388 |
| 2772 | 65 | 0.86226 | 0.9548 |
| 2982 | 70 | 0.91353 | 0.97729 |
| 3192 | 75 | 0.88125 | 0.92956 |
| 3402 | 80 | 0.92255 | 0.98424 |
| 3612 | 85 | 0.88399 | 0.99478 |
| 3822 | 90 | 0.89096 | 0.98071 |
| 4032 | 95 | 0.90439 | 0.99771 |
| 4242 | 100 | 0.88955 | 0.98239 |
| 4452 | 105 | 0.86849 | 0.96791 |
| 4662 | 110 | 0.90547 | 0.96513 |
| 4872 | 115 | 0.90636 | 0.97633 |
| 5082 | 120 | 0.90594 | 0.97331 |
| 5292 | 125 | 0.85346 | 0.86683 |
| 5502 | 130 | 0.91018 | 0.98413 |
| 5712 | 135 | 0.89329 | 0.98039 |
| 5922 | 140 | 0.87771 | 0.98451 |
| 6132 | 145 | 0.91381 | 1 |
| 6342 | 150 | 0.93024 | 0.98872 |
| 6552 | 155 | 0.90251 | 0.99069 |
| 6762 | 160 | 0.90991 | 0.99011 |
| 6972 | 165 | 0.88391 | 0.99425 |
| 7182 | 170 | 0.86705 | 0.98639 |
| 7392 | 175 | 0.89076 | 0.99702 |
| 7602 | 180 | 0.91555 | 0.99739 |
| 7812 | 185 | 0.92143 | 0.99282 |
| 8022 | 190 | 0.88714 | 0.99103 |
| 8232 | 195 | 0.90462 | 0.98249 |
| 8442 | 200 | 0.87474 | 0.96252 |

</details>
