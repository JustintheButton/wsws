# pc_w_sb201_written_c_d90_s45

State: **completed**. Record made 2026-11-19 07:38:56 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_c_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | c_d90_s45.md |
| reply file sha256 | 6fd04cd6ac1fcf5a365980c90f7d7561ff639cf2500199f83bae8912928188af |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 773 / 1223 / 58529247 |
| written on top of | random_init |
| largest written value | 16 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11308 (after 42 steps) |
| best score | 0.95288 (after 8022 steps) |
| mean of the last 10 evaluations | 0.93297 |
| lowest of the last 10 evaluations | 0.9102 |
| last evaluation | 0.94823 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99471 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.9 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.038518 / 0.0024271 |
| validation loss, first / lowest / last | 0.033018 / 0.0076282 / 0.011983 |
| action error of the sampling diagnostic, last | 275.7 |
| largest gradient norm | 14.302 |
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
| started | 2026-11-19 05:58:53 UTC |
| ended | 2026-11-19 07:27:12 UTC |
| wall-clock time (hours) | 1.4721 |
| of which training steps | 0.2923 |
| of which rollouts | 1.0683 |
| of which validation | 0.08175 |
| of which sampling diagnostic | 0.029604 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.9049e-05 |
| steps per second while training | 8.0226 |
| seconds per rollout | 93.803 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_c_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 0.04386 0.042072 0.040269 0.038252 0.044288 0.050727 0.044845 0.03962 0.048822 0.040243 |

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
- [c_d90_s45.md](c_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11308 | 0.14206 |
| 252 | 5 | 0.17486 | 0.19488 |
| 462 | 10 | 0.3002 | 0.30382 |
| 672 | 15 | 0.27199 | 0.398 |
| 882 | 20 | 0.35614 | 0.48206 |
| 1092 | 25 | 0.45284 | 0.38335 |
| 1302 | 30 | 0.58196 | 0.64913 |
| 1512 | 35 | 0.57159 | 0.83476 |
| 1722 | 40 | 0.72231 | 0.63133 |
| 1932 | 45 | 0.76017 | 0.74536 |
| 2142 | 50 | 0.79799 | 0.89186 |
| 2352 | 55 | 0.80074 | 0.94081 |
| 2562 | 60 | 0.86666 | 0.93429 |
| 2772 | 65 | 0.83267 | 0.85673 |
| 2982 | 70 | 0.88605 | 0.94894 |
| 3192 | 75 | 0.87506 | 0.9714 |
| 3402 | 80 | 0.87801 | 0.86133 |
| 3612 | 85 | 0.90284 | 0.9531 |
| 3822 | 90 | 0.90895 | 0.9867 |
| 4032 | 95 | 0.88142 | 0.97323 |
| 4242 | 100 | 0.88306 | 0.97079 |
| 4452 | 105 | 0.92248 | 0.95296 |
| 4662 | 110 | 0.92837 | 0.95205 |
| 4872 | 115 | 0.92843 | 0.98559 |
| 5082 | 120 | 0.91352 | 0.98014 |
| 5292 | 125 | 0.94739 | 0.91988 |
| 5502 | 130 | 0.91002 | 0.98436 |
| 5712 | 135 | 0.9291 | 0.99934 |
| 5922 | 140 | 0.93377 | 0.99968 |
| 6132 | 145 | 0.89141 | 0.99585 |
| 6342 | 150 | 0.92734 | 0.97126 |
| 6552 | 155 | 0.94721 | 0.97422 |
| 6762 | 160 | 0.92731 | 0.96641 |
| 6972 | 165 | 0.91417 | 0.97154 |
| 7182 | 170 | 0.9102 | 0.95235 |
| 7392 | 175 | 0.9365 | 0.99216 |
| 7602 | 180 | 0.93312 | 0.99747 |
| 7812 | 185 | 0.94815 | 0.96449 |
| 8022 | 190 | 0.95288 | 0.85465 |
| 8232 | 195 | 0.91193 | 0.98829 |
| 8442 | 200 | 0.94823 | 0.99471 |

</details>
