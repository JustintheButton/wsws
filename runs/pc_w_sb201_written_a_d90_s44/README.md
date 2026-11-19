# pc_w_sb201_written_a_d90_s44

State: **completed**. Record made 2026-11-19 12:59:26 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_a_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | a_d90_s44.md |
| reply file sha256 | 139ccb446bd0b60a7780ebfcaefa87da19b827646f460776f7dc35a802677cf0 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1126 / 1326 / 1531389 |
| written on top of | random_init |
| largest written value | 414.78 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.4243 (after 42 steps) |
| best score | 0.96489 (after 6342 steps) |
| mean of the last 10 evaluations | 0.92784 |
| lowest of the last 10 evaluations | 0.9194 |
| last evaluation | 0.92369 (after 8442 steps) |
| score from training start positions, last evaluation | 0.98569 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.079015 / 0.0021886 |
| validation loss, first / lowest / last | 0.073001 / 0.0082057 / 0.016098 |
| action error of the sampling diagnostic, last | 265.2 |
| largest gradient norm | 17.511 |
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
| started | 2026-11-19 07:27:29 UTC |
| ended | 2026-11-19 12:19:56 UTC |
| wall-clock time (hours) | 4.8742 |
| of which training steps | 0.36472 |
| of which rollouts | 4.3716 |
| of which validation | 0.10147 |
| of which sampling diagnostic | 0.036245 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010481 |
| steps per second while training | 6.4296 |
| seconds per rollout | 383.85 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_a_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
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
| first 10 training losses | 0.098766 0.10184 0.082929 0.085776 0.091632 0.089907 0.073161 0.084144 0.094403 0.071666 |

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
- [a_d90_s44.md](a_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.4243 | 0.50788 |
| 252 | 5 | 0.16928 | 0.29113 |
| 462 | 10 | 0.31588 | 0.30825 |
| 672 | 15 | 0.31972 | 0.44215 |
| 882 | 20 | 0.35877 | 0.25415 |
| 1092 | 25 | 0.32981 | 0.37314 |
| 1302 | 30 | 0.49429 | 0.50771 |
| 1512 | 35 | 0.59135 | 0.68062 |
| 1722 | 40 | 0.64499 | 0.56273 |
| 1932 | 45 | 0.73071 | 0.75905 |
| 2142 | 50 | 0.77937 | 0.823 |
| 2352 | 55 | 0.76958 | 0.92616 |
| 2562 | 60 | 0.85743 | 0.8236 |
| 2772 | 65 | 0.87817 | 0.98241 |
| 2982 | 70 | 0.91795 | 0.84535 |
| 3192 | 75 | 0.90281 | 0.94258 |
| 3402 | 80 | 0.91515 | 0.97367 |
| 3612 | 85 | 0.925 | 0.96081 |
| 3822 | 90 | 0.9123 | 0.96555 |
| 4032 | 95 | 0.91181 | 0.98592 |
| 4242 | 100 | 0.89382 | 0.98392 |
| 4452 | 105 | 0.91183 | 0.96252 |
| 4662 | 110 | 0.91888 | 0.96775 |
| 4872 | 115 | 0.93784 | 0.98983 |
| 5082 | 120 | 0.92007 | 0.98014 |
| 5292 | 125 | 0.91907 | 0.98417 |
| 5502 | 130 | 0.94006 | 0.9813 |
| 5712 | 135 | 0.94142 | 0.97966 |
| 5922 | 140 | 0.9223 | 0.98682 |
| 6132 | 145 | 0.9181 | 0.98882 |
| 6342 | 150 | 0.96489 | 0.96992 |
| 6552 | 155 | 0.93046 | 0.97602 |
| 6762 | 160 | 0.9289 | 0.99555 |
| 6972 | 165 | 0.92627 | 0.99144 |
| 7182 | 170 | 0.92583 | 0.99637 |
| 7392 | 175 | 0.93562 | 0.9925 |
| 7602 | 180 | 0.93073 | 0.97548 |
| 7812 | 185 | 0.92767 | 0.99319 |
| 8022 | 190 | 0.9194 | 0.9969 |
| 8232 | 195 | 0.92987 | 0.99223 |
| 8442 | 200 | 0.92369 | 0.98569 |

</details>
