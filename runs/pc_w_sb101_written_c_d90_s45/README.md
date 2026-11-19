# pc_w_sb101_written_c_d90_s45

State: **completed**. Record made 2026-11-19 06:38:48 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_c_d90_s45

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1103 (after 42 steps) |
| best score | 0.901 (after 3822 steps) |
| mean of the last 10 evaluations | 0.87213 |
| lowest of the last 10 evaluations | 0.81235 |
| last evaluation | 0.88723 (after 4242 steps) |
| score from training start positions, last evaluation | 0.95448 |
| first reached 0.5 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.8 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| first reached 0.9 | 3822 steps (= epoch 91 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.038275 / 0.0038338 |
| validation loss, first / lowest / last | 0.033078 / 0.0071875 / 0.0077704 |
| action error of the sampling diagnostic, last | 1160.8 |
| largest gradient norm | 12.302 |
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
| started | 2026-11-19 05:13:19 UTC |
| ended | 2026-11-19 05:58:39 UTC |
| wall-clock time (hours) | 0.7553 |
| of which training steps | 0.14458 |
| of which rollouts | 0.55713 |
| of which validation | 0.039368 |
| of which sampling diagnostic | 0.014166 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.9824e-05 |
| steps per second while training | 8.1499 |
| seconds per rollout | 95.508 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_c_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 0.04386 0.042072 0.040267 0.038232 0.044254 0.050704 0.044811 0.03961 0.048732 0.040258 |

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
- [c_d90_s45.md](c_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1103 | 0.14377 |
| 252 | 5 | 0.22725 | 0.25251 |
| 462 | 10 | 0.25424 | 0.36372 |
| 672 | 15 | 0.26902 | 0.16971 |
| 882 | 20 | 0.36549 | 0.50967 |
| 1092 | 25 | 0.42036 | 0.44236 |
| 1302 | 30 | 0.5705 | 0.59149 |
| 1512 | 35 | 0.60159 | 0.91178 |
| 1722 | 40 | 0.74047 | 0.75971 |
| 1932 | 45 | 0.74823 | 0.90588 |
| 2142 | 50 | 0.79677 | 0.96594 |
| 2352 | 55 | 0.81235 | 0.89639 |
| 2562 | 60 | 0.88121 | 0.9559 |
| 2772 | 65 | 0.83432 | 0.90447 |
| 2982 | 70 | 0.88001 | 0.83518 |
| 3192 | 75 | 0.87133 | 0.94279 |
| 3402 | 80 | 0.89621 | 0.94817 |
| 3612 | 85 | 0.87467 | 0.98194 |
| 3822 | 90 | 0.901 | 0.94264 |
| 4032 | 95 | 0.88294 | 0.99325 |
| 4242 | 100 | 0.88723 | 0.95448 |

</details>
