# pc_w_sb101_written_e_d90_s44

State: **completed**. Record made 2026-11-19 17:10:00 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_e_d90_s44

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.092597 (after 42 steps) |
| best score | 0.9171 (after 4032 steps) |
| mean of the last 10 evaluations | 0.88409 |
| lowest of the last 10 evaluations | 0.82071 |
| last evaluation | 0.89475 (after 4242 steps) |
| score from training start positions, last evaluation | 0.9789 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.050437 / 0.0036925 |
| validation loss, first / lowest / last | 0.050828 / 0.0080042 / 0.0085802 |
| action error of the sampling diagnostic, last | 752.78 |
| largest gradient norm | 6.4929 |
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
| started | 2026-11-19 16:14:27 UTC |
| ended | 2026-11-19 16:52:45 UTC |
| wall-clock time (hours) | 0.63826 |
| of which training steps | 0.13165 |
| of which rollouts | 0.45724 |
| of which validation | 0.035926 |
| of which sampling diagnostic | 0.013401 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.4777e-05 |
| steps per second while training | 8.9503 |
| seconds per rollout | 78.383 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_e_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.057712 0.058416 0.050898 0.052794 0.052892 0.051902 0.04698 0.049566 0.054453 0.047819 |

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
- [e_d90_s44.md](e_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.092597 | 0.21208 |
| 252 | 5 | 0.19697 | 0.29575 |
| 462 | 10 | 0.22149 | 0.3871 |
| 672 | 15 | 0.28599 | 0.33235 |
| 882 | 20 | 0.32144 | 0.2357 |
| 1092 | 25 | 0.32908 | 0.39813 |
| 1302 | 30 | 0.48307 | 0.57568 |
| 1512 | 35 | 0.61711 | 0.75117 |
| 1722 | 40 | 0.68569 | 0.81302 |
| 1932 | 45 | 0.75419 | 0.76947 |
| 2142 | 50 | 0.82417 | 0.83149 |
| 2352 | 55 | 0.86297 | 0.85996 |
| 2562 | 60 | 0.82071 | 0.95049 |
| 2772 | 65 | 0.8418 | 0.94276 |
| 2982 | 70 | 0.91567 | 0.94148 |
| 3192 | 75 | 0.90523 | 0.89203 |
| 3402 | 80 | 0.90948 | 0.9463 |
| 3612 | 85 | 0.89699 | 0.97386 |
| 3822 | 90 | 0.8762 | 0.97719 |
| 4032 | 95 | 0.9171 | 0.98476 |
| 4242 | 100 | 0.89475 | 0.9789 |

</details>
