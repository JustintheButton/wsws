# pc_sb101_written_cl_d90_s42

State: **completed**. Record made 2026-11-18 21:27:38 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb101_written_cl_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | c_lossprobe.md |
| reply file sha256 | 14ea34faa1ffd435afb2571f5675bf8a7f7d627cb6c85e924878f5551df089c3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 313 / 313 / 197282 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11202 (after 42 steps) |
| best score | 0.67692 (after 4032 steps) |
| mean of the last 10 evaluations | 0.53948 |
| lowest of the last 10 evaluations | 0.31513 |
| last evaluation | 0.66045 (after 4242 steps) |
| score from training start positions, last evaluation | 0.74712 |
| first reached 0.5 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.2832 / 0.0064384 |
| validation loss, first / lowest / last | 0.22469 / 0.0080278 / 0.0081838 |
| action error of the sampling diagnostic, last | 1840.6 |
| largest gradient norm | 12.017 |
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
| started | 2026-11-18 20:14:38 UTC |
| ended | 2026-11-18 21:15:37 UTC |
| wall-clock time (hours) | 1.0163 |
| of which training steps | 0.17994 |
| of which rollouts | 0.76593 |
| of which validation | 0.050804 |
| of which sampling diagnostic | 0.019592 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.9559e-05 |
| steps per second while training | 6.5485 |
| seconds per rollout | 131.3 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb101_written_cl_d90_s42 |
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
| first 10 training losses | 0.35025 0.33407 0.3689 0.36339 0.35768 0.32492 0.35034 0.33892 0.34903 0.33157 |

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
- [c_lossprobe.md](c_lossprobe.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11202 | 0.10635 |
| 252 | 5 | 0.17171 | 0.15396 |
| 462 | 10 | 0.24232 | 0.27472 |
| 672 | 15 | 0.31993 | 0.34917 |
| 882 | 20 | 0.29629 | 0.36113 |
| 1092 | 25 | 0.30918 | 0.35992 |
| 1302 | 30 | 0.2949 | 0.32901 |
| 1512 | 35 | 0.307 | 0.47675 |
| 1722 | 40 | 0.24939 | 0.30657 |
| 1932 | 45 | 0.36916 | 0.38439 |
| 2142 | 50 | 0.37207 | 0.42686 |
| 2352 | 55 | 0.31513 | 0.39888 |
| 2562 | 60 | 0.39179 | 0.27237 |
| 2772 | 65 | 0.46271 | 0.5798 |
| 2982 | 70 | 0.53543 | 0.5274 |
| 3192 | 75 | 0.54288 | 0.70157 |
| 3402 | 80 | 0.5353 | 0.71132 |
| 3612 | 85 | 0.64355 | 0.60814 |
| 3822 | 90 | 0.63067 | 0.64607 |
| 4032 | 95 | 0.67692 | 0.77665 |
| 4242 | 100 | 0.66045 | 0.74712 |

</details>
