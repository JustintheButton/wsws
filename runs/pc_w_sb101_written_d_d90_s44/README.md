# pc_w_sb101_written_d_d90_s44

State: **completed**. Record made 2026-11-18 23:37:53 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_d_d90_s44

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 44 |
| starting weights | written |
| reply file with the written weights | d_d90_s44.md |
| reply file sha256 | 4f5355f5baf1805233e5f4c565d6c84760f4990035b3c058b9c8f94786b584d8 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 308 / 484 / 201748 |
| written on top of | random_init |
| largest written value | 1 |
| statements with errors | 0 |
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1136 (after 42 steps) |
| best score | 0.93111 (after 3192 steps) |
| mean of the last 10 evaluations | 0.89719 |
| lowest of the last 10 evaluations | 0.81159 |
| last evaluation | 0.8983 (after 4242 steps) |
| score from training start positions, last evaluation | 0.96084 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.16978 / 0.0045666 |
| validation loss, first / lowest / last | 0.16116 / 0.0089901 / 0.0096552 |
| action error of the sampling diagnostic, last | 938.08 |
| largest gradient norm | 1.5611 |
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
| started | 2026-11-18 22:15:17 UTC |
| ended | 2026-11-18 23:17:41 UTC |
| wall-clock time (hours) | 1.0401 |
| of which training steps | 0.20853 |
| of which rollouts | 0.75422 |
| of which validation | 0.057436 |
| of which sampling diagnostic | 0.019869 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.8949e-05 |
| steps per second while training | 5.6507 |
| seconds per rollout | 129.29 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_d_d90_s44 |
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
| first 10 training losses | 0.18538 0.18413 0.17505 0.18168 0.18546 0.1827 0.16517 0.17121 0.17324 0.17239 |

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
- [d_d90_s44.md](d_d90_s44.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1136 | 0.11091 |
| 252 | 5 | 0.13124 | 0.12325 |
| 462 | 10 | 0.22344 | 0.27074 |
| 672 | 15 | 0.24347 | 0.22748 |
| 882 | 20 | 0.28112 | 0.2186 |
| 1092 | 25 | 0.28283 | 0.36888 |
| 1302 | 30 | 0.40423 | 0.39028 |
| 1512 | 35 | 0.57592 | 0.64393 |
| 1722 | 40 | 0.70854 | 0.77019 |
| 1932 | 45 | 0.78537 | 0.5118 |
| 2142 | 50 | 0.86778 | 0.9551 |
| 2352 | 55 | 0.81159 | 0.93331 |
| 2562 | 60 | 0.87494 | 0.93406 |
| 2772 | 65 | 0.89758 | 0.9755 |
| 2982 | 70 | 0.9161 | 0.8243 |
| 3192 | 75 | 0.93111 | 0.96971 |
| 3402 | 80 | 0.91914 | 0.93388 |
| 3612 | 85 | 0.91635 | 0.98097 |
| 3822 | 90 | 0.90459 | 0.97742 |
| 4032 | 95 | 0.90225 | 0.99421 |
| 4242 | 100 | 0.8983 | 0.96084 |

</details>
