# wsws: probe mailbox

Private mailbox between the laptop (where the weight-writing agents run) and the GPU PC (where short training
probes run) for the weight-space warm-start project. No code lives here.

- `requests/<id>.json` and `requests/<id>.md`: a probe request and the candidate starting weights (an "edits" text
  block), written by the laptop.
- `results/<id>.json`: the probe's numbers (losses, gradient norms, evaluation scores), written by the PC.

A probe returns numbers only, never trained weights. Nothing in a request is executed: the PC parses the edits block
as text.

## `runs/`: one folder per training run

`runs/README.md` lists every Push-T run of the experiment; `runs/<run>/README.md` is the full record of one run
(condition, settings, the machine it ran on, start and end, time spent per phase, restarts, every score figure) and
the folder holds its result files: `run.json` (the same facts for programs), `curves.json` (loss, gradient norm,
validation loss, learning rate and all evaluations), the complete configuration, the timing log and, for a written
start, the reply file with the written weights. Written by `code/pusht/runcard.py` of the jobs repository: the PC
pushes the records of its own runs, the laptop copies in those made on the cluster (`results/pusht/publish_runs.sh`)
and rewrites the overview. Checkpoints are not stored here.
