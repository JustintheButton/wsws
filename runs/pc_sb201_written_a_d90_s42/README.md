# pc_sb201_written_a_d90_s42

State: **completed**. Record made 2026-11-18 18:27:15 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_a_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | a_all.md |
| reply file sha256 | d0d6f951e603441e8772975a995370dc425f2d61e1bc81ef4e65a9d74adbca8a |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1725 / 1922 / 16700735 |
| written on top of | random_init |
| largest written value | 20000 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11963 (after 42 steps) |
| best score | 0.94639 (after 7602 steps) |
| mean of the last 10 evaluations | 0.92134 |
| lowest of the last 10 evaluations | 0.90796 |
| last evaluation | 0.91038 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99133 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.9 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.058883 / 0.001636 |
| validation loss, first / lowest / last | 0.056491 / 0.008348 / 0.021268 |
| action error of the sampling diagnostic, last | 104.53 |
| largest gradient norm | 5.1331 |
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
| started | 2026-11-18 17:00:23 UTC |
| ended | 2026-11-18 18:15:29 UTC |
| wall-clock time (hours) | 1.2517 |
| of which training steps | 0.24308 |
| of which rollouts | 0.91272 |
| of which validation | 0.068603 |
| of which sampling diagnostic | 0.027188 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.023e-05 |
| steps per second while training | 9.6471 |
| seconds per rollout | 80.141 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_a_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.063465 0.050865 0.067085 0.066919 0.059612 0.048584 0.063568 0.064368 0.070095 0.059506 |

## Overrides on the command line

```
- training.seed=42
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
- [a_all.md](a_all.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11963 | 0.19252 |
| 252 | 5 | 0.30855 | 0.30456 |
| 462 | 10 | 0.26578 | 0.25364 |
| 672 | 15 | 0.38535 | 0.32284 |
| 882 | 20 | 0.5633 | 0.68751 |
| 1092 | 25 | 0.76001 | 0.90125 |
| 1302 | 30 | 0.86967 | 0.86715 |
| 1512 | 35 | 0.85121 | 0.96621 |
| 1722 | 40 | 0.90558 | 0.97534 |
| 1932 | 45 | 0.89501 | 0.90734 |
| 2142 | 50 | 0.85369 | 0.91627 |
| 2352 | 55 | 0.90803 | 0.95499 |
| 2562 | 60 | 0.90188 | 0.94459 |
| 2772 | 65 | 0.89182 | 0.98738 |
| 2982 | 70 | 0.91457 | 0.96543 |
| 3192 | 75 | 0.89022 | 0.90873 |
| 3402 | 80 | 0.92304 | 0.99529 |
| 3612 | 85 | 0.89348 | 0.99981 |
| 3822 | 90 | 0.90961 | 0.97282 |
| 4032 | 95 | 0.9134 | 0.99489 |
| 4242 | 100 | 0.9093 | 0.99855 |
| 4452 | 105 | 0.90831 | 0.99782 |
| 4662 | 110 | 0.88273 | 0.98518 |
| 4872 | 115 | 0.91129 | 0.9988 |
| 5082 | 120 | 0.90701 | 0.99736 |
| 5292 | 125 | 0.90796 | 0.98719 |
| 5502 | 130 | 0.93263 | 1 |
| 5712 | 135 | 0.92999 | 0.98756 |
| 5922 | 140 | 0.88767 | 0.98522 |
| 6132 | 145 | 0.93777 | 0.99715 |
| 6342 | 150 | 0.94278 | 0.98628 |
| 6552 | 155 | 0.91086 | 0.99855 |
| 6762 | 160 | 0.94534 | 0.98634 |
| 6972 | 165 | 0.91016 | 0.97651 |
| 7182 | 170 | 0.91373 | 0.99872 |
| 7392 | 175 | 0.90902 | 0.87118 |
| 7602 | 180 | 0.94639 | 0.98756 |
| 7812 | 185 | 0.93078 | 0.98945 |
| 8022 | 190 | 0.92879 | 0.99691 |
| 8232 | 195 | 0.90796 | 0.99221 |
| 8442 | 200 | 0.91038 | 0.99133 |

</details>
