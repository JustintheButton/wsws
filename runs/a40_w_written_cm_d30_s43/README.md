# a40_w_written_cm_d30_s43

State: **completed**. Record made 2026-11-20 19:01:23 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_cm_d30_s43

## What was run

|  |  |
|---|---|
| condition | arm C: writer could probe short training runs (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | cm_d30_s43.md |
| reply file sha256 | c047578f7d924ca61323f02d7cdddc1ff5968be45bbc6c3514a66262320475f3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 694 / 694 / 1919637 |
| written on top of | random_init |
| largest written value | 7500 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.08757 (after 14 steps) |
| best score | 0.69534 (after 16814 steps) |
| mean of the last 10 evaluations | 0.55209 |
| lowest of the last 10 evaluations | 0.5363 |
| last evaluation | 0.54665 (after 207914 steps) |
| score from training start positions, last evaluation | 0.90026 |
| first reached 0.5 | 4214 steps (= epoch 100.33 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.0915 / 4.804e-05 |
| validation loss, first / lowest / last | 0.096298 / 0.0156 / 0.09912 |
| action error of the sampling diagnostic, last | 15.153 |
| largest gradient norm | 13.806 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 1 of 2, not under MPS) |
| note | 3 training runs at once on GPU 1, 6 CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-20 10:31:08 UTC |
| ended | 2026-11-20 16:11:17 UTC |
| wall-clock time (hours) | 5.6691 |
| of which training steps | 3.7292 |
| of which rollouts | 1.3008 |
| of which validation | 0.18712 |
| of which sampling diagnostic | 0.35387 |
| of which checkpoints | 0.084021 |
| in no phase (start-up, pauses, restarts) | 0.014082 |
| steps per second while training | 15.642 |
| seconds per rollout | 46.83 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_cm_d30_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_cm_d30_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
| training demonstrations (max_train_episodes) | 30 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 15000 |
| batch size | 256 |
| evaluation every (epochs) | 150 |
| checkpoint every (epochs) | 150 |
| keep the last checkpoint | yes |
| validation every (epochs) | 30 |
| sampling diagnostic every (epochs) | 15 |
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
| validation every | 420 steps (30 epochs of 14 steps) |
| validation passes (spacings that differ) | 500 / 0 |
| evaluation every | 2100 steps (150 epochs of 14 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (15 epochs of 14 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.076216 0.083459 0.08883 0.084287 0.086813 0.10176 0.10497 0.11901 0.077863 0.094636 |

## Overrides on the command line

```
- training.seed=43
- training.device=cuda:0
- logging.mode=offline
- task.dataset.zarr_path=/iris/u/aneeshm/justin/data/pusht_dp/data/pusht/pusht_cchi_v7_replay.zarr
- task.env_runner.n_train_vis=0
- task.env_runner.n_test_vis=0
- checkpoint.topk.k=1
- dataloader.num_workers=0
- val_dataloader.num_workers=0
- _target_=wsw_workspace.TrainWSW
- task.dataset.max_train_episodes=30
- training.num_epochs=15000
- training.rollout_every=150
- training.checkpoint_every=150
- training.val_every=30
- training.sample_every=15
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [cm_d30_s43.md](cm_d30_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.08757 | 0.16992 |
| 2114 | 150 | 0.41796 | 0.30408 |
| 4214 | 300 | 0.57086 | 0.94853 |
| 6314 | 450 | 0.57761 | 0.76388 |
| 8414 | 600 | 0.60801 | 0.77661 |
| 10514 | 750 | 0.58744 | 0.81048 |
| 12614 | 900 | 0.59736 | 0.71275 |
| 14714 | 1050 | 0.5489 | 0.8251 |
| 16814 | 1200 | 0.69534 | 0.85809 |
| 18914 | 1350 | 0.61327 | 0.52133 |
| 21014 | 1500 | 0.61982 | 0.83265 |
| 23114 | 1650 | 0.59133 | 0.8443 |
| 25214 | 1800 | 0.6262 | 0.79432 |
| 27314 | 1950 | 0.65688 | 0.84704 |
| 29414 | 2100 | 0.60093 | 0.94957 |
| 31514 | 2250 | 0.60299 | 0.84106 |
| 33614 | 2400 | 0.60768 | 0.70354 |
| 35714 | 2550 | 0.56952 | 0.83968 |
| 37814 | 2700 | 0.54575 | 0.80912 |
| 39914 | 2850 | 0.5821 | 0.83886 |
| 42014 | 3000 | 0.5485 | 0.83896 |
| 44114 | 3150 | 0.55673 | 0.82176 |
| 46214 | 3300 | 0.54853 | 0.84137 |
| 48314 | 3450 | 0.58994 | 0.9844 |
| 50414 | 3600 | 0.54982 | 0.82842 |
| 52514 | 3750 | 0.54643 | 0.84338 |
| 54614 | 3900 | 0.61602 | 0.97426 |
| 56714 | 4050 | 0.50713 | 0.98101 |
| 58814 | 4200 | 0.55212 | 0.77552 |
| 60914 | 4350 | 0.57218 | 0.82573 |
| 63014 | 4500 | 0.54092 | 0.94385 |
| 65114 | 4650 | 0.53357 | 0.85346 |
| 67214 | 4800 | 0.52575 | 0.88938 |
| 69314 | 4950 | 0.55823 | 0.80724 |
| 71414 | 5100 | 0.54305 | 0.97413 |
| 73514 | 5250 | 0.52253 | 0.98436 |
| 75614 | 5400 | 0.53228 | 0.83518 |
| 77714 | 5550 | 0.54047 | 0.83996 |
| 79814 | 5700 | 0.52384 | 0.95075 |
| 81914 | 5850 | 0.52447 | 0.82342 |
| 84014 | 6000 | 0.52292 | 0.83489 |
| 86114 | 6150 | 0.55607 | 0.84893 |
| 88214 | 6300 | 0.55865 | 0.96972 |
| 90314 | 6450 | 0.56918 | 0.93792 |
| 92414 | 6600 | 0.57216 | 0.8231 |
| 94514 | 6750 | 0.53774 | 0.83915 |
| 96614 | 6900 | 0.56746 | 0.84109 |
| 98714 | 7050 | 0.54742 | 0.82889 |
| 100814 | 7200 | 0.57448 | 0.97494 |
| 102914 | 7350 | 0.60649 | 0.7918 |
| 105014 | 7500 | 0.58356 | 0.8455 |
| 107114 | 7650 | 0.56789 | 0.84296 |
| 109214 | 7800 | 0.57518 | 0.83779 |
| 111314 | 7950 | 0.57186 | 0.84314 |
| 113414 | 8100 | 0.55142 | 0.98709 |
| 115514 | 8250 | 0.58882 | 0.8551 |
| 117614 | 8400 | 0.5672 | 0.84243 |
| 119714 | 8550 | 0.57821 | 0.85068 |
| 121814 | 8700 | 0.59134 | 0.97661 |
| 123914 | 8850 | 0.58752 | 0.97371 |
| 126014 | 9000 | 0.59044 | 0.85411 |
| 128114 | 9150 | 0.56169 | 0.98391 |
| 130214 | 9300 | 0.60622 | 0.91227 |
| 132314 | 9450 | 0.60308 | 0.87482 |
| 134414 | 9600 | 0.57488 | 0.91078 |
| 136514 | 9750 | 0.57566 | 0.95961 |
| 138614 | 9900 | 0.54003 | 0.98267 |
| 140714 | 10050 | 0.58998 | 0.92434 |
| 142814 | 10200 | 0.57055 | 0.93823 |
| 144914 | 10350 | 0.53502 | 0.98132 |
| 147014 | 10500 | 0.52455 | 0.98168 |
| 149114 | 10650 | 0.53307 | 0.91831 |
| 151214 | 10800 | 0.52222 | 0.98301 |
| 153314 | 10950 | 0.56551 | 0.7898 |
| 155414 | 11100 | 0.53808 | 0.96246 |
| 157514 | 11250 | 0.5455 | 0.83825 |
| 159614 | 11400 | 0.54823 | 0.97771 |
| 161714 | 11550 | 0.55293 | 0.98611 |
| 163814 | 11700 | 0.56168 | 0.9848 |
| 165914 | 11850 | 0.55122 | 0.96772 |
| 168014 | 12000 | 0.57172 | 0.85741 |
| 170114 | 12150 | 0.54121 | 0.77938 |
| 172214 | 12300 | 0.557 | 0.8157 |
| 174314 | 12450 | 0.58018 | 0.86865 |
| 176414 | 12600 | 0.58454 | 0.91055 |
| 178514 | 12750 | 0.55897 | 0.9138 |
| 180614 | 12900 | 0.56414 | 0.84123 |
| 182714 | 13050 | 0.57211 | 0.87709 |
| 184814 | 13200 | 0.59632 | 0.86424 |
| 186914 | 13350 | 0.55689 | 0.8647 |
| 189014 | 13500 | 0.56537 | 0.98939 |
| 191114 | 13650 | 0.5363 | 0.88298 |
| 193214 | 13800 | 0.55754 | 0.97587 |
| 195314 | 13950 | 0.56192 | 0.87242 |
| 197414 | 14100 | 0.54692 | 0.99388 |
| 199514 | 14250 | 0.55072 | 0.85384 |
| 201614 | 14400 | 0.54448 | 0.87127 |
| 203714 | 14550 | 0.55825 | 0.98685 |
| 205814 | 14700 | 0.55278 | 0.87119 |
| 207914 | 14850 | 0.54665 | 0.90026 |

</details>
