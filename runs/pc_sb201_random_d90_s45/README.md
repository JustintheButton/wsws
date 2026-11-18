# pc_sb201_random_d90_s45

State: **completed**. Record made 2026-11-18 20:27:30 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_random_d90_s45

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10712 (after 42 steps) |
| best score | 0.90632 (after 7812 steps) |
| mean of the last 10 evaluations | 0.87251 |
| lowest of the last 10 evaluations | 0.84811 |
| last evaluation | 0.86628 (after 8442 steps) |
| score from training start positions, last evaluation | 0.93117 |
| first reached 0.5 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| first reached 0.8 | 4872 steps (= epoch 116 of a 90-demonstration run) |
| first reached 0.9 | 7812 steps (= epoch 186 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.93585 / 0.0050245 |
| validation loss, first / lowest / last | 0.89364 / 0.0088811 / 0.0094182 |
| action error of the sampling diagnostic, last | 1250.7 |
| largest gradient norm | 4.6862 |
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
| started | 2026-11-18 18:15:58 UTC |
| ended | 2026-11-18 19:50:37 UTC |
| wall-clock time (hours) | 1.5775 |
| of which training steps | 0.29872 |
| of which rollouts | 1.1591 |
| of which validation | 0.08494 |
| of which sampling diagnostic | 0.034629 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010085 |
| steps per second while training | 7.8502 |
| seconds per rollout | 101.78 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_random_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 1.0024 1.0004 0.99716 1.0053 0.99334 0.99706 0.98361 0.97204 0.97664 0.97169 |

## Overrides on the command line

```
- training.seed=45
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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10712 | 0.20132 |
| 252 | 5 | 0.10942 | 0.13073 |
| 462 | 10 | 0.16831 | 0.15739 |
| 672 | 15 | 0.1264 | 0.18782 |
| 882 | 20 | 0.28779 | 0.34013 |
| 1092 | 25 | 0.2439 | 0.29978 |
| 1302 | 30 | 0.26218 | 0.25295 |
| 1512 | 35 | 0.29377 | 0.31526 |
| 1722 | 40 | 0.25466 | 0.39842 |
| 1932 | 45 | 0.21322 | 0.47916 |
| 2142 | 50 | 0.27489 | 0.30137 |
| 2352 | 55 | 0.31323 | 0.28742 |
| 2562 | 60 | 0.34698 | 0.31485 |
| 2772 | 65 | 0.38341 | 0.35852 |
| 2982 | 70 | 0.36884 | 0.40742 |
| 3192 | 75 | 0.39102 | 0.46443 |
| 3402 | 80 | 0.50742 | 0.45757 |
| 3612 | 85 | 0.57084 | 0.3973 |
| 3822 | 90 | 0.57802 | 0.64309 |
| 4032 | 95 | 0.66985 | 0.69451 |
| 4242 | 100 | 0.70221 | 0.9183 |
| 4452 | 105 | 0.73443 | 0.81451 |
| 4662 | 110 | 0.7842 | 0.77297 |
| 4872 | 115 | 0.85956 | 0.91441 |
| 5082 | 120 | 0.80704 | 0.86119 |
| 5292 | 125 | 0.87387 | 0.93808 |
| 5502 | 130 | 0.88052 | 0.92009 |
| 5712 | 135 | 0.82505 | 0.86691 |
| 5922 | 140 | 0.80037 | 0.8926 |
| 6132 | 145 | 0.84177 | 0.89199 |
| 6342 | 150 | 0.81252 | 0.97279 |
| 6552 | 155 | 0.87038 | 0.93515 |
| 6762 | 160 | 0.86899 | 0.89438 |
| 6972 | 165 | 0.86036 | 0.9459 |
| 7182 | 170 | 0.86764 | 0.94926 |
| 7392 | 175 | 0.87824 | 0.98012 |
| 7602 | 180 | 0.88401 | 0.98098 |
| 7812 | 185 | 0.90632 | 0.97179 |
| 8022 | 190 | 0.84811 | 0.97784 |
| 8232 | 195 | 0.87473 | 0.89419 |
| 8442 | 200 | 0.86628 | 0.93117 |

</details>
