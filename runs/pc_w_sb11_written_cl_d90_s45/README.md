# pc_w_sb11_written_cl_d90_s45

State: **completed**. Record made 2026-11-19 13:59:34 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb11_written_cl_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm C, loss only: writer could probe short training runs but saw only their loss curves, never a task score |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | cl_d90_s45.md |
| reply file sha256 | e3c9c4bbf12fb4389f3176c0c64b4e84e979ee86a1030481d197b5044b8260e2 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 650 / 1779 / 2525827 |
| written on top of | random_init |
| largest written value | 10000 |
| statements with errors | 0 |
| gradient steps done / planned | 462 / 462 |
| epochs done / planned | 11 / 11 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.17649 (after 42 steps) |
| best score | 0.34024 (after 462 steps) |
| mean of the last 10 evaluations | 0.26145 |
| lowest of the last 10 evaluations | 0.17649 |
| last evaluation | 0.34024 (after 462 steps) |
| score from training start positions, last evaluation | 0.34593 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 3 |
| training loss, first epoch / last epoch | 0.07632 / 0.013292 |
| validation loss, first / lowest / last | 0.053944 / 0.013919 / 0.013919 |
| action error of the sampling diagnostic, last | 3050.5 |
| largest gradient norm | 11.58 |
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
| started | 2026-11-19 13:17:13 UTC |
| ended | 2026-11-19 13:22:11 UTC |
| wall-clock time (hours) | 0.082675 |
| of which training steps | 0.012791 |
| of which rollouts | 0.064533 |
| of which validation | 0.0035802 |
| of which sampling diagnostic | 0.0017674 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.3868e-06 |
| steps per second while training | 10.033 |
| seconds per rollout | 77.439 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb11_written_cl_d90_s45 |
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
| first 10 training losses | 0.10644 0.10135 0.086929 0.097131 0.11425 0.11116 0.10079 0.088364 0.10824 0.081391 |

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
- [cl_d90_s45.md](cl_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.17649 | 0.25883 |
| 252 | 5 | 0.26762 | 0.16662 |
| 462 | 10 | 0.34024 | 0.34593 |

</details>
