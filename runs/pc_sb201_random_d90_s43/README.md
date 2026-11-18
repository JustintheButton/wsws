# pc_sb201_random_d90_s43

State: **completed**. Record made 2026-11-18 18:27:15 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_random_d90_s43

## What was run

|  |  |
|---|---|
| condition | random start (control) |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | the usual random initialisation |
| reply file with the written weights | none |
| reply file sha256 | none |
| sha256 taken from | none |
| statements read / numbers written / weights changed | none |
| written on top of | none |
| largest written value | none |
| statements with errors | none |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.114 (after 42 steps) |
| best score | 0.92866 (after 5922 steps) |
| mean of the last 10 evaluations | 0.87269 |
| lowest of the last 10 evaluations | 0.83599 |
| last evaluation | 0.87015 (after 8442 steps) |
| score from training start positions, last evaluation | 0.98674 |
| first reached 0.5 | 3612 steps (= epoch 86 of a 90-demonstration run) |
| first reached 0.8 | 4452 steps (= epoch 106 of a 90-demonstration run) |
| first reached 0.9 | 5922 steps (= epoch 141 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.93557 / 0.0047795 |
| validation loss, first / lowest / last | 0.89434 / 0.0088589 / 0.0092112 |
| action error of the sampling diagnostic, last | 1183 |
| largest gradient norm | 4.8907 |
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
| started | 2026-11-18 17:01:23 UTC |
| ended | 2026-11-18 18:16:21 UTC |
| wall-clock time (hours) | 1.2495 |
| of which training steps | 0.23811 |
| of which rollouts | 0.92307 |
| of which validation | 0.065088 |
| of which sampling diagnostic | 0.023125 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.2244e-05 |
| steps per second while training | 9.8482 |
| seconds per rollout | 81.05 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_random_d90_s43 |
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
| first 10 training losses | 0.99794 1.0052 1.0036 0.9953 0.99469 0.9889 0.9803 0.97929 0.97075 0.97348 |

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
- [timing.jsonl.gz](timing.jsonl.gz)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.114 | 0.13944 |
| 252 | 5 | 0.12013 | 0.20597 |
| 462 | 10 | 0.13474 | 0.18461 |
| 672 | 15 | 0.16968 | 0.2309 |
| 882 | 20 | 0.21974 | 0.40259 |
| 1092 | 25 | 0.27817 | 0.27733 |
| 1302 | 30 | 0.24422 | 0.30137 |
| 1512 | 35 | 0.26137 | 0.33812 |
| 1722 | 40 | 0.2516 | 0.29196 |
| 1932 | 45 | 0.21691 | 0.33431 |
| 2142 | 50 | 0.2825 | 0.35456 |
| 2352 | 55 | 0.28256 | 0.26517 |
| 2562 | 60 | 0.31063 | 0.37634 |
| 2772 | 65 | 0.36357 | 0.30253 |
| 2982 | 70 | 0.39678 | 0.44683 |
| 3192 | 75 | 0.37879 | 0.30063 |
| 3402 | 80 | 0.44789 | 0.53529 |
| 3612 | 85 | 0.51323 | 0.59976 |
| 3822 | 90 | 0.58708 | 0.61922 |
| 4032 | 95 | 0.66044 | 0.69146 |
| 4242 | 100 | 0.73187 | 0.75953 |
| 4452 | 105 | 0.80441 | 0.65437 |
| 4662 | 110 | 0.73523 | 0.84856 |
| 4872 | 115 | 0.80255 | 0.91468 |
| 5082 | 120 | 0.8288 | 0.82787 |
| 5292 | 125 | 0.84007 | 0.93356 |
| 5502 | 130 | 0.81399 | 0.82273 |
| 5712 | 135 | 0.86139 | 0.95177 |
| 5922 | 140 | 0.92866 | 0.93897 |
| 6132 | 145 | 0.85734 | 0.97543 |
| 6342 | 150 | 0.874 | 0.89141 |
| 6552 | 155 | 0.86882 | 0.82072 |
| 6762 | 160 | 0.87543 | 0.95952 |
| 6972 | 165 | 0.87918 | 0.83515 |
| 7182 | 170 | 0.88099 | 0.9406 |
| 7392 | 175 | 0.87049 | 0.95219 |
| 7602 | 180 | 0.86148 | 0.98508 |
| 7812 | 185 | 0.83599 | 0.95409 |
| 8022 | 190 | 0.92724 | 0.98659 |
| 8232 | 195 | 0.85718 | 0.96834 |
| 8442 | 200 | 0.87015 | 0.98674 |

</details>
