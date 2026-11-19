# pc_w_sb101_written_e_d90_s45

State: **completed**. Record made 2026-11-19 18:10:08 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb101_written_e_d90_s45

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
| gradient steps done / planned | 4242 / 4242 |
| epochs done / planned | 101 / 101 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.2076 (after 42 steps) |
| best score | 0.92543 (after 2982 steps) |
| mean of the last 10 evaluations | 0.89932 |
| lowest of the last 10 evaluations | 0.88275 |
| last evaluation | 0.89305 (after 4242 steps) |
| score from training start positions, last evaluation | 0.9933 |
| first reached 0.5 | 882 steps (= epoch 21 of a 90-demonstration run) |
| first reached 0.8 | 1512 steps (= epoch 36 of a 90-demonstration run) |
| first reached 0.9 | 2982 steps (= epoch 71 of a 90-demonstration run) |
| evaluations | 21 |
| training loss, first epoch / last epoch | 0.034512 / 0.0027994 |
| validation loss, first / lowest / last | 0.031084 / 0.0077274 / 0.010393 |
| action error of the sampling diagnostic, last | 469.08 |
| largest gradient norm | 3.3754 |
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
| started | 2026-11-19 16:45:59 UTC |
| ended | 2026-11-19 17:24:17 UTC |
| wall-clock time (hours) | 0.63826 |
| of which training steps | 0.14031 |
| of which rollouts | 0.4447 |
| of which validation | 0.039366 |
| of which sampling diagnostic | 0.013848 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 4.7287e-05 |
| steps per second while training | 8.3983 |
| seconds per rollout | 76.234 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb101_written_e_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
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
| first 10 training losses | 0.042357 0.035361 0.035826 0.03302 0.039413 0.047291 0.040412 0.033205 0.046112 0.032489 |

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
- [e_d90_s45.md](e_d90_s45.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.2076 | 0.37743 |
| 252 | 5 | 0.28988 | 0.22288 |
| 462 | 10 | 0.24592 | 0.3178 |
| 672 | 15 | 0.34288 | 0.5511 |
| 882 | 20 | 0.57298 | 0.56125 |
| 1092 | 25 | 0.69392 | 0.68476 |
| 1302 | 30 | 0.78429 | 0.8397 |
| 1512 | 35 | 0.8061 | 0.93259 |
| 1722 | 40 | 0.87835 | 0.93802 |
| 1932 | 45 | 0.84586 | 0.95875 |
| 2142 | 50 | 0.89725 | 0.97676 |
| 2352 | 55 | 0.88275 | 0.98084 |
| 2562 | 60 | 0.89001 | 0.98817 |
| 2772 | 65 | 0.8953 | 0.92702 |
| 2982 | 70 | 0.92543 | 0.95669 |
| 3192 | 75 | 0.90883 | 0.99897 |
| 3402 | 80 | 0.91098 | 0.97841 |
| 3612 | 85 | 0.89662 | 0.98291 |
| 3822 | 90 | 0.89378 | 0.99887 |
| 4032 | 95 | 0.89645 | 0.97788 |
| 4242 | 100 | 0.89305 | 0.9933 |

</details>
