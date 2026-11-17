# wsws: probe mailbox

Private mailbox between the laptop (where the weight-writing agents run) and the GPU PC (where short training
probes run) for the weight-space warm-start project. No code lives here.

- `requests/<id>.json` and `requests/<id>.md`: a probe request and the candidate starting weights (an "edits" text
  block), written by the laptop.
- `results/<id>.json`: the probe's numbers (losses, gradient norms, evaluation scores), written by the PC.

A probe returns numbers only, never trained weights. Nothing in a request is executed: the PC parses the edits block
as text.
