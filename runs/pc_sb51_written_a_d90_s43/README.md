# pc_sb51_written_a_d90_s43

State: **completed**. Record made 2026-11-18 07:25:57 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb51_written_a_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm A: run records and probes |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | a_all.md |
| reply file sha256 | d0d6f951e603441e8772975a995370dc425f2d61e1bc81ef4e65a9d74adbca8a |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1725 / 1922 / 16700735 |
| written on top of | random_init |
| largest written value | 20000 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.17649 (after 42 steps) |
| best score | 0.89259 (after 1932 steps) |
| mean of the last 10 evaluations | 0.68306 |
| lowest of the last 10 evaluations | 0.19661 |
| last evaluation | 0.82479 (after 2142 steps) |
| score from training start positions, last evaluation | 0.99131 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.9 | not reached |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.056404 / 0.0041041 |
| validation loss, first / lowest / last | 0.052044 / 0.0078187 / 0.0080774 |
| action error of the sampling diagnostic, last | 1059.1 |
| largest gradient norm | 2.8987 |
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
| started | 2026-11-18 06:47:39 UTC |
| ended | 2026-11-18 07:07:15 UTC |
| wall-clock time (hours) | 0.32675 |
| of which training steps | 0.063203 |
| of which rollouts | 0.23996 |
| of which validation | 0.01735 |
| of which sampling diagnostic | 0.0062126 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.8242e-05 |
| steps per second while training | 9.4141 |
| seconds per rollout | 78.532 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb51_written_a_d90_s43 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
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
| first 10 training losses | 0.046206 0.051597 0.06071 0.056429 0.058465 0.060026 0.070149 0.066157 0.050314 0.060939 |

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
- [a_all.md](a_all.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.17649 | 0.17601 |
| 252 | 5 | 0.19661 | 0.3585 |
| 462 | 10 | 0.31955 | 0.3448 |
| 672 | 15 | 0.46955 | 0.56522 |
| 882 | 20 | 0.72511 | 0.70062 |
| 1092 | 25 | 0.81786 | 0.85168 |
| 1302 | 30 | 0.84474 | 0.88072 |
| 1512 | 35 | 0.87001 | 0.94089 |
| 1722 | 40 | 0.86983 | 0.97758 |
| 1932 | 45 | 0.89259 | 0.97328 |
| 2142 | 50 | 0.82479 | 0.99131 |

</details>
