# pc_w_sb201_written_cl_d90_s46

State: **completed**. Record made 2026-11-20 06:21:51 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_cl_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | cl_d90_s46.md |
| reply file sha256 | b8e87fbbe55b33285cfeb11d7a3f7b8202a8078edaebaa4632b8c97274d488b4 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 682 / 688 / 1678754 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.12101 (after 42 steps) |
| best score | 0.94341 (after 6342 steps) |
| mean of the last 10 evaluations | 0.90069 |
| lowest of the last 10 evaluations | 0.85915 |
| last evaluation | 0.8946 (after 8442 steps) |
| score from training start positions, last evaluation | 0.983 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | 2562 steps (= epoch 61 of a 90-demonstration run) |
| first reached 0.9 | 3192 steps (= epoch 76 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.06882 / 0.0024036 |
| validation loss, first / lowest / last | 0.064632 / 0.0078139 / 0.012618 |
| action error of the sampling diagnostic, last | 260.16 |
| largest gradient norm | 7.0239 |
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
| started | 2026-11-20 03:48:54 UTC |
| ended | 2026-11-20 05:35:15 UTC |
| wall-clock time (hours) | 1.7725 |
| of which training steps | 0.33525 |
| of which rollouts | 1.3067 |
| of which validation | 0.094518 |
| of which sampling diagnostic | 0.035946 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.7725e-05 |
| steps per second while training | 6.9948 |
| seconds per rollout | 114.73 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_cl_d90_s46 |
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
| first 10 training losses | 0.056308 0.078427 0.065133 0.059458 0.078722 0.076655 0.068603 0.062099 0.080391 0.074427 |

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
- [cl_d90_s46.md](cl_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.12101 | 0.19204 |
| 252 | 5 | 0.16772 | 0.28397 |
| 462 | 10 | 0.22801 | 0.28744 |
| 672 | 15 | 0.28845 | 0.40473 |
| 882 | 20 | 0.24293 | 0.28162 |
| 1092 | 25 | 0.2844 | 0.4285 |
| 1302 | 30 | 0.32394 | 0.28677 |
| 1512 | 35 | 0.36469 | 0.3601 |
| 1722 | 40 | 0.52215 | 0.66763 |
| 1932 | 45 | 0.6348 | 0.76139 |
| 2142 | 50 | 0.71468 | 0.83105 |
| 2352 | 55 | 0.77736 | 0.8813 |
| 2562 | 60 | 0.82923 | 0.9119 |
| 2772 | 65 | 0.77149 | 0.86932 |
| 2982 | 70 | 0.84128 | 0.83447 |
| 3192 | 75 | 0.90038 | 0.89365 |
| 3402 | 80 | 0.872 | 0.89164 |
| 3612 | 85 | 0.861 | 0.9596 |
| 3822 | 90 | 0.86062 | 0.97065 |
| 4032 | 95 | 0.9416 | 0.97995 |
| 4242 | 100 | 0.93389 | 0.9529 |
| 4452 | 105 | 0.8934 | 0.95937 |
| 4662 | 110 | 0.88889 | 0.97022 |
| 4872 | 115 | 0.89687 | 0.88582 |
| 5082 | 120 | 0.92549 | 0.93604 |
| 5292 | 125 | 0.88997 | 0.95315 |
| 5502 | 130 | 0.90524 | 0.90153 |
| 5712 | 135 | 0.8757 | 0.99989 |
| 5922 | 140 | 0.91372 | 0.98337 |
| 6132 | 145 | 0.90787 | 0.99849 |
| 6342 | 150 | 0.94341 | 0.99115 |
| 6552 | 155 | 0.90893 | 0.96588 |
| 6762 | 160 | 0.90822 | 0.99552 |
| 6972 | 165 | 0.93324 | 0.9813 |
| 7182 | 170 | 0.90885 | 0.99301 |
| 7392 | 175 | 0.85915 | 0.92179 |
| 7602 | 180 | 0.8815 | 0.91836 |
| 7812 | 185 | 0.91208 | 0.98511 |
| 8022 | 190 | 0.89595 | 0.99757 |
| 8232 | 195 | 0.90434 | 0.98961 |
| 8442 | 200 | 0.8946 | 0.983 |

</details>
