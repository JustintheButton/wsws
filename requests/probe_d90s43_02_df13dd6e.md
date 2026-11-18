Candidate B: random init + FiLM scales start at 1 + step embedding x3 + zero output layer.

```edits
base = random_init
# FiLM scale rows: scale = 1 + (random function of t) instead of a small random number
down_modules.0.0.cond_encoder.1.bias[0:256] += 1
down_modules.0.1.cond_encoder.1.bias[0:256] += 1
down_modules.1.0.cond_encoder.1.bias[0:512] += 1
down_modules.1.1.cond_encoder.1.bias[0:512] += 1
down_modules.2.0.cond_encoder.1.bias[0:1024] += 1
down_modules.2.1.cond_encoder.1.bias[0:1024] += 1
mid_modules.0.cond_encoder.1.bias[0:1024] += 1
mid_modules.1.cond_encoder.1.bias[0:1024] += 1
up_modules.0.0.cond_encoder.1.bias[0:512] += 1
up_modules.0.1.cond_encoder.1.bias[0:512] += 1
up_modules.1.0.cond_encoder.1.bias[0:256] += 1
up_modules.1.1.cond_encoder.1.bias[0:256] += 1
# step embedding three times larger: the step number modulates every block by ~15% from the start
diffusion_step_encoder.3.weight[:, :] *= 3
# output layer starts at zero: the network predicts zero noise, the loss starts at 312/352
final_conv.1.weight[:, :, :] = 0
final_conv.1.bias[:] = 0
```
