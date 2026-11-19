# pc_w_sb201_written_cl_d90_s43

State: **completed**. Record made 2026-11-19 14:59:42 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_cl_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | cl_d90_s43.md |
| reply file sha256 | 189b254171f9d0e7a927b7ea79f5d8a1f75f029a23e091923dc931af77be1447 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 694 / 694 / 2554042 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11136 (after 42 steps) |
| best score | 0.93919 (after 4452 steps) |
| mean of the last 10 evaluations | 0.9096 |
| lowest of the last 10 evaluations | 0.88633 |
| last evaluation | 0.91269 (after 8442 steps) |
| score from training start positions, last evaluation | 0.98373 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 3822 steps (= epoch 91 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.074887 / 0.0022937 |
| validation loss, first / lowest / last | 0.071752 / 0.0089001 / 0.016876 |
| action error of the sampling diagnostic, last | 347.1 |
| largest gradient norm | 9.1221 |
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
| started | 2026-11-19 13:29:44 UTC |
| ended | 2026-11-19 14:44:26 UTC |
| wall-clock time (hours) | 1.245 |
| of which training steps | 0.26176 |
| of which rollouts | 0.88531 |
| of which validation | 0.072704 |
| of which sampling diagnostic | 0.025152 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.3587e-05 |
| steps per second while training | 8.9586 |
| seconds per rollout | 77.734 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_cl_d90_s43 |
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
| first 10 training losses | 0.051607 0.059169 0.082448 0.070835 0.07516 0.08056 0.086709 0.08711 0.067151 0.078442 |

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
- [cl_d90_s43.md](cl_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11136 | 0.21343 |
| 252 | 5 | 0.18266 | 0.20751 |
| 462 | 10 | 0.23871 | 0.43199 |
| 672 | 15 | 0.25655 | 0.26175 |
| 882 | 20 | 0.30957 | 0.2768 |
| 1092 | 25 | 0.31873 | 0.4316 |
| 1302 | 30 | 0.45364 | 0.37733 |
| 1512 | 35 | 0.6307 | 0.65179 |
| 1722 | 40 | 0.72216 | 0.72276 |
| 1932 | 45 | 0.76358 | 0.68658 |
| 2142 | 50 | 0.83381 | 0.91202 |
| 2352 | 55 | 0.86092 | 0.92812 |
| 2562 | 60 | 0.83666 | 0.94524 |
| 2772 | 65 | 0.86736 | 0.92793 |
| 2982 | 70 | 0.88556 | 0.96534 |
| 3192 | 75 | 0.88559 | 0.96461 |
| 3402 | 80 | 0.89654 | 0.95643 |
| 3612 | 85 | 0.8577 | 0.99084 |
| 3822 | 90 | 0.93268 | 0.96884 |
| 4032 | 95 | 0.88952 | 0.98074 |
| 4242 | 100 | 0.88069 | 0.95861 |
| 4452 | 105 | 0.93919 | 0.98039 |
| 4662 | 110 | 0.91373 | 0.99658 |
| 4872 | 115 | 0.92427 | 0.97729 |
| 5082 | 120 | 0.87842 | 0.98994 |
| 5292 | 125 | 0.88699 | 0.99105 |
| 5502 | 130 | 0.8699 | 0.97943 |
| 5712 | 135 | 0.88658 | 0.98135 |
| 5922 | 140 | 0.90978 | 0.98241 |
| 6132 | 145 | 0.92312 | 0.99367 |
| 6342 | 150 | 0.9317 | 0.9955 |
| 6552 | 155 | 0.88633 | 0.99931 |
| 6762 | 160 | 0.93565 | 0.99183 |
| 6972 | 165 | 0.92056 | 0.97171 |
| 7182 | 170 | 0.92378 | 0.98863 |
| 7392 | 175 | 0.90694 | 0.98361 |
| 7602 | 180 | 0.91372 | 0.98753 |
| 7812 | 185 | 0.90241 | 0.96366 |
| 8022 | 190 | 0.88718 | 0.9835 |
| 8232 | 195 | 0.90672 | 0.99693 |
| 8442 | 200 | 0.91269 | 0.98373 |

</details>
