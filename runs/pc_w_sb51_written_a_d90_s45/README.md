# pc_w_sb51_written_a_d90_s45

State: **completed**. Record made 2026-11-20 01:21:06 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_a_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | a_d90_s45.md |
| reply file sha256 | e9e7417baec415b1bdf94cb5852ab5dd15f66990958409f86015c52115cd3a09 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 539 / 539 / 57092820 |
| written on top of | random_init |
| largest written value | 3 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.14661 (after 42 steps) |
| best score | 0.6472 (after 2142 steps) |
| mean of the last 10 evaluations | 0.38028 |
| lowest of the last 10 evaluations | 0.16229 |
| last evaluation | 0.6472 (after 2142 steps) |
| score from training start positions, last evaluation | 0.61541 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.22102 / 0.0069505 |
| validation loss, first / lowest / last | 0.21119 / 0.0082809 / 0.0084385 |
| action error of the sampling diagnostic, last | 2153.1 |
| largest gradient norm | 8.125 |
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
| started | 2026-11-20 00:32:08 UTC |
| ended | 2026-11-20 00:50:59 UTC |
| wall-clock time (hours) | 0.31438 |
| of which training steps | 0.062211 |
| of which rollouts | 0.22886 |
| of which validation | 0.017206 |
| of which sampling diagnostic | 0.0060782 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.3402e-05 |
| steps per second while training | 9.5642 |
| seconds per rollout | 74.9 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_a_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 0.23032 0.22555 0.22865 0.22851 0.22753 0.23403 0.22571 0.22309 0.23258 0.22397 |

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
- [a_d90_s45.md](a_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.14661 | 0.16949 |
| 252 | 5 | 0.16229 | 0.34706 |
| 462 | 10 | 0.21098 | 0.19541 |
| 672 | 15 | 0.29689 | 0.28325 |
| 882 | 20 | 0.27001 | 0.3354 |
| 1092 | 25 | 0.31781 | 0.35763 |
| 1302 | 30 | 0.41087 | 0.35836 |
| 1512 | 35 | 0.42579 | 0.50574 |
| 1722 | 40 | 0.5085 | 0.60178 |
| 1932 | 45 | 0.55242 | 0.48885 |
| 2142 | 50 | 0.6472 | 0.61541 |

</details>
