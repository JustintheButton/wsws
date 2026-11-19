# pc_w_sb201_written_e_d90_s44

State: **completed**. Record made 2026-11-19 19:10:16 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_e_d90_s44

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
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10413 (after 42 steps) |
| best score | 0.94893 (after 7812 steps) |
| mean of the last 10 evaluations | 0.93834 |
| lowest of the last 10 evaluations | 0.91906 |
| last evaluation | 0.94794 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99278 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.050546 / 0.0021644 |
| validation loss, first / lowest / last | 0.050616 / 0.0080475 / 0.014585 |
| action error of the sampling diagnostic, last | 241.65 |
| largest gradient norm | 7.5672 |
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
| started | 2026-11-19 17:24:33 UTC |
| ended | 2026-11-19 18:40:02 UTC |
| wall-clock time (hours) | 1.2583 |
| of which training steps | 0.28608 |
| of which rollouts | 0.86188 |
| of which validation | 0.080489 |
| of which sampling diagnostic | 0.029715 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.3162e-05 |
| steps per second while training | 8.1971 |
| seconds per rollout | 75.677 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_e_d90_s44 |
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
| first 10 training losses | 0.057712 0.058416 0.050899 0.052826 0.052924 0.051957 0.047031 0.049654 0.054634 0.047933 |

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
- [e_d90_s44.md](e_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10413 | 0.23773 |
| 252 | 5 | 0.17507 | 0.17522 |
| 462 | 10 | 0.23091 | 0.40071 |
| 672 | 15 | 0.30538 | 0.42079 |
| 882 | 20 | 0.32753 | 0.38416 |
| 1092 | 25 | 0.35853 | 0.42466 |
| 1302 | 30 | 0.51232 | 0.59026 |
| 1512 | 35 | 0.64312 | 0.76004 |
| 1722 | 40 | 0.68873 | 0.75112 |
| 1932 | 45 | 0.7211 | 0.83064 |
| 2142 | 50 | 0.83281 | 0.90815 |
| 2352 | 55 | 0.86834 | 0.9583 |
| 2562 | 60 | 0.8459 | 0.81095 |
| 2772 | 65 | 0.89172 | 0.92272 |
| 2982 | 70 | 0.91727 | 0.93661 |
| 3192 | 75 | 0.89015 | 0.9117 |
| 3402 | 80 | 0.91361 | 0.97013 |
| 3612 | 85 | 0.91444 | 0.96696 |
| 3822 | 90 | 0.88994 | 0.97323 |
| 4032 | 95 | 0.87689 | 0.98494 |
| 4242 | 100 | 0.9028 | 0.98619 |
| 4452 | 105 | 0.90204 | 0.97707 |
| 4662 | 110 | 0.90538 | 0.96226 |
| 4872 | 115 | 0.93994 | 0.99588 |
| 5082 | 120 | 0.89659 | 0.99162 |
| 5292 | 125 | 0.891 | 0.99659 |
| 5502 | 130 | 0.93552 | 0.96681 |
| 5712 | 135 | 0.94726 | 0.98068 |
| 5922 | 140 | 0.94297 | 0.96941 |
| 6132 | 145 | 0.94191 | 0.98955 |
| 6342 | 150 | 0.94607 | 1 |
| 6552 | 155 | 0.94857 | 0.991 |
| 6762 | 160 | 0.92265 | 0.99184 |
| 6972 | 165 | 0.9449 | 0.99313 |
| 7182 | 170 | 0.91906 | 0.91508 |
| 7392 | 175 | 0.93104 | 0.9934 |
| 7602 | 180 | 0.94849 | 0.99373 |
| 7812 | 185 | 0.94893 | 0.97947 |
| 8022 | 190 | 0.92468 | 0.98674 |
| 8232 | 195 | 0.94712 | 0.9952 |
| 8442 | 200 | 0.94794 | 0.99278 |

</details>
