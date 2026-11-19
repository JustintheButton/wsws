# pc_w_sb101_written_b_d90_s45

State: **completed**. Record made 2026-11-19 14:59:41 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_b_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | b_d90_s45.md |
| reply file sha256 | 03201b959b50a83d307a4a23251f35150bb866043f1c83956b23a8ac87c1f2a3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 739 / 1123 / 1374934 |
| written on top of | random_init |
| largest written value | 400 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.15719 (after 42 steps) |
| best score | 0.9508 (after 3402 steps) |
| mean of the last 10 evaluations | 0.90912 |
| lowest of the last 10 evaluations | 0.87065 |
| last evaluation | 0.89026 (after 4242 steps) |
| score from training start positions, last evaluation | 0.98531 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.9 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.082257 / 0.0033536 |
| validation loss, first / lowest / last | 0.076939 / 0.0074754 / 0.0085978 |
| action error of the sampling diagnostic, last | 624.57 |
| largest gradient norm | 2.4507 |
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
| started | 2026-11-19 14:12:48 UTC |
| ended | 2026-11-19 14:51:00 UTC |
| wall-clock time (hours) | 0.6369 |
| of which training steps | 0.11635 |
| of which rollouts | 0.47638 |
| of which validation | 0.032167 |
| of which sampling diagnostic | 0.011965 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.6375e-05 |
| steps per second while training | 10.128 |
| seconds per rollout | 81.664 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_b_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 0.090627 0.088806 0.073569 0.089897 0.10089 0.10451 0.092229 0.081318 0.095664 0.075641 |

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
- [b_d90_s45.md](b_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.15719 | 0.22106 |
| 252 | 5 | 0.19225 | 0.17384 |
| 462 | 10 | 0.26372 | 0.31423 |
| 672 | 15 | 0.29585 | 0.23815 |
| 882 | 20 | 0.50642 | 0.56931 |
| 1092 | 25 | 0.63439 | 0.69991 |
| 1302 | 30 | 0.79743 | 0.7212 |
| 1512 | 35 | 0.8195 | 0.87624 |
| 1722 | 40 | 0.90002 | 0.94875 |
| 1932 | 45 | 0.90775 | 0.96895 |
| 2142 | 50 | 0.91216 | 0.97638 |
| 2352 | 55 | 0.89319 | 0.95294 |
| 2562 | 60 | 0.9097 | 0.99154 |
| 2772 | 65 | 0.91771 | 0.98894 |
| 2982 | 70 | 0.94698 | 0.97451 |
| 3192 | 75 | 0.92387 | 0.97001 |
| 3402 | 80 | 0.9508 | 0.98309 |
| 3612 | 85 | 0.9043 | 0.97695 |
| 3822 | 90 | 0.87065 | 0.90947 |
| 4032 | 95 | 0.8837 | 0.98715 |
| 4242 | 100 | 0.89026 | 0.98531 |

</details>
