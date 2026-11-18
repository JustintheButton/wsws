# pc_w_sb51_written_e_d90_s45

State: **completed**. Record made 2026-11-18 14:26:49 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb51_written_e_d90_s45

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 45 |
| starting weights | written |
| reply file with the written weights | e_d90_s45.md |
| reply file sha256 | ad5f6f716941398dee9a6a7421f3422c05a2cefb985aae9bf075bb60d60cbe83 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 1671 / 2722 / 3090753 |
| written on top of | random_init |
| largest written value | 72 |
| statements with errors | 0 |
| gradient steps done / planned | 2142 / 2142 |
| epochs done / planned | 51 / 51 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.19245 (after 42 steps) |
| best score | 0.91001 (after 1932 steps) |
| mean of the last 10 evaluations | 0.6517 |
| lowest of the last 10 evaluations | 0.25082 |
| last evaluation | 0.86729 (after 2142 steps) |
| score from training start positions, last evaluation | 0.95663 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.9 | 1932 steps (= epoch 46 of a 90-demonstration run) |
| evaluations | 11 |
| training loss, first epoch / last epoch | 0.033885 / 0.0042388 |
| validation loss, first / lowest / last | 0.030072 / 0.0072834 / 0.0074638 |
| action error of the sampling diagnostic, last | 1180 |
| largest gradient norm | 2.8432 |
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
| started | 2026-11-18 14:00:40 UTC |
| ended | 2026-11-18 14:19:55 UTC |
| wall-clock time (hours) | 0.32064 |
| of which training steps | 0.062673 |
| of which rollouts | 0.23373 |
| of which validation | 0.017563 |
| of which sampling diagnostic | 0.0066515 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 2.2715e-05 |
| steps per second while training | 9.4937 |
| seconds per rollout | 76.494 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb51_written_e_d90_s45 |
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
| first 10 training losses | 0.042357 0.035361 0.035784 0.032904 0.039308 0.047253 0.040484 0.033285 0.045789 0.032372 |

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
- [e_d90_s45.md](e_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.19245 | 0.29155 |
| 252 | 5 | 0.25082 | 0.30812 |
| 462 | 10 | 0.25418 | 0.34098 |
| 672 | 15 | 0.37955 | 0.68308 |
| 882 | 20 | 0.59317 | 0.63316 |
| 1092 | 25 | 0.73341 | 0.75516 |
| 1302 | 30 | 0.80066 | 0.84451 |
| 1512 | 35 | 0.85263 | 0.95965 |
| 1722 | 40 | 0.87526 | 0.8314 |
| 1932 | 45 | 0.91001 | 0.93579 |
| 2142 | 50 | 0.86729 | 0.95663 |

</details>
