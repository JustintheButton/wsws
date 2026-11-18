Candidate H: candidate G with every convolution scale halved again (per-entry std about 0.002).

```edits
base = random_init
# FiLM scale rows: scale = 1 + (random function of t)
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
# step embedding three times larger
diffusion_step_encoder.3.weight[:, :] *= 3
# output layer starts at zero
final_conv.1.weight[:, :, :] = 0
final_conv.1.bias[:] = 0
# convolutions followed by GroupNorm: weight and bias scaled (the GroupNorm output is unchanged)
down_modules.0.0.blocks.0.block.0.weight[:, :, :] *= 0.035
down_modules.0.0.blocks.0.block.0.bias[:] *= 0.035
down_modules.0.0.blocks.1.block.0.weight[:, :, :] *= 0.125
down_modules.0.0.blocks.1.block.0.bias[:] *= 0.125
down_modules.0.1.blocks.0.block.0.weight[:, :, :] *= 0.125
down_modules.0.1.blocks.0.block.0.bias[:] *= 0.125
down_modules.0.1.blocks.1.block.0.weight[:, :, :] *= 0.125
down_modules.0.1.blocks.1.block.0.bias[:] *= 0.125
down_modules.1.0.blocks.0.block.0.weight[:, :, :] *= 0.125
down_modules.1.0.blocks.0.block.0.bias[:] *= 0.125
down_modules.1.0.blocks.1.block.0.weight[:, :, :] *= 0.175
down_modules.1.0.blocks.1.block.0.bias[:] *= 0.175
down_modules.1.1.blocks.0.block.0.weight[:, :, :] *= 0.175
down_modules.1.1.blocks.0.block.0.bias[:] *= 0.175
down_modules.1.1.blocks.1.block.0.weight[:, :, :] *= 0.175
down_modules.1.1.blocks.1.block.0.bias[:] *= 0.175
down_modules.2.0.blocks.0.block.0.weight[:, :, :] *= 0.175
down_modules.2.0.blocks.0.block.0.bias[:] *= 0.175
down_modules.2.0.blocks.1.block.0.weight[:, :, :] *= 0.25
down_modules.2.0.blocks.1.block.0.bias[:] *= 0.25
down_modules.2.1.blocks.0.block.0.weight[:, :, :] *= 0.25
down_modules.2.1.blocks.0.block.0.bias[:] *= 0.25
down_modules.2.1.blocks.1.block.0.weight[:, :, :] *= 0.25
down_modules.2.1.blocks.1.block.0.bias[:] *= 0.25
mid_modules.0.blocks.0.block.0.weight[:, :, :] *= 0.25
mid_modules.0.blocks.0.block.0.bias[:] *= 0.25
mid_modules.0.blocks.1.block.0.weight[:, :, :] *= 0.25
mid_modules.0.blocks.1.block.0.bias[:] *= 0.25
mid_modules.1.blocks.0.block.0.weight[:, :, :] *= 0.25
mid_modules.1.blocks.0.block.0.bias[:] *= 0.25
mid_modules.1.blocks.1.block.0.weight[:, :, :] *= 0.25
mid_modules.1.blocks.1.block.0.bias[:] *= 0.25
up_modules.0.0.blocks.0.block.0.weight[:, :, :] *= 0.35
up_modules.0.0.blocks.0.block.0.bias[:] *= 0.35
up_modules.0.0.blocks.1.block.0.weight[:, :, :] *= 0.175
up_modules.0.0.blocks.1.block.0.bias[:] *= 0.175
up_modules.0.1.blocks.0.block.0.weight[:, :, :] *= 0.175
up_modules.0.1.blocks.0.block.0.bias[:] *= 0.175
up_modules.0.1.blocks.1.block.0.weight[:, :, :] *= 0.175
up_modules.0.1.blocks.1.block.0.bias[:] *= 0.175
up_modules.1.0.blocks.0.block.0.weight[:, :, :] *= 0.25
up_modules.1.0.blocks.0.block.0.bias[:] *= 0.25
up_modules.1.0.blocks.1.block.0.weight[:, :, :] *= 0.125
up_modules.1.0.blocks.1.block.0.bias[:] *= 0.125
up_modules.1.1.blocks.0.block.0.weight[:, :, :] *= 0.125
up_modules.1.1.blocks.0.block.0.bias[:] *= 0.125
up_modules.1.1.blocks.1.block.0.weight[:, :, :] *= 0.125
up_modules.1.1.blocks.1.block.0.bias[:] *= 0.125
final_conv.0.block.0.weight[:, :, :] *= 0.125
final_conv.0.block.0.bias[:] *= 0.125
```
