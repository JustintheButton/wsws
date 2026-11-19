# pc_w_sb101_written_b_d90_s43

State: **completed**. Record made 2026-11-19 14:59:41 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_b_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | b_d90_s43.md |
| reply file sha256 | e0324f82f4321d5b6669213c25129eaa93d51c56ef348bbb55742838800cfc2b |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 908 / 996 / 5693245 |
| written on top of | random_init |
| largest written value | 414.78 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.13464 (after 42 steps) |
| best score | 0.9058 (after 2982 steps) |
| mean of the last 10 evaluations | 0.88171 |
| lowest of the last 10 evaluations | 0.85629 |
| last evaluation | 0.85629 (after 4242 steps) |
| score from training start positions, last evaluation | 0.95102 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.087252 / 0.0031902 |
| validation loss, first / lowest / last | 0.082072 / 0.0080068 / 0.010175 |
| action error of the sampling diagnostic, last | 552.35 |
| largest gradient norm | 1.9928 |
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
| started | 2026-11-19 13:33:44 UTC |
| ended | 2026-11-19 14:12:17 UTC |
| wall-clock time (hours) | 0.64225 |
| of which training steps | 0.11616 |
| of which rollouts | 0.48189 |
| of which validation | 0.03221 |
| of which sampling diagnostic | 0.011945 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.6071e-05 |
| steps per second while training | 10.144 |
| seconds per rollout | 82.61 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_b_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.069579 0.075987 0.094903 0.081706 0.089226 0.095526 0.10606 0.10862 0.074819 0.091645 |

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
- [b_d90_s43.md](b_d90_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.13464 | 0.11917 |
| 252 | 5 | 0.26545 | 0.46194 |
| 462 | 10 | 0.29247 | 0.44662 |
| 672 | 15 | 0.32828 | 0.37125 |
| 882 | 20 | 0.42693 | 0.42115 |
| 1092 | 25 | 0.41677 | 0.44442 |
| 1302 | 30 | 0.50656 | 0.57649 |
| 1512 | 35 | 0.72932 | 0.62628 |
| 1722 | 40 | 0.77963 | 0.79584 |
| 1932 | 45 | 0.80057 | 0.83091 |
| 2142 | 50 | 0.85663 | 0.95847 |
| 2352 | 55 | 0.88354 | 0.8098 |
| 2562 | 60 | 0.86738 | 0.99814 |
| 2772 | 65 | 0.88352 | 0.90521 |
| 2982 | 70 | 0.9058 | 0.92934 |
| 3192 | 75 | 0.90019 | 0.9693 |
| 3402 | 80 | 0.90137 | 0.84054 |
| 3612 | 85 | 0.86226 | 0.98348 |
| 3822 | 90 | 0.87441 | 0.90885 |
| 4032 | 95 | 0.88235 | 0.83397 |
| 4242 | 100 | 0.85629 | 0.95102 |

</details>
