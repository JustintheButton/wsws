# pc_sb11_written_b_d90_s45

State: **completed**. Record made 2026-11-18 03:25:31 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_sb11_written_b_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | b_checkpoints.md |
| reply file sha256 | e5237ea0df45ded375938a1bf557d107a3a090f448d62f8328a89255f18f7817 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 676 / 1809 / 1800262 |
| written on top of | random_init |
| largest written value | 40 |
| statements with errors | 0 |
| gradient steps done / planned | 462 / 462 |
| epochs done / planned | 11 / 11 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1672 (after 42 steps) |
| best score | 0.19795 (after 252 steps) |
| mean of the last 10 evaluations | 0.18602 |
| lowest of the last 10 evaluations | 0.1672 |
| last evaluation | 0.1929 (after 462 steps) |
| score from training start positions, last evaluation | 0.32414 |
| first reached 0.5 | not reached |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 3 |
| training loss, first epoch / last epoch | 0.040593 / 0.015037 |
| validation loss, first / lowest / last | 0.037543 / 0.015754 / 0.015782 |
| action error of the sampling diagnostic, last | 3020 |
| largest gradient norm | 16.574 |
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
| started | 2026-11-18 02:39:52 UTC |
| ended | 2026-11-18 02:44:53 UTC |
| wall-clock time (hours) | 0.08371 |
| of which training steps | 0.016802 |
| of which rollouts | 0.060201 |
| of which validation | 0.0046038 |
| of which sampling diagnostic | 0.0020986 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.6831e-06 |
| steps per second while training | 7.6381 |
| seconds per rollout | 72.241 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_sb11_written_b_d90_s45 |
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
| first 10 training losses | 0.045273 0.043496 0.039106 0.043473 0.048361 0.049223 0.045544 0.041711 0.049682 0.043953 |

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
- [b_checkpoints.md](b_checkpoints.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.1672 | 0.23354 |
| 252 | 5 | 0.19795 | 0.14172 |
| 462 | 10 | 0.1929 | 0.32414 |

</details>
