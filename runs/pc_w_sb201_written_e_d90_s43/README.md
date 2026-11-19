# pc_w_sb201_written_e_d90_s43

State: **completed**. Record made 2026-11-19 19:10:16 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_e_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | e_d90_s43.md |
| reply file sha256 | 2473a5be0a1642404a7b96adf3d9a64f37fb17742ed444dd40b9235d303a3103 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1248 / 2031 / 1777295 |
| written on top of | random_init |
| largest written value | 22 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.14216 (after 42 steps) |
| best score | 0.92887 (after 3192 steps) |
| mean of the last 10 evaluations | 0.88493 |
| lowest of the last 10 evaluations | 0.86048 |
| last evaluation | 0.88401 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99797 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.9 | 2772 steps (= epoch 66 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.036865 / 0.0020084 |
| validation loss, first / lowest / last | 0.041733 / 0.0076234 / 0.013062 |
| action error of the sampling diagnostic, last | 201.2 |
| largest gradient norm | 118.48 |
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
| started | 2026-11-19 17:15:32 UTC |
| ended | 2026-11-19 18:30:50 UTC |
| wall-clock time (hours) | 1.2549 |
| of which training steps | 0.28173 |
| of which rollouts | 0.86304 |
| of which validation | 0.079595 |
| of which sampling diagnostic | 0.030437 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.2861e-05 |
| steps per second while training | 8.3234 |
| seconds per rollout | 75.779 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_e_d90_s43 |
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
| first 10 training losses | 0.024418 0.027278 0.031544 0.031428 0.031671 0.037123 0.040995 0.042474 0.032322 0.038769 |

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
- [e_d90_s43.md](e_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.14216 | 0.1207 |
| 252 | 5 | 0.25897 | 0.19374 |
| 462 | 10 | 0.2747 | 0.3797 |
| 672 | 15 | 0.306 | 0.42611 |
| 882 | 20 | 0.38912 | 0.33687 |
| 1092 | 25 | 0.43419 | 0.53989 |
| 1302 | 30 | 0.53853 | 0.78402 |
| 1512 | 35 | 0.67478 | 0.62987 |
| 1722 | 40 | 0.83183 | 0.84991 |
| 1932 | 45 | 0.86653 | 0.89151 |
| 2142 | 50 | 0.87885 | 0.93998 |
| 2352 | 55 | 0.88317 | 0.97239 |
| 2562 | 60 | 0.88714 | 0.99074 |
| 2772 | 65 | 0.90658 | 0.98092 |
| 2982 | 70 | 0.88321 | 0.94935 |
| 3192 | 75 | 0.92887 | 0.98228 |
| 3402 | 80 | 0.91989 | 0.99367 |
| 3612 | 85 | 0.92841 | 0.9686 |
| 3822 | 90 | 0.91254 | 0.90542 |
| 4032 | 95 | 0.91612 | 0.99713 |
| 4242 | 100 | 0.90934 | 0.95312 |
| 4452 | 105 | 0.92379 | 0.99811 |
| 4662 | 110 | 0.90392 | 0.99328 |
| 4872 | 115 | 0.90616 | 0.9854 |
| 5082 | 120 | 0.90953 | 0.99253 |
| 5292 | 125 | 0.89639 | 0.98821 |
| 5502 | 130 | 0.90985 | 0.98232 |
| 5712 | 135 | 0.91608 | 0.99738 |
| 5922 | 140 | 0.88518 | 0.99144 |
| 6132 | 145 | 0.86509 | 0.9934 |
| 6342 | 150 | 0.89546 | 0.99538 |
| 6552 | 155 | 0.88388 | 0.98002 |
| 6762 | 160 | 0.87685 | 0.97843 |
| 6972 | 165 | 0.86048 | 0.998 |
| 7182 | 170 | 0.86121 | 0.84086 |
| 7392 | 175 | 0.89691 | 0.98167 |
| 7602 | 180 | 0.88919 | 0.92262 |
| 7812 | 185 | 0.90788 | 0.97606 |
| 8022 | 190 | 0.90762 | 0.85015 |
| 8232 | 195 | 0.88125 | 1 |
| 8442 | 200 | 0.88401 | 0.99797 |

</details>
