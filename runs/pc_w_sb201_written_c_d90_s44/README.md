# pc_w_sb201_written_c_d90_s44

State: **completed**. Record made 2026-11-19 06:38:48 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_c_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | c_d90_s44.md |
| reply file sha256 | d551b86d1300e14495069ed268dfddc0debe8b47c64c061a2bdc570c882e6ac6 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 586 / 675 / 583438 |
| written on top of | random_init |
| largest written value | 20 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12725 (after 42 steps) |
| best score | 0.94038 (after 3612 steps) |
| mean of the last 10 evaluations | 0.9022 |
| lowest of the last 10 evaluations | 0.88611 |
| last evaluation | 0.92982 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99625 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.9 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.11286 / 0.0027196 |
| validation loss, first / lowest / last | 0.10656 / 0.0086155 / 0.012795 |
| action error of the sampling diagnostic, last | 318.86 |
| largest gradient norm | 4.6351 |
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
| started | 2026-11-19 04:53:17 UTC |
| ended | 2026-11-19 06:21:46 UTC |
| wall-clock time (hours) | 1.4747 |
| of which training steps | 0.26959 |
| of which rollouts | 1.1025 |
| of which validation | 0.074984 |
| of which sampling diagnostic | 0.027503 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010054 |
| steps per second while training | 8.6983 |
| seconds per rollout | 96.807 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_c_d90_s44 |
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
| first 10 training losses | 0.13226 0.1311 0.11962 0.12142 0.12569 0.12429 0.11306 0.11837 0.11489 0.11724 |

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
- [c_d90_s44.md](c_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12725 | 0.15992 |
| 252 | 5 | 0.18895 | 0.16622 |
| 462 | 10 | 0.23409 | 0.38239 |
| 672 | 15 | 0.28439 | 0.32974 |
| 882 | 20 | 0.27268 | 0.21309 |
| 1092 | 25 | 0.25417 | 0.29711 |
| 1302 | 30 | 0.40475 | 0.42272 |
| 1512 | 35 | 0.51429 | 0.65357 |
| 1722 | 40 | 0.71881 | 0.77558 |
| 1932 | 45 | 0.72228 | 0.78459 |
| 2142 | 50 | 0.78927 | 0.7997 |
| 2352 | 55 | 0.83262 | 0.90822 |
| 2562 | 60 | 0.84955 | 0.9572 |
| 2772 | 65 | 0.81709 | 0.92039 |
| 2982 | 70 | 0.8158 | 0.82634 |
| 3192 | 75 | 0.85843 | 0.92166 |
| 3402 | 80 | 0.89996 | 0.83678 |
| 3612 | 85 | 0.94038 | 0.96199 |
| 3822 | 90 | 0.90979 | 0.94116 |
| 4032 | 95 | 0.89891 | 0.97468 |
| 4242 | 100 | 0.8778 | 0.93014 |
| 4452 | 105 | 0.9026 | 0.93837 |
| 4662 | 110 | 0.92212 | 0.96898 |
| 4872 | 115 | 0.89898 | 0.97373 |
| 5082 | 120 | 0.91165 | 0.9939 |
| 5292 | 125 | 0.90611 | 0.99563 |
| 5502 | 130 | 0.91581 | 0.97161 |
| 5712 | 135 | 0.91259 | 0.97439 |
| 5922 | 140 | 0.91189 | 0.95793 |
| 6132 | 145 | 0.91305 | 0.98299 |
| 6342 | 150 | 0.92118 | 0.99195 |
| 6552 | 155 | 0.90474 | 0.89829 |
| 6762 | 160 | 0.89153 | 0.95943 |
| 6972 | 165 | 0.9101 | 0.98354 |
| 7182 | 170 | 0.89169 | 0.97958 |
| 7392 | 175 | 0.88688 | 0.98323 |
| 7602 | 180 | 0.92155 | 0.99291 |
| 7812 | 185 | 0.88611 | 0.98991 |
| 8022 | 190 | 0.90051 | 0.98864 |
| 8232 | 195 | 0.89903 | 0.9896 |
| 8442 | 200 | 0.92982 | 0.99625 |

</details>
