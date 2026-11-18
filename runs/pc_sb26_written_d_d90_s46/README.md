# pc_sb26_written_d_d90_s46

State: **completed**. Record made 2026-11-18 05:25:44 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb26_written_d_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | d_oneshot.md |
| reply file sha256 | a408f3ca90252a1574d5545b4a105c932a1d3227bc99ca8d67c7690378af2cef |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 324 / 324 / 181268 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 1092 / 1092 |
| epochs done / planned | 26 / 26 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.097127 (after 42 steps) |
| best score | 0.42482 (after 882 steps) |
| mean of the last 10 evaluations | 0.26881 |
| lowest of the last 10 evaluations | 0.097127 |
| last evaluation | 0.30198 (after 1092 steps) |
| score from training start positions, last evaluation | 0.39089 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 6 |
| training loss, first epoch / last epoch | 0.20886 / 0.012818 |
| validation loss, first / lowest / last | 0.15118 / 0.013375 / 0.013504 |
| action error of the sampling diagnostic, last | 3801.1 |
| largest gradient norm | 6.1253 |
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
| started | 2026-11-18 04:17:58 UTC |
| ended | 2026-11-18 04:29:39 UTC |
| wall-clock time (hours) | 0.19477 |
| of which training steps | 0.032228 |
| of which rollouts | 0.14898 |
| of which validation | 0.0092969 |
| of which sampling diagnostic | 0.0042499 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 1.2672e-05 |
| steps per second while training | 9.4122 |
| seconds per rollout | 89.389 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb26_written_d_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 26 |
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
| lr warmup steps | 109 |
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
| validation passes (spacings that differ) | 26 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 108 |
| learning rate at the last step | 0 |
| log rows (one per step) | 1092 |
| first 10 training losses | 0.2383 0.23513 0.25793 0.20591 0.24658 0.24749 0.23665 0.23288 0.23439 0.23363 |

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
- training.num_epochs=26
- training.rollout_every=5
- training.lr_warmup_steps=109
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
- [d_oneshot.md](d_oneshot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.097127 | 0.14374 |
| 252 | 5 | 0.16729 | 0.1782 |
| 462 | 10 | 0.27927 | 0.26654 |
| 672 | 15 | 0.34238 | 0.34697 |
| 882 | 20 | 0.42482 | 0.38831 |
| 1092 | 25 | 0.30198 | 0.39089 |

</details>
