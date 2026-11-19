# pc_w_sb101_written_b_d90_s44

State: **completed**. Record made 2026-11-19 14:59:41 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_b_d90_s44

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.17427 (after 42 steps) |
| best score | 0.9229 (after 2982 steps) |
| mean of the last 10 evaluations | 0.89482 |
| lowest of the last 10 evaluations | 0.85063 |
| last evaluation | 0.90872 (after 4242 steps) |
| score from training start positions, last evaluation | 0.96651 |
| first reached 0.5 | 672 steps (= epoch 16 of a 90-demonstration run) |
| first reached 0.8 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.9 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.091066 / 0.0035936 |
| validation loss, first / lowest / last | 0.089626 / 0.0077342 / 0.0081204 |
| action error of the sampling diagnostic, last | 756.95 |
| largest gradient norm | 1.9008 |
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
| started | 2026-11-19 13:42:15 UTC |
| ended | 2026-11-19 14:20:27 UTC |
| wall-clock time (hours) | 0.63646 |
| of which training steps | 0.13455 |
| of which rollouts | 0.45346 |
| of which validation | 0.036524 |
| of which sampling diagnostic | 0.011883 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.6939e-05 |
| steps per second while training | 8.7576 |
| seconds per rollout | 77.736 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_b_d90_s44 |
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
| first 10 training losses | 0.10641 0.10877 0.094205 0.098426 0.099667 0.094204 0.083064 0.088264 0.10349 0.085273 |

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
- [b_d90_s44.md](b_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.17427 | 0.15443 |
| 252 | 5 | 0.27566 | 0.30459 |
| 462 | 10 | 0.33521 | 0.27174 |
| 672 | 15 | 0.61307 | 0.6502 |
| 882 | 20 | 0.71773 | 0.46825 |
| 1092 | 25 | 0.84254 | 0.92587 |
| 1302 | 30 | 0.82888 | 0.80526 |
| 1512 | 35 | 0.86954 | 0.94437 |
| 1722 | 40 | 0.90521 | 0.97519 |
| 1932 | 45 | 0.88115 | 0.88845 |
| 2142 | 50 | 0.87212 | 0.97813 |
| 2352 | 55 | 0.88206 | 0.94057 |
| 2562 | 60 | 0.88042 | 0.90777 |
| 2772 | 65 | 0.87772 | 0.96906 |
| 2982 | 70 | 0.9229 | 0.95983 |
| 3192 | 75 | 0.90903 | 0.97725 |
| 3402 | 80 | 0.90552 | 0.97229 |
| 3612 | 85 | 0.91547 | 0.98333 |
| 3822 | 90 | 0.85063 | 0.96757 |
| 4032 | 95 | 0.89576 | 0.9698 |
| 4242 | 100 | 0.90872 | 0.96651 |

</details>
