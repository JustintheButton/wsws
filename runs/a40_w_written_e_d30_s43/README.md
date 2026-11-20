# a40_w_written_e_d30_s43

State: **completed**. Record made 2026-11-20 19:05:31 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/a40_w_written_e_d30_s43

## What was run

|  |  |
|---|---|
| condition | arm E: writer saw the training demonstrations of its setting |
| training demonstrations | 30 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | e_d30_s43.md |
| reply file sha256 | 50fb9599fac8998619f5a0c1f48b9d650d76c98d80d1bed4862937435aecf0d3 |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 630 / 939 / 467680 |
| written on top of | random_init |
| largest written value | 17 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 15000 / 15000 |
| steps per epoch | 14 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.099371 (after 14 steps) |
| best score | 0.71883 (after 12614 steps) |
| mean of the last 10 evaluations | 0.56116 |
| lowest of the last 10 evaluations | 0.52622 |
| last evaluation | 0.52622 (after 207914 steps) |
| score from training start positions, last evaluation | 0.74112 |
| first reached 0.5 | 2114 steps (= epoch 50.333 of a 90-demonstration run) |
| first reached 0.8 | not reached |
| first reached 0.9 | not reached |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.038668 / 2.2487e-05 |
| validation loss, first / lowest / last | 0.040852 / 0.014016 / 0.054783 |
| action error of the sampling diagnostic, last | 15.392 |
| largest gradient norm | 7.4132 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | iris6 A40 |
| host name | iris6.stanford.edu |
| GPU | NVIDIA A40 46 GB (GPU 0 of 2, shared under MPS) |
| note | up to 14 training runs at once, 10 pinned CPU cores |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-19 22:03:39 UTC |
| ended | 2026-11-20 18:44:00 UTC |
| wall-clock time (hours) | 20.672 |
| of which training steps | 13.859 |
| of which rollouts | 4.4846 |
| of which validation | 0.66153 |
| of which sampling diagnostic | 1.541 |
| of which checkpoints | 0.10716 |
| in no phase (start-up, pauses, restarts) | 0.018652 |
| steps per second while training | 4.2089 |
| seconds per rollout | 161.44 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d30_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/a40_w_written_e_d30_s43/checkpoints/latest.ckpt (1.04 GB) |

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
| first 10 training losses | 0.03154 0.036183 0.036754 0.034311 0.035752 0.044639 0.0442 0.050346 0.03544 0.040614 |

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
- [e_d30_s43.md](e_d30_s43.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 14 | 0 | 0.099371 | 0.16099 |
| 2114 | 150 | 0.64591 | 0.56954 |
| 4214 | 300 | 0.61153 | 0.87245 |
| 6314 | 450 | 0.66793 | 0.79799 |
| 8414 | 600 | 0.64594 | 0.92535 |
| 10514 | 750 | 0.63275 | 0.82749 |
| 12614 | 900 | 0.71883 | 0.81601 |
| 14714 | 1050 | 0.62693 | 0.83336 |
| 16814 | 1200 | 0.6181 | 0.69342 |
| 18914 | 1350 | 0.56107 | 0.83258 |
| 21014 | 1500 | 0.5719 | 0.82903 |
| 23114 | 1650 | 0.55025 | 0.83422 |
| 25214 | 1800 | 0.59778 | 0.83399 |
| 27314 | 1950 | 0.59891 | 0.81566 |
| 29414 | 2100 | 0.59503 | 0.82477 |
| 31514 | 2250 | 0.54288 | 0.82888 |
| 33614 | 2400 | 0.58936 | 0.82899 |
| 35714 | 2550 | 0.55623 | 0.82728 |
| 37814 | 2700 | 0.57174 | 0.83422 |
| 39914 | 2850 | 0.58354 | 0.82911 |
| 42014 | 3000 | 0.58186 | 0.81764 |
| 44114 | 3150 | 0.54576 | 0.8198 |
| 46214 | 3300 | 0.59952 | 0.81791 |
| 48314 | 3450 | 0.57654 | 0.80854 |
| 50414 | 3600 | 0.56416 | 0.81464 |
| 52514 | 3750 | 0.60666 | 0.83257 |
| 54614 | 3900 | 0.60751 | 0.83305 |
| 56714 | 4050 | 0.5618 | 0.82667 |
| 58814 | 4200 | 0.57307 | 0.83422 |
| 60914 | 4350 | 0.57962 | 0.82287 |
| 63014 | 4500 | 0.50926 | 0.76198 |
| 65114 | 4650 | 0.5944 | 0.82052 |
| 67214 | 4800 | 0.53741 | 0.83195 |
| 69314 | 4950 | 0.57536 | 0.82562 |
| 71414 | 5100 | 0.54312 | 0.82348 |
| 73514 | 5250 | 0.54264 | 0.82757 |
| 75614 | 5400 | 0.58285 | 0.70296 |
| 77714 | 5550 | 0.53677 | 0.82714 |
| 79814 | 5700 | 0.53603 | 0.83004 |
| 81914 | 5850 | 0.55765 | 0.74166 |
| 84014 | 6000 | 0.5638 | 0.79814 |
| 86114 | 6150 | 0.53853 | 0.82762 |
| 88214 | 6300 | 0.54234 | 0.81875 |
| 90314 | 6450 | 0.53103 | 0.82814 |
| 92414 | 6600 | 0.53974 | 0.8297 |
| 94514 | 6750 | 0.52185 | 0.82564 |
| 96614 | 6900 | 0.52151 | 0.75947 |
| 98714 | 7050 | 0.56279 | 0.8256 |
| 100814 | 7200 | 0.52256 | 0.8226 |
| 102914 | 7350 | 0.57389 | 0.82928 |
| 105014 | 7500 | 0.54074 | 0.82848 |
| 107114 | 7650 | 0.53172 | 0.82789 |
| 109214 | 7800 | 0.5134 | 0.75376 |
| 111314 | 7950 | 0.50369 | 0.82144 |
| 113414 | 8100 | 0.49328 | 0.81978 |
| 115514 | 8250 | 0.56012 | 0.80139 |
| 117614 | 8400 | 0.51391 | 0.80175 |
| 119714 | 8550 | 0.55329 | 0.82826 |
| 121814 | 8700 | 0.51916 | 0.83271 |
| 123914 | 8850 | 0.53548 | 0.82062 |
| 126014 | 9000 | 0.56412 | 0.83099 |
| 128114 | 9150 | 0.53792 | 0.82805 |
| 130214 | 9300 | 0.48633 | 0.75373 |
| 132314 | 9450 | 0.54678 | 0.81234 |
| 134414 | 9600 | 0.56925 | 0.82303 |
| 136514 | 9750 | 0.54872 | 0.7025 |
| 138614 | 9900 | 0.53261 | 0.69331 |
| 140714 | 10050 | 0.53878 | 0.75626 |
| 142814 | 10200 | 0.57504 | 0.82255 |
| 144914 | 10350 | 0.57779 | 0.63844 |
| 147014 | 10500 | 0.52547 | 0.68709 |
| 149114 | 10650 | 0.58521 | 0.82491 |
| 151214 | 10800 | 0.4869 | 0.69724 |
| 153314 | 10950 | 0.55255 | 0.82309 |
| 155414 | 11100 | 0.48728 | 0.71711 |
| 157514 | 11250 | 0.532 | 0.7041 |
| 159614 | 11400 | 0.48989 | 0.70351 |
| 161714 | 11550 | 0.51393 | 0.7108 |
| 163814 | 11700 | 0.58678 | 0.75586 |
| 165914 | 11850 | 0.53061 | 0.81762 |
| 168014 | 12000 | 0.52194 | 0.63326 |
| 170114 | 12150 | 0.54786 | 0.83287 |
| 172214 | 12300 | 0.54608 | 0.81523 |
| 174314 | 12450 | 0.54471 | 0.76263 |
| 176414 | 12600 | 0.50465 | 0.64043 |
| 178514 | 12750 | 0.52344 | 0.75362 |
| 180614 | 12900 | 0.57151 | 0.73962 |
| 182714 | 13050 | 0.52364 | 0.63054 |
| 184814 | 13200 | 0.56621 | 0.63709 |
| 186914 | 13350 | 0.56714 | 0.70031 |
| 189014 | 13500 | 0.56325 | 0.66357 |
| 191114 | 13650 | 0.54794 | 0.65208 |
| 193214 | 13800 | 0.54157 | 0.73634 |
| 195314 | 13950 | 0.58912 | 0.74464 |
| 197414 | 14100 | 0.5912 | 0.63429 |
| 199514 | 14250 | 0.55343 | 0.68738 |
| 201614 | 14400 | 0.54585 | 0.61903 |
| 203714 | 14550 | 0.56426 | 0.61756 |
| 205814 | 14700 | 0.58872 | 0.74672 |
| 207914 | 14850 | 0.52622 | 0.74112 |

</details>
