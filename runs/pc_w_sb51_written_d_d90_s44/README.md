# pc_w_sb51_written_d_d90_s44

State: **completed**. Record made 2026-11-18 11:26:24 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_d_d90_s44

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
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11408 (after 42 steps) |
| best score | 0.80922 (after 2142 steps) |
| mean of the last 10 evaluations | 0.44821 |
| lowest of the last 10 evaluations | 0.14263 |
| last evaluation | 0.80922 (after 2142 steps) |
| score from training start positions, last evaluation | 0.89617 |
| first reached 0.5 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.8 | 2142 steps (= epoch 51 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.1657 / 0.0069904 |
| validation loss, first / lowest / last | 0.14918 / 0.0089097 / 0.0091374 |
| action error of the sampling diagnostic, last | 1750.9 |
| largest gradient norm | 1.6956 |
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
| started | 2026-11-18 10:33:56 UTC |
| ended | 2026-11-18 11:10:29 UTC |
| wall-clock time (hours) | 0.60911 |
| of which training steps | 0.10158 |
| of which rollouts | 0.46866 |
| of which validation | 0.028167 |
| of which sampling diagnostic | 0.010673 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.4205e-05 |
| steps per second while training | 5.8572 |
| seconds per rollout | 153.38 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_d_d90_s44 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 44 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 51 |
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
| lr warmup steps | 214 |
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
| validation passes (spacings that differ) | 51 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 213 |
| learning rate at the last step | 0 |
| log rows (one per step) | 2142 |
| first 10 training losses | 0.18538 0.18413 0.17498 0.18152 0.18512 0.18215 0.16457 0.17027 0.17178 0.17085 |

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
- training.num_epochs=51
- training.rollout_every=5
- training.lr_warmup_steps=214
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
| 42 | 0 | 0.11408 | 0.09839 |
| 252 | 5 | 0.14263 | 0.094987 |
| 462 | 10 | 0.27917 | 0.25795 |
| 672 | 15 | 0.29663 | 0.36668 |
| 882 | 20 | 0.28276 | 0.28891 |
| 1092 | 25 | 0.30822 | 0.39073 |
| 1302 | 30 | 0.40182 | 0.3215 |
| 1512 | 35 | 0.59751 | 0.69659 |
| 1722 | 40 | 0.66699 | 0.69296 |
| 1932 | 45 | 0.69719 | 0.67654 |
| 2142 | 50 | 0.80922 | 0.89617 |

</details>
