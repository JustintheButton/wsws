# pc_w_sb201_written_d_d90_s43

State: **completed**. Record made 2026-11-19 00:38:01 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_d_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | d_d90_s43.md |
| reply file sha256 | a065f56b7d912b70d4e6a9d7572ca181b9efeab319dd10624d7560c672de3e91 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 381 / 469 / 319752 |
| written on top of | random_init |
| largest written value | 2.205 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.18181 (after 42 steps) |
| best score | 0.94841 (after 7602 steps) |
| mean of the last 10 evaluations | 0.91837 |
| lowest of the last 10 evaluations | 0.88843 |
| last evaluation | 0.92553 (after 8442 steps) |
| score from training start positions, last evaluation | 0.88364 |
| first reached 0.5 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.8 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| first reached 0.9 | 4662 steps (= epoch 111 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.22361 / 0.0033499 |
| validation loss, first / lowest / last | 0.22014 / 0.0084954 / 0.010659 |
| action error of the sampling diagnostic, last | 817.27 |
| largest gradient norm | 6.0059 |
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
| started | 2026-11-18 22:37:48 UTC |
| ended | 2026-11-19 00:08:45 UTC |
| wall-clock time (hours) | 1.5158 |
| of which training steps | 0.29666 |
| of which rollouts | 1.1022 |
| of which validation | 0.083974 |
| of which sampling diagnostic | 0.03295 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.5351e-05 |
| steps per second while training | 7.9047 |
| seconds per rollout | 96.774 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_d_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.22193 0.22347 0.22595 0.22173 0.22563 0.2283 0.22423 0.22776 0.2225 0.22717 |

## Overrides on the command line

```
- training.seed=43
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
- [d_d90_s43.md](d_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.18181 | 0.27438 |
| 252 | 5 | 0.13306 | 0.16989 |
| 462 | 10 | 0.23518 | 0.33001 |
| 672 | 15 | 0.25776 | 0.26886 |
| 882 | 20 | 0.3287 | 0.30732 |
| 1092 | 25 | 0.30296 | 0.3184 |
| 1302 | 30 | 0.28201 | 0.29771 |
| 1512 | 35 | 0.29504 | 0.34493 |
| 1722 | 40 | 0.31419 | 0.53506 |
| 1932 | 45 | 0.3357 | 0.35866 |
| 2142 | 50 | 0.44755 | 0.4479 |
| 2352 | 55 | 0.62234 | 0.48082 |
| 2562 | 60 | 0.65377 | 0.46268 |
| 2772 | 65 | 0.73417 | 0.56503 |
| 2982 | 70 | 0.7625 | 0.66147 |
| 3192 | 75 | 0.77479 | 0.82812 |
| 3402 | 80 | 0.78863 | 0.76765 |
| 3612 | 85 | 0.84158 | 0.85003 |
| 3822 | 90 | 0.83876 | 0.83008 |
| 4032 | 95 | 0.88712 | 0.90157 |
| 4242 | 100 | 0.89391 | 0.92046 |
| 4452 | 105 | 0.87796 | 0.78078 |
| 4662 | 110 | 0.91675 | 0.96406 |
| 4872 | 115 | 0.88882 | 0.95045 |
| 5082 | 120 | 0.89077 | 0.82133 |
| 5292 | 125 | 0.86154 | 0.94804 |
| 5502 | 130 | 0.89528 | 0.94572 |
| 5712 | 135 | 0.94618 | 0.97813 |
| 5922 | 140 | 0.91887 | 0.96984 |
| 6132 | 145 | 0.91507 | 0.97563 |
| 6342 | 150 | 0.89389 | 0.91388 |
| 6552 | 155 | 0.90551 | 0.98458 |
| 6762 | 160 | 0.9209 | 0.98062 |
| 6972 | 165 | 0.92558 | 0.9838 |
| 7182 | 170 | 0.88843 | 0.9852 |
| 7392 | 175 | 0.91431 | 0.9016 |
| 7602 | 180 | 0.94841 | 0.98931 |
| 7812 | 185 | 0.91148 | 0.98173 |
| 8022 | 190 | 0.9193 | 0.91547 |
| 8232 | 195 | 0.9243 | 0.98359 |
| 8442 | 200 | 0.92553 | 0.88364 |

</details>
