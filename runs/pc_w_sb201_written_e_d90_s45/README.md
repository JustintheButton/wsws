# pc_w_sb201_written_e_d90_s45

State: **completed**. Record made 2026-11-19 19:10:16 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_e_d90_s45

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
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.18682 (after 42 steps) |
| best score | 0.93535 (after 2982 steps) |
| mean of the last 10 evaluations | 0.88758 |
| lowest of the last 10 evaluations | 0.86107 |
| last evaluation | 0.88191 (after 8442 steps) |
| score from training start positions, last evaluation | 0.99443 |
| first reached 0.5 | 1092 steps (= epoch 26 of a 90-demonstration run) |
| first reached 0.8 | 1302 steps (= epoch 31 of a 90-demonstration run) |
| first reached 0.9 | 2352 steps (= epoch 56 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.034631 / 0.0017704 |
| validation loss, first / lowest / last | 0.031448 / 0.0080779 / 0.019923 |
| action error of the sampling diagnostic, last | 276.67 |
| largest gradient norm | 2.6699 |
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
| started | 2026-11-19 17:31:33 UTC |
| ended | 2026-11-19 18:46:51 UTC |
| wall-clock time (hours) | 1.2549 |
| of which training steps | 0.27553 |
| of which rollouts | 0.88121 |
| of which validation | 0.074668 |
| of which sampling diagnostic | 0.023376 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.3671e-05 |
| steps per second while training | 8.5109 |
| seconds per rollout | 77.374 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_e_d90_s45 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 45 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 201 |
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
| lr warmup steps | 500 |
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
| validation passes (spacings that differ) | 201 / 0 |
| evaluation every | 210 steps (5 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 8442 |
| first 10 training losses | 0.042357 0.035361 0.035835 0.033041 0.039446 0.047324 0.040415 0.033184 0.046099 0.032503 |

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
- training.num_epochs=201
- training.rollout_every=5
- training.lr_warmup_steps=500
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
| 42 | 0 | 0.18682 | 0.39541 |
| 252 | 5 | 0.29225 | 0.15709 |
| 462 | 10 | 0.27126 | 0.31895 |
| 672 | 15 | 0.32955 | 0.39958 |
| 882 | 20 | 0.48595 | 0.42739 |
| 1092 | 25 | 0.6722 | 0.76484 |
| 1302 | 30 | 0.80065 | 0.75312 |
| 1512 | 35 | 0.78367 | 0.94106 |
| 1722 | 40 | 0.859 | 0.94291 |
| 1932 | 45 | 0.89991 | 0.85753 |
| 2142 | 50 | 0.85784 | 0.96849 |
| 2352 | 55 | 0.90936 | 0.94572 |
| 2562 | 60 | 0.90746 | 0.95106 |
| 2772 | 65 | 0.91847 | 0.98813 |
| 2982 | 70 | 0.93535 | 0.97765 |
| 3192 | 75 | 0.89962 | 0.99725 |
| 3402 | 80 | 0.91304 | 0.98531 |
| 3612 | 85 | 0.88498 | 0.9766 |
| 3822 | 90 | 0.88461 | 0.98384 |
| 4032 | 95 | 0.8868 | 0.99499 |
| 4242 | 100 | 0.88224 | 1 |
| 4452 | 105 | 0.88807 | 0.91811 |
| 4662 | 110 | 0.91822 | 0.97966 |
| 4872 | 115 | 0.9049 | 0.98809 |
| 5082 | 120 | 0.91073 | 0.96664 |
| 5292 | 125 | 0.91225 | 0.99871 |
| 5502 | 130 | 0.8974 | 0.99432 |
| 5712 | 135 | 0.89914 | 0.99138 |
| 5922 | 140 | 0.89071 | 0.99646 |
| 6132 | 145 | 0.91342 | 0.98857 |
| 6342 | 150 | 0.90231 | 0.99634 |
| 6552 | 155 | 0.91179 | 1 |
| 6762 | 160 | 0.92924 | 0.98141 |
| 6972 | 165 | 0.86647 | 0.97681 |
| 7182 | 170 | 0.87041 | 1 |
| 7392 | 175 | 0.86107 | 1 |
| 7602 | 180 | 0.91571 | 0.99939 |
| 7812 | 185 | 0.90462 | 0.99917 |
| 8022 | 190 | 0.86196 | 0.99555 |
| 8232 | 195 | 0.87266 | 0.89105 |
| 8442 | 200 | 0.88191 | 0.99443 |

</details>
