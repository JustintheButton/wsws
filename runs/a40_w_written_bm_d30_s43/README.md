# a40_w_written_bm_d30_s43

State: **completed**. Record made 2026-11-20 19:01:19 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_bm_d30_s43

## What was run

|  |  |
|---|---|
| condition | arm B: writer saw baseline run records (network written from this demo count's own information) |
| training demonstrations | 30 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | bm_d30_s43.md |
| reply file sha256 | a03b13dc07daaae02f35a20518042d62186fb63f38734c5f9f11ba3a9808e84e |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 721 / 1043 / 2461577 |
| written on top of | random_init |
| largest written value | 100.73 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.1187 (after 14 steps) |
| best score | 0.69144 (after 84014 steps) |
| mean of the last 10 evaluations | 0.5574 |
| lowest of the last 10 evaluations | 0.51316 |
| last evaluation | 0.51316 (after 207914 steps) |
| score from training start positions, last evaluation | 0.82286 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.086582 / 2.8358e-05 |
| validation loss, first / lowest / last | 0.090833 / 0.014026 / 0.10296 |
| action error of the sampling diagnostic, last | 15.046 |
| largest gradient norm | 11.601 |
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
| started | 2026-11-20 00:43:30 UTC |
| ended | 2026-11-20 12:15:10 UTC |
| wall-clock time (hours) | 11.528 |
| of which training steps | 7.7671 |
| of which rollouts | 2.4175 |
| of which validation | 0.36645 |
| of which sampling diagnostic | 0.86388 |
| of which checkpoints | 0.093233 |
| in no phase (start-up, pauses, restarts) | 0.019602 |
| steps per second while training | 7.5103 |
| seconds per rollout | 87.031 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_bm_d30_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_bm_d30_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.074479 0.078658 0.082829 0.077931 0.084665 0.097208 0.10196 0.11216 0.069494 0.090217 |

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
- [bm_d30_s43.md](bm_d30_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.1187 | 0.10158 |
| 2114 | 150 | 0.5027 | 0.46733 |
| 4214 | 300 | 0.55747 | 0.97824 |
| 6314 | 450 | 0.5945 | 0.95661 |
| 8414 | 600 | 0.66667 | 0.80196 |
| 10514 | 750 | 0.60022 | 0.66609 |
| 12614 | 900 | 0.63902 | 0.69411 |
| 14714 | 1050 | 0.60882 | 0.79998 |
| 16814 | 1200 | 0.61941 | 0.68216 |
| 18914 | 1350 | 0.61284 | 0.58627 |
| 21014 | 1500 | 0.63195 | 0.68743 |
| 23114 | 1650 | 0.60489 | 0.67659 |
| 25214 | 1800 | 0.5753 | 0.82911 |
| 27314 | 1950 | 0.63278 | 0.67414 |
| 29414 | 2100 | 0.5599 | 0.68262 |
| 31514 | 2250 | 0.6439 | 0.69812 |
| 33614 | 2400 | 0.60209 | 0.82316 |
| 35714 | 2550 | 0.60094 | 0.82473 |
| 37814 | 2700 | 0.55384 | 0.8354 |
| 39914 | 2850 | 0.59286 | 0.82585 |
| 42014 | 3000 | 0.62171 | 0.83355 |
| 44114 | 3150 | 0.60474 | 0.82081 |
| 46214 | 3300 | 0.61347 | 0.67953 |
| 48314 | 3450 | 0.62712 | 0.80721 |
| 50414 | 3600 | 0.61263 | 0.81372 |
| 52514 | 3750 | 0.5639 | 0.81942 |
| 54614 | 3900 | 0.62335 | 0.83495 |
| 56714 | 4050 | 0.60211 | 0.83063 |
| 58814 | 4200 | 0.64886 | 0.81403 |
| 60914 | 4350 | 0.60442 | 0.82149 |
| 63014 | 4500 | 0.63953 | 0.82256 |
| 65114 | 4650 | 0.60718 | 0.68531 |
| 67214 | 4800 | 0.64571 | 0.68625 |
| 69314 | 4950 | 0.62809 | 0.83142 |
| 71414 | 5100 | 0.62678 | 0.79562 |
| 73514 | 5250 | 0.56702 | 0.81477 |
| 75614 | 5400 | 0.63335 | 0.80916 |
| 77714 | 5550 | 0.63372 | 0.81902 |
| 79814 | 5700 | 0.61276 | 0.82925 |
| 81914 | 5850 | 0.62232 | 0.82518 |
| 84014 | 6000 | 0.69144 | 0.82855 |
| 86114 | 6150 | 0.65466 | 0.82548 |
| 88214 | 6300 | 0.61588 | 0.82513 |
| 90314 | 6450 | 0.68539 | 0.82388 |
| 92414 | 6600 | 0.64025 | 0.8336 |
| 94514 | 6750 | 0.57167 | 0.83081 |
| 96614 | 6900 | 0.65516 | 0.82731 |
| 98714 | 7050 | 0.60608 | 0.83049 |
| 100814 | 7200 | 0.62212 | 0.83137 |
| 102914 | 7350 | 0.62946 | 0.82967 |
| 105014 | 7500 | 0.63192 | 0.83221 |
| 107114 | 7650 | 0.5909 | 0.82874 |
| 109214 | 7800 | 0.63463 | 0.83251 |
| 111314 | 7950 | 0.64178 | 0.82455 |
| 113414 | 8100 | 0.59285 | 0.83159 |
| 115514 | 8250 | 0.60514 | 0.8259 |
| 117614 | 8400 | 0.59589 | 0.83194 |
| 119714 | 8550 | 0.57827 | 0.69849 |
| 121814 | 8700 | 0.63267 | 0.8331 |
| 123914 | 8850 | 0.62427 | 0.83045 |
| 126014 | 9000 | 0.65947 | 0.82973 |
| 128114 | 9150 | 0.61923 | 0.82129 |
| 130214 | 9300 | 0.59409 | 0.69555 |
| 132314 | 9450 | 0.58586 | 0.83422 |
| 134414 | 9600 | 0.56526 | 0.83311 |
| 136514 | 9750 | 0.65179 | 0.83139 |
| 138614 | 9900 | 0.59076 | 0.82348 |
| 140714 | 10050 | 0.58022 | 0.83392 |
| 142814 | 10200 | 0.60081 | 0.82704 |
| 144914 | 10350 | 0.57588 | 0.83048 |
| 147014 | 10500 | 0.60788 | 0.82992 |
| 149114 | 10650 | 0.60027 | 0.83174 |
| 151214 | 10800 | 0.61115 | 0.8299 |
| 153314 | 10950 | 0.6146 | 0.83422 |
| 155414 | 11100 | 0.60674 | 0.83141 |
| 157514 | 11250 | 0.63078 | 0.82486 |
| 159614 | 11400 | 0.5587 | 0.83223 |
| 161714 | 11550 | 0.59976 | 0.83015 |
| 163814 | 11700 | 0.5959 | 0.82929 |
| 165914 | 11850 | 0.6149 | 0.83247 |
| 168014 | 12000 | 0.58553 | 0.8329 |
| 170114 | 12150 | 0.57177 | 0.83376 |
| 172214 | 12300 | 0.60118 | 0.83136 |
| 174314 | 12450 | 0.60918 | 0.83022 |
| 176414 | 12600 | 0.5939 | 0.83187 |
| 178514 | 12750 | 0.57632 | 0.83151 |
| 180614 | 12900 | 0.56936 | 0.82245 |
| 182714 | 13050 | 0.58625 | 0.8331 |
| 184814 | 13200 | 0.57793 | 0.8264 |
| 186914 | 13350 | 0.62038 | 0.8294 |
| 189014 | 13500 | 0.56002 | 0.83422 |
| 191114 | 13650 | 0.57909 | 0.82942 |
| 193214 | 13800 | 0.55199 | 0.82874 |
| 195314 | 13950 | 0.57982 | 0.82946 |
| 197414 | 14100 | 0.58068 | 0.83244 |
| 199514 | 14250 | 0.51737 | 0.83305 |
| 201614 | 14400 | 0.58846 | 0.83375 |
| 203714 | 14550 | 0.56629 | 0.82642 |
| 205814 | 14700 | 0.53707 | 0.82729 |
| 207914 | 14850 | 0.51316 | 0.82286 |

</details>
