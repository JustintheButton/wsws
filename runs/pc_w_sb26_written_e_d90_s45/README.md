# pc_w_sb26_written_e_d90_s45

State: **completed**. Record made 2026-11-18 14:26:49 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb26_written_e_d90_s45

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
| gradient steps done / planned | 1092 / 1092 |
| epochs done / planned | 26 / 26 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.16849 (after 42 steps) |
| best score | 0.61597 (after 1092 steps) |
| mean of the last 10 evaluations | 0.35861 |
| lowest of the last 10 evaluations | 0.16849 |
| last evaluation | 0.61597 (after 1092 steps) |
| score from training start positions, last evaluation | 0.80732 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 6 |
| training loss, first epoch / last epoch | 0.03325 / 0.0060923 |
| validation loss, first / lowest / last | 0.028448 / 0.0074192 / 0.0077124 |
| action error of the sampling diagnostic, last | 1801 |
| largest gradient norm | 2.7113 |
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
| started | 2026-11-18 13:33:09 UTC |
| ended | 2026-11-18 13:51:12 UTC |
| wall-clock time (hours) | 0.30068 |
| of which training steps | 0.051848 |
| of which rollouts | 0.22882 |
| of which validation | 0.014337 |
| of which sampling diagnostic | 0.0056605 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 1.176e-05 |
| steps per second while training | 5.8505 |
| seconds per rollout | 137.29 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb26_written_e_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 0.042357 0.035361 0.035725 0.032799 0.039424 0.047389 0.040475 0.033014 0.045501 0.03281 |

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
- [e_d90_s45.md](e_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.16849 | 0.23935 |
| 252 | 5 | 0.25555 | 0.2359 |
| 462 | 10 | 0.21481 | 0.33838 |
| 672 | 15 | 0.36742 | 0.40418 |
| 882 | 20 | 0.52945 | 0.62581 |
| 1092 | 25 | 0.61597 | 0.80732 |

</details>
