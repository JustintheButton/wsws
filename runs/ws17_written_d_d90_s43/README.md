# ws17_written_d_d90_s43

State: **completed**. Record made 2026-11-18 03:05:15 UTC. This folder: https://github.com/JustintheButton/wsws/tree/main/runs/ws17_written_d_d90_s43

## What was run

|  |  |
|---|---|
| condition | arm D: written in one shot, no tools |
| training demonstrations | 90 |
| training seed | 43 |
| starting weights | written |
| reply file with the written weights | d_oneshot.md |
| reply file sha256 | a408f3ca90252a1574d5545b4a105c932a1d3227bc99ca8d67c7690378af2cef |
| sha256 taken from | the file the run was started with |
| statements read / numbers written / weights changed | 324 / 324 / 181268 |
| written on top of | random_init |
| largest written value | 8 |
| statements with errors | 0 |
| gradient steps done / planned | 210000 / 210000 |
| epochs done / planned | 5000 / 5000 |
| steps per epoch | 42 |

## Results

|  |  |
|---|---|
| score at the first evaluation | 0.10034 (after 42 steps) |
| best score | 0.95704 (after 176442 steps) |
| mean of the last 10 evaluations | 0.93302 |
| lowest of the last 10 evaluations | 0.90563 |
| last evaluation | 0.94611 (after 207942 steps) |
| score from training start positions, last evaluation | 0.83429 |
| first reached 0.5 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.8 | 4242 steps (= epoch 101 of a 90-demonstration run) |
| first reached 0.9 | 8442 steps (= epoch 201 of a 90-demonstration run) |
| evaluations | 100 |
| training loss, first epoch / last epoch | 0.2303 / 7.3268e-05 |
| validation loss, first / lowest / last | 0.2136 / 0.0087005 / 0.057087 |
| action error of the sampling diagnostic, last | 6.8174 |
| largest gradient norm | 9.4728 |
| steps with a non-finite loss | 0 |

Scores are `test/mean_score`: mean coverage over the test episodes of one evaluation.

## Where and when

|  |  |
|---|---|
| machine | ws17 RTX A5000 |
| host name | iris-ws-17.stanford.edu |
| GPU | NVIDIA RTX A5000 24 GB (shared with another user's job) |
| note | none |
| torch / python | 2.6.0+cu124 / 3.9.25 |
| started | 2026-11-17 17:21:43 UTC |
| ended | 2026-11-18 03:03:35 UTC |
| wall-clock time (hours) | 9.6979 |
| of which training steps | 5.941 |
| of which rollouts | 1.1985 |
| of which validation | 1.8272 |
| of which sampling diagnostic | 0.69209 |
| of which checkpoints | 0.037044 |
| in no phase (start-up, pauses, restarts) | 0.0020214 |
| steps per second while training | 9.8187 |
| seconds per rollout | 43.145 |
| restarts from a checkpoint | 0 |
| restart times | none |
| attempts counted by the queue | 1 |
| output directory on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_d_d90_s43 |
| final checkpoint on that machine | /scr/aneeshm/justin/pusht_runs/ws17_written_d_d90_s43/checkpoints/latest.ckpt (1.04 GB) |

## Settings (from the stored configuration)

|  |  |
|---|---|
| config name | train_diffusion_unet_lowdim |
| training seed | 43 |
| training demonstrations (max_train_episodes) | 90 |
| dataset seed | 42 |
| validation share of episodes | 0.02 |
| epochs | 5000 |
| batch size | 256 |
| evaluation every (epochs) | 50 |
| checkpoint every (epochs) | 50 |
| keep the last checkpoint | yes |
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
| validation passes (spacings that differ) | 5000 / 0 |
| evaluation every | 2100 steps (50 epochs of 42 steps) |
| evaluation spacings that differ | 0 |
| sampling diagnostic every | 210 steps (5 epochs of 42 steps) |
| learning-rate peak (at step) | 0.0001 / 499 |
| learning rate at the last step | 0 |
| log rows (one per step) | 210000 |
| first 10 training losses | 0.20143 0.22 0.23629 0.23791 0.24602 0.25752 0.2751 0.26749 0.22619 0.24122 |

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
```

## Files in this folder

- [README.md](README.md)
- [run.json](run.json)
- [curves.json](curves.json)
- [config.yaml](config.yaml)
- [overrides.yaml](overrides.yaml)
- [written_init_report.json](written_init_report.json)
- [timing.jsonl.gz](timing.jsonl.gz)
- [d_oneshot.md](d_oneshot.md)

<details><summary>All evaluations</summary>

| after steps | epoch | test score | train-start score |
|---|---|---|---|
| 42 | 0 | 0.10034 | 0.17467 |
| 2142 | 50 | 0.38065 | 0.30164 |
| 4242 | 100 | 0.872 | 0.98868 |
| 6342 | 150 | 0.89594 | 0.98838 |
| 8442 | 200 | 0.94059 | 0.97769 |
| 10542 | 250 | 0.9408 | 0.99203 |
| 12642 | 300 | 0.91094 | 0.82982 |
| 14742 | 350 | 0.94935 | 0.99249 |
| 16842 | 400 | 0.91547 | 0.99714 |
| 18942 | 450 | 0.92265 | 0.832 |
| 21042 | 500 | 0.93164 | 0.99971 |
| 23142 | 550 | 0.91409 | 0.83326 |
| 25242 | 600 | 0.90474 | 0.82869 |
| 27342 | 650 | 0.92678 | 0.82704 |
| 29442 | 700 | 0.91648 | 0.82626 |
| 31542 | 750 | 0.93371 | 0.99456 |
| 33642 | 800 | 0.89668 | 1 |
| 35742 | 850 | 0.89847 | 0.81502 |
| 37842 | 900 | 0.91609 | 0.99611 |
| 39942 | 950 | 0.90625 | 0.83044 |
| 42042 | 1000 | 0.92998 | 0.77526 |
| 44142 | 1050 | 0.90744 | 0.99971 |
| 46242 | 1100 | 0.90462 | 0.82424 |
| 48342 | 1150 | 0.92932 | 0.83162 |
| 50442 | 1200 | 0.91316 | 0.82294 |
| 52542 | 1250 | 0.89888 | 0.83505 |
| 54642 | 1300 | 0.93796 | 0.83418 |
| 56742 | 1350 | 0.90038 | 0.83427 |
| 58842 | 1400 | 0.90356 | 0.83853 |
| 60942 | 1450 | 0.92798 | 0.83763 |
| 63042 | 1500 | 0.92401 | 0.83334 |
| 65142 | 1550 | 0.9175 | 0.83176 |
| 67242 | 1600 | 0.92616 | 0.83497 |
| 69342 | 1650 | 0.92529 | 0.8337 |
| 71442 | 1700 | 0.92018 | 0.835 |
| 73542 | 1750 | 0.93325 | 0.84205 |
| 75642 | 1800 | 0.92166 | 0.84012 |
| 77742 | 1850 | 0.94506 | 0.97704 |
| 79842 | 1900 | 0.93389 | 0.8309 |
| 81942 | 1950 | 0.92931 | 0.83538 |
| 84042 | 2000 | 0.91835 | 0.83634 |
| 86142 | 2050 | 0.92624 | 0.83441 |
| 88242 | 2100 | 0.91802 | 0.83374 |
| 90342 | 2150 | 0.93221 | 0.83433 |
| 92442 | 2200 | 0.93794 | 0.83342 |
| 94542 | 2250 | 0.93764 | 0.83288 |
| 96642 | 2300 | 0.93881 | 0.83534 |
| 98742 | 2350 | 0.93241 | 0.83168 |
| 100842 | 2400 | 0.93428 | 0.8348 |
| 102942 | 2450 | 0.93223 | 0.99331 |
| 105042 | 2500 | 0.93632 | 0.83269 |
| 107142 | 2550 | 0.93548 | 0.83382 |
| 109242 | 2600 | 0.91577 | 0.83726 |
| 111342 | 2650 | 0.93623 | 0.83504 |
| 113442 | 2700 | 0.93574 | 0.83411 |
| 115542 | 2750 | 0.93675 | 0.83413 |
| 117642 | 2800 | 0.92448 | 0.83632 |
| 119742 | 2850 | 0.93361 | 0.83374 |
| 121842 | 2900 | 0.93561 | 0.83347 |
| 123942 | 2950 | 0.93623 | 0.83441 |
| 126042 | 3000 | 0.93727 | 0.83496 |
| 128142 | 3050 | 0.93706 | 0.83204 |
| 130242 | 3100 | 0.93634 | 0.8334 |
| 132342 | 3150 | 0.93732 | 0.83423 |
| 134442 | 3200 | 0.93588 | 0.82856 |
| 136542 | 3250 | 0.93456 | 0.8288 |
| 138642 | 3300 | 0.93458 | 0.83336 |
| 140742 | 3350 | 0.93366 | 0.83299 |
| 142842 | 3400 | 0.9363 | 0.83466 |
| 144942 | 3450 | 0.93238 | 0.83397 |
| 147042 | 3500 | 0.93504 | 0.8319 |
| 149142 | 3550 | 0.93528 | 0.83111 |
| 151242 | 3600 | 0.9269 | 0.83064 |
| 153342 | 3650 | 0.9296 | 0.82892 |
| 155442 | 3700 | 0.93587 | 0.82987 |
| 157542 | 3750 | 0.93618 | 0.83454 |
| 159642 | 3800 | 0.95475 | 0.83292 |
| 161742 | 3850 | 0.93657 | 0.83451 |
| 163842 | 3900 | 0.92563 | 0.8348 |
| 165942 | 3950 | 0.95507 | 0.83342 |
| 168042 | 4000 | 0.93736 | 0.83143 |
| 170142 | 4050 | 0.95455 | 0.83285 |
| 172242 | 4100 | 0.93628 | 0.83166 |
| 174342 | 4150 | 0.92412 | 0.82889 |
| 176442 | 4200 | 0.95704 | 0.83331 |
| 178542 | 4250 | 0.92732 | 0.83206 |
| 180642 | 4300 | 0.92562 | 0.83373 |
| 182742 | 4350 | 0.92345 | 0.8347 |
| 184842 | 4400 | 0.92728 | 0.83179 |
| 186942 | 4450 | 0.92742 | 0.83442 |
| 189042 | 4500 | 0.92345 | 0.83341 |
| 191142 | 4550 | 0.94915 | 0.83303 |
| 193242 | 4600 | 0.92811 | 0.83438 |
| 195342 | 4650 | 0.9345 | 0.82826 |
| 197442 | 4700 | 0.90563 | 0.8342 |
| 199542 | 4750 | 0.92799 | 0.83427 |
| 201642 | 4800 | 0.94598 | 0.83311 |
| 203742 | 4850 | 0.92433 | 0.83424 |
| 205842 | 4900 | 0.94497 | 0.8287 |
| 207942 | 4950 | 0.94611 | 0.83429 |

</details>
