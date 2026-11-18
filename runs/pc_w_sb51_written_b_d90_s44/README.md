# pc_w_sb51_written_b_d90_s44

State: **completed**. Record made 2026-11-18 13:26:42 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_b_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | b_d90_s44.md |
| reply file sha256 | d079f57b5f5c648c413894d83b27bb1e163a1be33741f999ffcc0a0382d64fde |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 738 / 900 / 5216146 |
| written on top of | random_init |
| largest written value | 440 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.21586 (after 42 steps) |
| best score | 0.89002 (after 1932 steps) |
| mean of the last 10 evaluations | 0.73046 |
| lowest of the last 10 evaluations | 0.27364 |
| last evaluation | 0.87691 (after 2142 steps) |
| score from training start positions, last evaluation | 0.97739 |
| first reached 0.5 | 672 steps (= epoch 16 of a 90-demonstration run) |
| first reached 0.8 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.089359 / 0.004723 |
| validation loss, first / lowest / last | 0.085636 / 0.0071031 / 0.007419 |
| action error of the sampling diagnostic, last | 1311.7 |
| largest gradient norm | 2.1895 |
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
| started | 2026-11-18 12:07:03 UTC |
| ended | 2026-11-18 12:43:14 UTC |
| wall-clock time (hours) | 0.603 |
| of which training steps | 0.10271 |
| of which rollouts | 0.46003 |
| of which validation | 0.028813 |
| of which sampling diagnostic | 0.011414 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.5028e-05 |
| steps per second while training | 5.7929 |
| seconds per rollout | 150.56 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_b_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 51 |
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
| lr warmup steps | 214 |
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
| validation passes (spacings that differ) | 51 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 213 |
| learning rate at the last step | 0 |
| log rows (one per step) | 2142 |
| first 10 training losses | 0.10641 0.10877 0.094107 0.098139 0.09911 0.093503 0.082336 0.087306 0.10265 0.08469 |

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
- training.num_epochs=51
- training.rollout_every=5
- training.lr_warmup_steps=214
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
- [b_d90_s44.md](b_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.21586 | 0.21633 |
| 252 | 5 | 0.27364 | 0.2032 |
| 462 | 10 | 0.44667 | 0.39846 |
| 672 | 15 | 0.69925 | 0.65242 |
| 882 | 20 | 0.75494 | 0.82053 |
| 1092 | 25 | 0.82597 | 0.8067 |
| 1302 | 30 | 0.83073 | 0.91211 |
| 1512 | 35 | 0.82738 | 0.93009 |
| 1722 | 40 | 0.87913 | 0.8251 |
| 1932 | 45 | 0.89002 | 0.92936 |
| 2142 | 50 | 0.87691 | 0.97739 |

</details>
