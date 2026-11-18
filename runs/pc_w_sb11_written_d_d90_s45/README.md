# pc_w_sb11_written_d_d90_s45

State: **completed**. Record made 2026-11-18 10:26:17 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb11_written_d_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | d_d90_s45.md |
| reply file sha256 | 7e518e1bc410be10007728d7008a397b08143939aa2e9103e05ae0f1df442605 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 292 / 490 / 203072 |
| written on top of | random_init |
| largest written value | 4 |
| statements with errors | 0 |
| gradient steps done / planned | 462 / 462 |
| epochs done / planned | 11 / 11 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.11884 (after 42 steps) |
| best score | 0.32205 (after 462 steps) |
| mean of the last 10 evaluations | 0.22223 |
| lowest of the last 10 evaluations | 0.11884 |
| last evaluation | 0.32205 (after 462 steps) |
| score from training start positions, last evaluation | 0.33776 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 3 |
| training loss, first epoch / last epoch | 0.18758 / 0.017987 |
| validation loss, first / lowest / last | 0.11532 / 0.018631 / 0.018631 |
| action error of the sampling diagnostic, last | 4576.3 |
| largest gradient norm | 4.5925 |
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
| started | 2026-11-18 09:51:53 UTC |
| ended | 2026-11-18 10:00:35 UTC |
| wall-clock time (hours) | 0.14503 |
| of which training steps | 0.022113 |
| of which rollouts | 0.11329 |
| of which validation | 0.006086 |
| of which sampling diagnostic | 0.0035327 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.4091e-06 |
| steps per second while training | 5.8034 |
| seconds per rollout | 135.95 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb11_written_d_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 11 |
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
| lr warmup steps | 46 |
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
| validation passes (spacings that differ) | 11 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 45 |
| learning rate at the last step | 0 |
| log rows (one per step) | 462 |
| first 10 training losses | 0.23219 0.22643 0.21276 0.22395 0.22906 0.2298 0.20454 0.21194 0.22918 0.20599 |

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
- training.num_epochs=11
- training.rollout_every=5
- training.lr_warmup_steps=46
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
- [d_d90_s45.md](d_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.11884 | 0.14799 |
| 252 | 5 | 0.22579 | 0.31324 |
| 462 | 10 | 0.32205 | 0.33776 |

</details>
