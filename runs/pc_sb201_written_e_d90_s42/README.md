# pc_sb201_written_e_d90_s42

State: **completed**. Record made 2026-11-18 22:27:45 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb201_written_e_d90_s42

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 42 |
| starting weights | written |
| reply file with the written weights | e_demos_d90.md |
| reply file sha256 | bdee80caee44c7518427342af94545cf070facd2bce119278e4f60b422087905 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1972 / 3379 / 3562154 |
| written on top of | random_init |
| largest written value | 14686 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.31104 (after 42 steps) |
| best score | 0.90478 (after 7392 steps) |
| mean of the last 10 evaluations | 0.86531 |
| lowest of the last 10 evaluations | 0.83318 |
| last evaluation | 0.83318 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99222 |
| first reached 0.5 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| first reached 0.8 | 4662 steps (= epoch 111 of a 90-demonstration run) |
| first reached 0.9 | 7182 steps (= epoch 171 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.020874 / 0.0030173 |
| validation loss, first / lowest / last | 0.020785 / 0.0068849 / 0.0082315 |
| action error of the sampling diagnostic, last | 525.61 |
| largest gradient norm | 44.606 |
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
| started | 2026-11-18 20:13:38 UTC |
| ended | 2026-11-18 22:15:05 UTC |
| wall-clock time (hours) | 2.0241 |
| of which training steps | 0.3731 |
| of which rollouts | 1.5117 |
| of which validation | 0.10334 |
| of which sampling diagnostic | 0.03584 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 0.00010039 |
| steps per second while training | 6.2852 |
| seconds per rollout | 132.74 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb201_written_e_d90_s42 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 42 |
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
| first 10 training losses | 0.021825 0.018924 0.02534 0.023197 0.021767 0.015463 0.020146 0.022737 0.025387 0.019161 |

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
- [e_demos_d90.md](e_demos_d90.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.31104 | 0.34753 |
| 252 | 5 | 0.28644 | 0.30703 |
| 462 | 10 | 0.3173 | 0.3191 |
| 672 | 15 | 0.32995 | 0.4097 |
| 882 | 20 | 0.32819 | 0.39333 |
| 1092 | 25 | 0.31554 | 0.30766 |
| 1302 | 30 | 0.29824 | 0.41097 |
| 1512 | 35 | 0.25677 | 0.27495 |
| 1722 | 40 | 0.36133 | 0.30027 |
| 1932 | 45 | 0.32527 | 0.30214 |
| 2142 | 50 | 0.36883 | 0.36911 |
| 2352 | 55 | 0.47284 | 0.48327 |
| 2562 | 60 | 0.46664 | 0.59842 |
| 2772 | 65 | 0.41151 | 0.54662 |
| 2982 | 70 | 0.52654 | 0.6999 |
| 3192 | 75 | 0.63361 | 0.81566 |
| 3402 | 80 | 0.67239 | 0.81986 |
| 3612 | 85 | 0.71066 | 0.76045 |
| 3822 | 90 | 0.72742 | 0.89289 |
| 4032 | 95 | 0.6938 | 0.90092 |
| 4242 | 100 | 0.7241 | 0.74735 |
| 4452 | 105 | 0.78135 | 0.88645 |
| 4662 | 110 | 0.81501 | 0.88684 |
| 4872 | 115 | 0.84962 | 0.88561 |
| 5082 | 120 | 0.82992 | 0.73537 |
| 5292 | 125 | 0.86566 | 0.95466 |
| 5502 | 130 | 0.86051 | 0.89397 |
| 5712 | 135 | 0.86306 | 0.96912 |
| 5922 | 140 | 0.85924 | 0.8482 |
| 6132 | 145 | 0.85555 | 0.95743 |
| 6342 | 150 | 0.83446 | 0.95561 |
| 6552 | 155 | 0.83693 | 0.96875 |
| 6762 | 160 | 0.85008 | 0.99435 |
| 6972 | 165 | 0.89232 | 0.97421 |
| 7182 | 170 | 0.90373 | 0.98532 |
| 7392 | 175 | 0.90478 | 0.98595 |
| 7602 | 180 | 0.83531 | 0.95816 |
| 7812 | 185 | 0.89952 | 0.97265 |
| 8022 | 190 | 0.84237 | 0.75762 |
| 8232 | 195 | 0.85485 | 0.93722 |
| 8442 | 200 | 0.83318 | 0.99222 |

</details>
