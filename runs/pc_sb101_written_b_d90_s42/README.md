# pc_sb101_written_b_d90_s42

State: **completed**. Record made 2026-11-18 10:26:17 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_b_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | b_checkpoints.md |
| reply file sha256 | e5237ea0df45ded375938a1bf557d107a3a090f448d62f8328a89255f18f7817 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 676 / 1809 / 1800262 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12828 (after 42 steps) |
| best score | 0.94813 (after 4242 steps) |
| mean of the last 10 evaluations | 0.92579 |
| lowest of the last 10 evaluations | 0.89885 |
| last evaluation | 0.94813 (after 4242 steps) |
| score from training start positions, last evaluation | 0.98504 |
| first reached 0.5 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.8 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.9 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.040211 / 0.0035313 |
| validation loss, first / lowest / last | 0.03972 / 0.0086077 / 0.0099176 |
| action error of the sampling diagnostic, last | 530.79 |
| largest gradient norm | 8.2258 |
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
| started | 2026-11-18 08:46:18 UTC |
| ended | 2026-11-18 09:46:04 UTC |
| wall-clock time (hours) | 0.99618 |
| of which training steps | 0.19805 |
| of which rollouts | 0.72085 |
| of which validation | 0.055816 |
| of which sampling diagnostic | 0.021412 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.9975e-05 |
| steps per second while training | 5.9496 |
| seconds per rollout | 123.58 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_b_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 101 |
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
| lr warmup steps | 424 |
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
| validation passes (spacings that differ) | 101 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 423 |
| learning rate at the last step | 0 |
| log rows (one per step) | 4242 |
| first 10 training losses | 0.043588 0.0351 0.044884 0.046206 0.042458 0.032565 0.041166 0.041409 0.049182 0.038004 |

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
- training.num_epochs=101
- training.rollout_every=5
- training.lr_warmup_steps=424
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
- [b_checkpoints.md](b_checkpoints.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12828 | 0.18056 |
| 252 | 5 | 0.22183 | 0.37439 |
| 462 | 10 | 0.25921 | 0.27476 |
| 672 | 15 | 0.32976 | 0.2377 |
| 882 | 20 | 0.49588 | 0.49006 |
| 1092 | 25 | 0.67664 | 0.64489 |
| 1302 | 30 | 0.73701 | 0.86299 |
| 1512 | 35 | 0.78012 | 0.87184 |
| 1722 | 40 | 0.8259 | 0.83111 |
| 1932 | 45 | 0.84973 | 0.81117 |
| 2142 | 50 | 0.86149 | 0.92341 |
| 2352 | 55 | 0.89885 | 0.96216 |
| 2562 | 60 | 0.93548 | 0.89865 |
| 2772 | 65 | 0.91073 | 0.95784 |
| 2982 | 70 | 0.91879 | 0.96645 |
| 3192 | 75 | 0.91914 | 0.98749 |
| 3402 | 80 | 0.94185 | 0.96408 |
| 3612 | 85 | 0.94534 | 0.98304 |
| 3822 | 90 | 0.91792 | 0.95438 |
| 4032 | 95 | 0.92163 | 0.97452 |
| 4242 | 100 | 0.94813 | 0.98504 |

</details>
