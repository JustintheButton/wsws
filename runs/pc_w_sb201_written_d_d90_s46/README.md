# pc_w_sb201_written_d_d90_s46

State: **completed**. Record made 2026-11-19 03:38:24 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_d_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | d_d90_s46.md |
| reply file sha256 | b897ed1cb502e9d85c5304288a81e7108f478f987324e3629717804f27f08408 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 146 / 146 / 2503006 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11017 (after 42 steps) |
| best score | 0.92061 (after 6762 steps) |
| mean of the last 10 evaluations | 0.88136 |
| lowest of the last 10 evaluations | 0.86631 |
| last evaluation | 0.87645 (after 8442 steps) |
| score from training start positions, last evaluation | 0.87666 |
| first reached 0.5 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| first reached 0.8 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| first reached 0.9 | 5922 steps (= epoch 141 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.81579 / 0.0040879 |
| validation loss, first / lowest / last | 0.81029 / 0.0093284 / 0.01087 |
| action error of the sampling diagnostic, last | 843.96 |
| largest gradient norm | 3.2748 |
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
| started | 2026-11-19 00:56:00 UTC |
| ended | 2026-11-19 03:12:13 UTC |
| wall-clock time (hours) | 2.2705 |
| of which training steps | 0.40976 |
| of which rollouts | 1.7068 |
| of which validation | 0.11368 |
| of which sampling diagnostic | 0.040151 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010422 |
| steps per second while training | 5.7229 |
| seconds per rollout | 149.87 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_d_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.81891 0.81928 0.82399 0.82394 0.82014 0.81827 0.8233 0.81746 0.82047 0.80426 |

## Overrides on the command line

```
- training.seed=46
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
- [d_d90_s46.md](d_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11017 | 0.1432 |
| 252 | 5 | 0.10445 | 0.14538 |
| 462 | 10 | 0.10135 | 0.1035 |
| 672 | 15 | 0.15607 | 0.15401 |
| 882 | 20 | 0.21735 | 0.20765 |
| 1092 | 25 | 0.25075 | 0.25668 |
| 1302 | 30 | 0.2658 | 0.29137 |
| 1512 | 35 | 0.2692 | 0.29942 |
| 1722 | 40 | 0.33709 | 0.27434 |
| 1932 | 45 | 0.3804 | 0.29192 |
| 2142 | 50 | 0.35015 | 0.63495 |
| 2352 | 55 | 0.48364 | 0.53258 |
| 2562 | 60 | 0.56194 | 0.64824 |
| 2772 | 65 | 0.61258 | 0.66308 |
| 2982 | 70 | 0.70361 | 0.81262 |
| 3192 | 75 | 0.72979 | 0.83824 |
| 3402 | 80 | 0.75897 | 0.81171 |
| 3612 | 85 | 0.8096 | 0.88094 |
| 3822 | 90 | 0.78445 | 0.89738 |
| 4032 | 95 | 0.78735 | 0.87194 |
| 4242 | 100 | 0.8837 | 0.94309 |
| 4452 | 105 | 0.7871 | 0.90251 |
| 4662 | 110 | 0.85587 | 0.87399 |
| 4872 | 115 | 0.84248 | 0.91003 |
| 5082 | 120 | 0.89328 | 0.94275 |
| 5292 | 125 | 0.85302 | 0.87329 |
| 5502 | 130 | 0.86915 | 0.95589 |
| 5712 | 135 | 0.87724 | 0.96366 |
| 5922 | 140 | 0.90107 | 0.97509 |
| 6132 | 145 | 0.85999 | 0.94295 |
| 6342 | 150 | 0.86765 | 0.95189 |
| 6552 | 155 | 0.8833 | 0.82038 |
| 6762 | 160 | 0.92061 | 0.95623 |
| 6972 | 165 | 0.86746 | 0.88376 |
| 7182 | 170 | 0.90534 | 0.92406 |
| 7392 | 175 | 0.87427 | 0.98039 |
| 7602 | 180 | 0.8842 | 0.93843 |
| 7812 | 185 | 0.86638 | 0.95953 |
| 8022 | 190 | 0.86631 | 0.97982 |
| 8232 | 195 | 0.86932 | 0.98824 |
| 8442 | 200 | 0.87645 | 0.87666 |

</details>
