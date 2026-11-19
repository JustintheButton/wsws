# pc_w_sb201_written_e_d90_s46

State: **completed**. Record made 2026-11-19 20:10:24 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/pc_w_sb201_written_e_d90_s46

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 90 |
| training seed | 46 |
| starting weights | written |
| reply file with the written weights | e_d90_s46.md |
| reply file sha256 | 614a2bf284213c49eb52e2f07865385253328a6ce1516b5be3e82b950100eeea |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 3242 / 3587 / 17569309 |
| written on top of | random_init |
| largest written value | 2145.1 |
| statements with errors | 0 |
| gradient steps done / planned | 8442 / 8442 |
| epochs done / planned | 201 / 201 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.29858 (after 42 steps) |
| best score | 0.92047 (after 5502 steps) |
| mean of the last 10 evaluations | 0.89933 |
| lowest of the last 10 evaluations | 0.87371 |
| last evaluation | 0.91934 (after 8442 steps) |
| score from training start positions, last evaluation | 0.82606 |
| first reached 0.5 | 1722 steps (= epoch 41 of a 90-demonstration run) |
| first reached 0.8 | 3402 steps (= epoch 81 of a 90-demonstration run) |
| first reached 0.9 | 5502 steps (= epoch 131 of a 90-demonstration run) |
| evaluations | 41 |
| training loss, first epoch / last epoch | 0.020018 / 0.002783 |
| validation loss, first / lowest / last | 0.020004 / 0.006559 / 0.0077662 |
| action error of the sampling diagnostic, last | 625.31 |
| largest gradient norm | 2.1054 |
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
| started | 2026-11-19 18:31:08 UTC |
| ended | 2026-11-19 19:45:41 UTC |
| wall-clock time (hours) | 1.2426 |
| of which training steps | 0.26157 |
| of which rollouts | 0.87949 |
| of which validation | 0.0736 |
| of which sampling diagnostic | 0.027804 |
| of which checkpoints | 0 |
| in no phase (start-up, pauses, restarts) | 9.1585e-05 |
| steps per second while training | 8.9652 |
| seconds per rollout | 77.223 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /home/justin/wsw_dp/runs/pc_w_sb201_written_e_d90_s46 |
| final checkpoint on that machine | none kept, by design (checkpoint.save_last_ckpt=False): the run is reproducible in minutes |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 46 |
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
| first 10 training losses | 0.015851 0.021323 0.020061 0.018487 0.01976 0.021318 0.02108 0.017131 0.02028 0.022397 |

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
- [e_d90_s46.md](e_d90_s46.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.29858 | 0.43636 |
| 252 | 5 | 0.26934 | 0.47606 |
| 462 | 10 | 0.31601 | 0.389 |
| 672 | 15 | 0.32439 | 0.53967 |
| 882 | 20 | 0.27012 | 0.46936 |
| 1092 | 25 | 0.35587 | 0.38005 |
| 1302 | 30 | 0.38001 | 0.56371 |
| 1512 | 35 | 0.40867 | 0.51295 |
| 1722 | 40 | 0.51151 | 0.55116 |
| 1932 | 45 | 0.53634 | 0.4658 |
| 2142 | 50 | 0.53816 | 0.67669 |
| 2352 | 55 | 0.59348 | 0.68766 |
| 2562 | 60 | 0.69283 | 0.79543 |
| 2772 | 65 | 0.68079 | 0.79823 |
| 2982 | 70 | 0.74306 | 0.83823 |
| 3192 | 75 | 0.7816 | 0.80258 |
| 3402 | 80 | 0.80527 | 0.66097 |
| 3612 | 85 | 0.804 | 0.86239 |
| 3822 | 90 | 0.81417 | 0.7044 |
| 4032 | 95 | 0.7861 | 0.77136 |
| 4242 | 100 | 0.86117 | 0.95422 |
| 4452 | 105 | 0.83176 | 0.96393 |
| 4662 | 110 | 0.87667 | 0.94029 |
| 4872 | 115 | 0.87245 | 0.89133 |
| 5082 | 120 | 0.89669 | 0.93144 |
| 5292 | 125 | 0.84842 | 0.97742 |
| 5502 | 130 | 0.92047 | 0.96447 |
| 5712 | 135 | 0.88302 | 0.9749 |
| 5922 | 140 | 0.84337 | 0.90541 |
| 6132 | 145 | 0.89702 | 0.94446 |
| 6342 | 150 | 0.86618 | 0.95271 |
| 6552 | 155 | 0.87501 | 0.9655 |
| 6762 | 160 | 0.91656 | 0.98899 |
| 6972 | 165 | 0.91897 | 0.97971 |
| 7182 | 170 | 0.91593 | 0.98868 |
| 7392 | 175 | 0.87371 | 0.91766 |
| 7602 | 180 | 0.89592 | 0.99573 |
| 7812 | 185 | 0.91013 | 0.92953 |
| 8022 | 190 | 0.88103 | 0.96239 |
| 8232 | 195 | 0.88667 | 0.99616 |
| 8442 | 200 | 0.91934 | 0.82606 |

</details>
