# Design: random initialization plus one exact "hold-still" denoising lane

## Strategy

The network starts from the usual random initialization (`base = random_init`). On top of it, 486 written numbers
(most of them fills that clear the fan-in of a few channels; about 2% of the entries change) wire one exact computation
through the U-Net, so that at step 0 the network is already a sensible denoiser:

    eps_hat[p, c] = kappa_c * (x[p, c] - sqrt(abar_t) * mu_c) / s

- `mu_c` is the prior mean of channel c: "nothing moves". For the 20 observation channels it is the current, known, clean
  observation (sequence step 1). For the 2 action channels it is the current pusher position re-expressed in the action
  scaling (a_x = 0.96713 p_x - 0.02685, a_y = 0.98374 p_y + 0.01626, from the two min/max ranges).
- `s` is the standard deviation of the residual `x - sqrt(abar_t) mu`, measured by the GroupNorm of the last block.
  If the scene does not move, the residual is exactly `sqrt(1 - abar_t) * eps`, and dividing it by its own measured
  standard deviation returns `eps` without the network having to know the noise level.
- `kappa` = 1.0 for the keypoint channels, 0.9 for the pusher and action channels.

Everything else stays random and learns the correction to this prior, i.e. how the pusher and the block actually move.

Measured on the probes (2 probe seeds, same seeds for both starts):

| | this start | random initialization |
|---|---|---|
| loss of the first training step | 0.091 / 0.088 | 1.028 / 1.000 |
| train loss, epochs 22-25 | 0.0129 / 0.0128 | 0.0267 / 0.0275 |
| train loss, epochs 72-75 | 0.0062 / 0.0061 | 0.0117 / 0.0115 |
| validation loss, epochs 72-75 | 0.0092 / 0.0093 | 0.0127 / 0.0127 |
| action error, epochs 67-71 (px^2) | 1422 / 1354 | 2869 / 2285 |
| score after epoch 1 (50 test episodes) | 0.118 / 0.123 | 0.124 / 0.139 |
| score after epoch 25 | 0.247 / 0.335 | 0.184 / 0.231 |
| score after epoch 75 | 0.942 / 0.866 | 0.381 / 0.419 |

The plateau of the random initialization (loss near 1 for the first 6 epochs) is skipped, and the lead grows rather
than shrinks over the first 75 epochs. The probes say nothing about the end of the 5,000-epoch run.

## What the channels compute

1. Level 0 (16 steps), channels 0..21 of down 0.0 and 0.1: `x` itself (identity through the 1x1 residual convolution).
2. Downsample 0 packs the 16 steps into 8 positions without loss: channels 0..21 = x at even steps (E), channels 22..43 =
   x at odd steps (O). They are carried unchanged through down 1.0 / 1.1 into the level-1 skip connection. (The level-0
   skip of this U-Net is never used, so the per-step copy of x has to go through the level-1 skip.)
3. Downsample 1 hands the observation part of O (steps 1, 5, 9, 13) to level 2 (channels 0..19) together with a
   constant-1 channel (channel 20, made by the bias).
4. Block down 2.0, first convolution, GroupNorm group 0 (channels 0..127): pre-activation = content at position i-1,
   minus 16 at positions i >= 2. The "-16 at i >= 2" is the constant-1 channel seen through the kernel tap two positions
   to the left: zero padding makes it 0 at positions 0 and 1, which is how the network knows where the known steps are.
   This pattern fixes the group statistics (mean -8, std 8); GroupNorm weight 8 and bias -2 give 6 + content at
   positions 0, 1 and -10 + content at positions 2, 3, where Mish is ~0. So only the clean current observation survives
   (at position 1), on 20 channels, next to a reference channel (20) with the same pattern and no content.
5. The FiLM of that block multiplies these 21 channels by sqrt(abar_t).
6. Block down 2.0, second convolution: subtracts the reference and copies position 1 to all 4 positions: channels 2..21 =
   sqrt(abar_t) * observation, channels 0, 1 = sqrt(abar_t) * (pusher position in the action scaling), channel 22 =
   reference. The group statistics are pinned by 64 constant channels (+8 / -8, GroupNorm weight 0, so they output
   nothing); the lanes sit at 6 + value, in the linear range of Mish, and the residual bias takes the 6 away.
7. Up path: the residual convolution of up 0.0 reads these lanes from the level-2 skip (lane minus reference); upsample 0
   copies them to the 8 positions; the residual convolution of up 1.0 forms E - prior and O - prior (44 channels);
   upsample 1 interleaves them back to 16 steps: channels 0..21 = r = x - sqrt(abar_t) * mu.
8. Last block, GroupNorm group 0 (channels 0..31): r, with the pusher and action channels multiplied by 3 so that their
   larger prior error dominates the pooled variance (this keeps the gain conservative at small noise levels); GroupNorm
   divides by the standard deviation; an offset of 6 keeps Mish linear; two reference channels remove the offset and the
   group mean. Final 1x1 convolution: eps_hat_c = 2 * (lane - reference).

## How the denoising step number enters

Hidden unit 0 of the step MLP reads the sinusoid frequencies 57 and 58 (the two nearest to the frequency of the
squared-cosine schedule) and computes 6 + sqrt(abar_t) (error below 0.001 for all 100 steps); embedding entry 0 copies
it; the FiLM scale of the 21 gated channels of down 2.0 is Mish(entry 0) - 6 = sqrt(abar_t). The dependence of the
output gain on the noise level is not written through the step embedding: it comes from the GroupNorm of the last
block. All other FiLM rows start without reading embedding entry 0 (that column is cleared), so the random part of the
network sees the same step embedding as in the usual initialization.

## How the known observations enter

Through steps 3 to 6 above: the two known steps are found with the zero-padding edge at level 2 (length 4), the clean
current observation is gated out, scaled by sqrt(abar_t), broadcast to every position by one 5-tap convolution, and
then carried back up by the two transposed convolutions. The previous observation (step 0) is not used by the lane.

## What makes it trainable

- The base is the random initialization: about 98% of the entries are the usual random draw and train as usual.
- The lane uses the linear paths of the network (1x1 residual convolutions, the two down-sampling and the two
  transposed convolutions). On the lane channels the second GroupNorm weight of each residual block is 0, so the
  blocks add nothing to the lane at step 0 but can learn to (every such weight has a non-zero gradient).
- Only three GroupNorm groups are taken over (one in each convolution of down 2.0, one in the last block); the lane
  values are of order 1 everywhere they are visible to the random part (the offsets of 6 are removed inside the block).
- All output weights of the last block's random features start at 0, so the first-step output is the prior alone; the
  gradient reaches them at once.
- Nothing is frozen or saturated: the only gate (Mish at -10) sits on the noisy steps of 21 channels in one block.

```edits
base = random_init

# ---------------- step embedding: emb[0] = 6 + sqrt(alpha_bar_t) ----------------
# sqrt(alpha_bar_t) = 0.99968 cos(w t) - 0.028048 sin(w t), w = 0.0155833, written with sinusoid frequencies 57 and 58
diffusion_step_encoder.1.weight[0, :] = 0
diffusion_step_encoder.1.weight[0, 185] = 0.60781
diffusion_step_encoder.1.weight[0, 186] = 0.39187
diffusion_step_encoder.1.weight[0, 57] = -0.017053
diffusion_step_encoder.1.weight[0, 58] = -0.010995
diffusion_step_encoder.1.bias[0] = 6
diffusion_step_encoder.3.weight[:, 0] = 0
diffusion_step_encoder.3.weight[0, :] = 0
diffusion_step_encoder.3.weight[0, 0] = 1
diffusion_step_encoder.3.bias[0] = 0
# the random FiLM layers do not read the designed embedding entry at the start
mid_modules.0.cond_encoder.1.weight[:, 0] = 0
mid_modules.1.cond_encoder.1.weight[:, 0] = 0
up_modules.0.0.cond_encoder.1.weight[:, 0] = 0
up_modules.0.1.cond_encoder.1.weight[:, 0] = 0
up_modules.1.0.cond_encoder.1.weight[:, 0] = 0
up_modules.1.1.cond_encoder.1.weight[:, 0] = 0
down_modules.0.0.cond_encoder.1.weight[:, 0] = 0
down_modules.0.1.cond_encoder.1.weight[:, 0] = 0
down_modules.1.0.cond_encoder.1.weight[:, 0] = 0
down_modules.1.1.cond_encoder.1.weight[:, 0] = 0
down_modules.2.0.cond_encoder.1.weight[:, 0] = 0
down_modules.2.1.cond_encoder.1.weight[:, 0] = 0

# ---------------- level 0 (length 16): channels 0..21 carry x unchanged ----------------
down_modules.0.0.residual_conv.weight[0:22, :, 0] = 0
down_modules.0.0.residual_conv.weight[0, 0, 0] = 1
down_modules.0.0.residual_conv.weight[1, 1, 0] = 1
down_modules.0.0.residual_conv.weight[2, 2, 0] = 1
down_modules.0.0.residual_conv.weight[3, 3, 0] = 1
down_modules.0.0.residual_conv.weight[4, 4, 0] = 1
down_modules.0.0.residual_conv.weight[5, 5, 0] = 1
down_modules.0.0.residual_conv.weight[6, 6, 0] = 1
down_modules.0.0.residual_conv.weight[7, 7, 0] = 1
down_modules.0.0.residual_conv.weight[8, 8, 0] = 1
down_modules.0.0.residual_conv.weight[9, 9, 0] = 1
down_modules.0.0.residual_conv.weight[10, 10, 0] = 1
down_modules.0.0.residual_conv.weight[11, 11, 0] = 1
down_modules.0.0.residual_conv.weight[12, 12, 0] = 1
down_modules.0.0.residual_conv.weight[13, 13, 0] = 1
down_modules.0.0.residual_conv.weight[14, 14, 0] = 1
down_modules.0.0.residual_conv.weight[15, 15, 0] = 1
down_modules.0.0.residual_conv.weight[16, 16, 0] = 1
down_modules.0.0.residual_conv.weight[17, 17, 0] = 1
down_modules.0.0.residual_conv.weight[18, 18, 0] = 1
down_modules.0.0.residual_conv.weight[19, 19, 0] = 1
down_modules.0.0.residual_conv.weight[20, 20, 0] = 1
down_modules.0.0.residual_conv.weight[21, 21, 0] = 1
down_modules.0.0.residual_conv.bias[0:22] = 0
down_modules.0.0.blocks.1.block.1.weight[0:22] = 0
down_modules.0.1.blocks.1.block.1.weight[0:22] = 0

# ---------------- downsample 0: E (0..21) = x at even steps, O (22..43) = x at odd steps ----------------
down_modules.0.2.conv.weight[0:44, :, :] = 0
down_modules.0.2.conv.bias[0:44] = 0
down_modules.0.2.conv.weight[0, 0, 1] = 1
down_modules.0.2.conv.weight[1, 1, 1] = 1
down_modules.0.2.conv.weight[2, 2, 1] = 1
down_modules.0.2.conv.weight[3, 3, 1] = 1
down_modules.0.2.conv.weight[4, 4, 1] = 1
down_modules.0.2.conv.weight[5, 5, 1] = 1
down_modules.0.2.conv.weight[6, 6, 1] = 1
down_modules.0.2.conv.weight[7, 7, 1] = 1
down_modules.0.2.conv.weight[8, 8, 1] = 1
down_modules.0.2.conv.weight[9, 9, 1] = 1
down_modules.0.2.conv.weight[10, 10, 1] = 1
down_modules.0.2.conv.weight[11, 11, 1] = 1
down_modules.0.2.conv.weight[12, 12, 1] = 1
down_modules.0.2.conv.weight[13, 13, 1] = 1
down_modules.0.2.conv.weight[14, 14, 1] = 1
down_modules.0.2.conv.weight[15, 15, 1] = 1
down_modules.0.2.conv.weight[16, 16, 1] = 1
down_modules.0.2.conv.weight[17, 17, 1] = 1
down_modules.0.2.conv.weight[18, 18, 1] = 1
down_modules.0.2.conv.weight[19, 19, 1] = 1
down_modules.0.2.conv.weight[20, 20, 1] = 1
down_modules.0.2.conv.weight[21, 21, 1] = 1
down_modules.0.2.conv.weight[22, 0, 2] = 1
down_modules.0.2.conv.weight[23, 1, 2] = 1
down_modules.0.2.conv.weight[24, 2, 2] = 1
down_modules.0.2.conv.weight[25, 3, 2] = 1
down_modules.0.2.conv.weight[26, 4, 2] = 1
down_modules.0.2.conv.weight[27, 5, 2] = 1
down_modules.0.2.conv.weight[28, 6, 2] = 1
down_modules.0.2.conv.weight[29, 7, 2] = 1
down_modules.0.2.conv.weight[30, 8, 2] = 1
down_modules.0.2.conv.weight[31, 9, 2] = 1
down_modules.0.2.conv.weight[32, 10, 2] = 1
down_modules.0.2.conv.weight[33, 11, 2] = 1
down_modules.0.2.conv.weight[34, 12, 2] = 1
down_modules.0.2.conv.weight[35, 13, 2] = 1
down_modules.0.2.conv.weight[36, 14, 2] = 1
down_modules.0.2.conv.weight[37, 15, 2] = 1
down_modules.0.2.conv.weight[38, 16, 2] = 1
down_modules.0.2.conv.weight[39, 17, 2] = 1
down_modules.0.2.conv.weight[40, 18, 2] = 1
down_modules.0.2.conv.weight[41, 19, 2] = 1
down_modules.0.2.conv.weight[42, 20, 2] = 1
down_modules.0.2.conv.weight[43, 21, 2] = 1

# ---------------- level 1 (length 8): channels 0..43 carry E, O unchanged ----------------
down_modules.1.0.residual_conv.weight[0:44, :, 0] = 0
down_modules.1.0.residual_conv.weight[0, 0, 0] = 1
down_modules.1.0.residual_conv.weight[1, 1, 0] = 1
down_modules.1.0.residual_conv.weight[2, 2, 0] = 1
down_modules.1.0.residual_conv.weight[3, 3, 0] = 1
down_modules.1.0.residual_conv.weight[4, 4, 0] = 1
down_modules.1.0.residual_conv.weight[5, 5, 0] = 1
down_modules.1.0.residual_conv.weight[6, 6, 0] = 1
down_modules.1.0.residual_conv.weight[7, 7, 0] = 1
down_modules.1.0.residual_conv.weight[8, 8, 0] = 1
down_modules.1.0.residual_conv.weight[9, 9, 0] = 1
down_modules.1.0.residual_conv.weight[10, 10, 0] = 1
down_modules.1.0.residual_conv.weight[11, 11, 0] = 1
down_modules.1.0.residual_conv.weight[12, 12, 0] = 1
down_modules.1.0.residual_conv.weight[13, 13, 0] = 1
down_modules.1.0.residual_conv.weight[14, 14, 0] = 1
down_modules.1.0.residual_conv.weight[15, 15, 0] = 1
down_modules.1.0.residual_conv.weight[16, 16, 0] = 1
down_modules.1.0.residual_conv.weight[17, 17, 0] = 1
down_modules.1.0.residual_conv.weight[18, 18, 0] = 1
down_modules.1.0.residual_conv.weight[19, 19, 0] = 1
down_modules.1.0.residual_conv.weight[20, 20, 0] = 1
down_modules.1.0.residual_conv.weight[21, 21, 0] = 1
down_modules.1.0.residual_conv.weight[22, 22, 0] = 1
down_modules.1.0.residual_conv.weight[23, 23, 0] = 1
down_modules.1.0.residual_conv.weight[24, 24, 0] = 1
down_modules.1.0.residual_conv.weight[25, 25, 0] = 1
down_modules.1.0.residual_conv.weight[26, 26, 0] = 1
down_modules.1.0.residual_conv.weight[27, 27, 0] = 1
down_modules.1.0.residual_conv.weight[28, 28, 0] = 1
down_modules.1.0.residual_conv.weight[29, 29, 0] = 1
down_modules.1.0.residual_conv.weight[30, 30, 0] = 1
down_modules.1.0.residual_conv.weight[31, 31, 0] = 1
down_modules.1.0.residual_conv.weight[32, 32, 0] = 1
down_modules.1.0.residual_conv.weight[33, 33, 0] = 1
down_modules.1.0.residual_conv.weight[34, 34, 0] = 1
down_modules.1.0.residual_conv.weight[35, 35, 0] = 1
down_modules.1.0.residual_conv.weight[36, 36, 0] = 1
down_modules.1.0.residual_conv.weight[37, 37, 0] = 1
down_modules.1.0.residual_conv.weight[38, 38, 0] = 1
down_modules.1.0.residual_conv.weight[39, 39, 0] = 1
down_modules.1.0.residual_conv.weight[40, 40, 0] = 1
down_modules.1.0.residual_conv.weight[41, 41, 0] = 1
down_modules.1.0.residual_conv.weight[42, 42, 0] = 1
down_modules.1.0.residual_conv.weight[43, 43, 0] = 1
down_modules.1.0.residual_conv.bias[0:44] = 0
down_modules.1.0.blocks.1.block.1.weight[0:44] = 0
down_modules.1.1.blocks.1.block.1.weight[0:44] = 0

# ---------------- downsample 1: channels 0..19 = observation part of O at steps 1, 5, 9, 13; channel 20 = constant 1 ----------------
down_modules.1.2.conv.weight[0:21, :, :] = 0
down_modules.1.2.conv.bias[0:20] = 0
down_modules.1.2.conv.bias[20] = 1
down_modules.1.2.conv.weight[0, 24, 1] = 1
down_modules.1.2.conv.weight[1, 25, 1] = 1
down_modules.1.2.conv.weight[2, 26, 1] = 1
down_modules.1.2.conv.weight[3, 27, 1] = 1
down_modules.1.2.conv.weight[4, 28, 1] = 1
down_modules.1.2.conv.weight[5, 29, 1] = 1
down_modules.1.2.conv.weight[6, 30, 1] = 1
down_modules.1.2.conv.weight[7, 31, 1] = 1
down_modules.1.2.conv.weight[8, 32, 1] = 1
down_modules.1.2.conv.weight[9, 33, 1] = 1
down_modules.1.2.conv.weight[10, 34, 1] = 1
down_modules.1.2.conv.weight[11, 35, 1] = 1
down_modules.1.2.conv.weight[12, 36, 1] = 1
down_modules.1.2.conv.weight[13, 37, 1] = 1
down_modules.1.2.conv.weight[14, 38, 1] = 1
down_modules.1.2.conv.weight[15, 39, 1] = 1
down_modules.1.2.conv.weight[16, 40, 1] = 1
down_modules.1.2.conv.weight[17, 41, 1] = 1
down_modules.1.2.conv.weight[18, 42, 1] = 1
down_modules.1.2.conv.weight[19, 43, 1] = 1

# ---------------- level 2 (length 4), block down 2.0: gate the clean current observation, scale by sqrt(abar), broadcast ----------------
# first conv, GroupNorm group 0 (channels 0..127): pre-activation = content(i-1) - 16 [i >= 2]
down_modules.2.0.blocks.0.block.0.weight[0:128, :, :] = 0
down_modules.2.0.blocks.0.block.0.bias[0:128] = 0
down_modules.2.0.blocks.0.block.0.weight[0:128, 20, 0] = -16
down_modules.2.0.blocks.0.block.0.weight[0, 0, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[1, 1, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[2, 2, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[3, 3, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[4, 4, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[5, 5, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[6, 6, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[7, 7, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[8, 8, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[9, 9, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[10, 10, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[11, 11, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[12, 12, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[13, 13, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[14, 14, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[15, 15, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[16, 16, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[17, 17, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[18, 18, 1] = 1
down_modules.2.0.blocks.0.block.0.weight[19, 19, 1] = 1
# GroupNorm: group mean -8, std 8 -> 6 + content at i = 0, 1 and -10 + content at i = 2, 3 (Mish closes the gate)
down_modules.2.0.blocks.0.block.1.weight[0:21] = 8
down_modules.2.0.blocks.0.block.1.weight[21:128] = 0
down_modules.2.0.blocks.0.block.1.bias[0:21] = -2
# FiLM: scale = sqrt(abar_t), bias = 0 on channels 0..20
down_modules.2.0.cond_encoder.1.weight[0:21, :] = 0
down_modules.2.0.cond_encoder.1.weight[0:21, 0] = 1
down_modules.2.0.cond_encoder.1.bias[0:21] = -6
down_modules.2.0.cond_encoder.1.weight[1024:1045, :] = 0
down_modules.2.0.cond_encoder.1.bias[1024:1045] = 0
# second conv, group 0: channels 0..21 = sqrt(abar) * prior mean of x-channel c at all 4 positions, 22 = reference, 64..127 = +-8 pins
down_modules.2.0.blocks.1.block.0.weight[0:128, :, :] = 0
down_modules.2.0.blocks.1.block.0.bias[0:64] = 0
down_modules.2.0.blocks.1.block.0.bias[64:96] = 8
down_modules.2.0.blocks.1.block.0.bias[96:128] = -8
down_modules.2.0.blocks.1.block.0.weight[2, 0, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[3, 1, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[4, 2, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[5, 3, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[6, 4, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[7, 5, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[8, 6, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[9, 7, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[10, 8, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[11, 9, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[12, 10, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[13, 11, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[14, 12, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[15, 13, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[16, 14, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[17, 15, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[18, 16, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[19, 17, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[20, 18, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[21, 19, 0:4] = 1
down_modules.2.0.blocks.1.block.0.weight[2:22, 20, 0:4] = -1
# action prior = pusher position re-expressed in the action scaling: 0.96713 px - 0.02685, 0.98374 py + 0.01626
down_modules.2.0.blocks.1.block.0.weight[0, 18, 0:4] = 0.96713
down_modules.2.0.blocks.1.block.0.weight[0, 20, :] = [-0.971605, -0.96713, -0.971605, -0.96713, 0]
down_modules.2.0.blocks.1.block.0.weight[1, 19, 0:4] = 0.98374
down_modules.2.0.blocks.1.block.0.weight[1, 20, :] = [-0.98103, -0.98374, -0.98103, -0.98374, 0]
down_modules.2.0.blocks.1.block.1.weight[0:23] = 5.6569
down_modules.2.0.blocks.1.block.1.weight[23:128] = 0
down_modules.2.0.blocks.1.block.1.bias[0:23] = 6
down_modules.2.0.residual_conv.weight[0:23, :, 0] = 0
down_modules.2.0.residual_conv.bias[0:23] = -6
down_modules.2.1.blocks.1.block.1.weight[0:23] = 0

# ---------------- up 0 (length 4): channels 0..21 = sqrt(abar) * prior mean (lane minus reference), taken from the skip ----------------
up_modules.0.0.residual_conv.weight[0:22, :, 0] = 0
up_modules.0.0.residual_conv.weight[0, 1024, 0] = 1
up_modules.0.0.residual_conv.weight[1, 1025, 0] = 1
up_modules.0.0.residual_conv.weight[2, 1026, 0] = 1
up_modules.0.0.residual_conv.weight[3, 1027, 0] = 1
up_modules.0.0.residual_conv.weight[4, 1028, 0] = 1
up_modules.0.0.residual_conv.weight[5, 1029, 0] = 1
up_modules.0.0.residual_conv.weight[6, 1030, 0] = 1
up_modules.0.0.residual_conv.weight[7, 1031, 0] = 1
up_modules.0.0.residual_conv.weight[8, 1032, 0] = 1
up_modules.0.0.residual_conv.weight[9, 1033, 0] = 1
up_modules.0.0.residual_conv.weight[10, 1034, 0] = 1
up_modules.0.0.residual_conv.weight[11, 1035, 0] = 1
up_modules.0.0.residual_conv.weight[12, 1036, 0] = 1
up_modules.0.0.residual_conv.weight[13, 1037, 0] = 1
up_modules.0.0.residual_conv.weight[14, 1038, 0] = 1
up_modules.0.0.residual_conv.weight[15, 1039, 0] = 1
up_modules.0.0.residual_conv.weight[16, 1040, 0] = 1
up_modules.0.0.residual_conv.weight[17, 1041, 0] = 1
up_modules.0.0.residual_conv.weight[18, 1042, 0] = 1
up_modules.0.0.residual_conv.weight[19, 1043, 0] = 1
up_modules.0.0.residual_conv.weight[20, 1044, 0] = 1
up_modules.0.0.residual_conv.weight[21, 1045, 0] = 1
up_modules.0.0.residual_conv.weight[0:22, 1046, 0] = -1
up_modules.0.0.residual_conv.bias[0:22] = 0
up_modules.0.0.blocks.1.block.1.weight[0:22] = 0
up_modules.0.1.blocks.1.block.1.weight[0:22] = 0
# upsample 0: copy to all 8 positions
up_modules.0.2.conv.weight[:, 0:22, :] = 0
up_modules.0.2.conv.bias[0:22] = 0
up_modules.0.2.conv.weight[0, 0, 1:3] = 1
up_modules.0.2.conv.weight[1, 1, 1:3] = 1
up_modules.0.2.conv.weight[2, 2, 1:3] = 1
up_modules.0.2.conv.weight[3, 3, 1:3] = 1
up_modules.0.2.conv.weight[4, 4, 1:3] = 1
up_modules.0.2.conv.weight[5, 5, 1:3] = 1
up_modules.0.2.conv.weight[6, 6, 1:3] = 1
up_modules.0.2.conv.weight[7, 7, 1:3] = 1
up_modules.0.2.conv.weight[8, 8, 1:3] = 1
up_modules.0.2.conv.weight[9, 9, 1:3] = 1
up_modules.0.2.conv.weight[10, 10, 1:3] = 1
up_modules.0.2.conv.weight[11, 11, 1:3] = 1
up_modules.0.2.conv.weight[12, 12, 1:3] = 1
up_modules.0.2.conv.weight[13, 13, 1:3] = 1
up_modules.0.2.conv.weight[14, 14, 1:3] = 1
up_modules.0.2.conv.weight[15, 15, 1:3] = 1
up_modules.0.2.conv.weight[16, 16, 1:3] = 1
up_modules.0.2.conv.weight[17, 17, 1:3] = 1
up_modules.0.2.conv.weight[18, 18, 1:3] = 1
up_modules.0.2.conv.weight[19, 19, 1:3] = 1
up_modules.0.2.conv.weight[20, 20, 1:3] = 1
up_modules.0.2.conv.weight[21, 21, 1:3] = 1

# ---------------- up 1 (length 8): channels 0..21 = E - prior, 22..43 = O - prior ----------------
up_modules.1.0.residual_conv.weight[0:44, :, 0] = 0
up_modules.1.0.residual_conv.bias[0:44] = 0
up_modules.1.0.residual_conv.weight[0, 0, 0] = -1
up_modules.1.0.residual_conv.weight[1, 1, 0] = -1
up_modules.1.0.residual_conv.weight[2, 2, 0] = -1
up_modules.1.0.residual_conv.weight[3, 3, 0] = -1
up_modules.1.0.residual_conv.weight[4, 4, 0] = -1
up_modules.1.0.residual_conv.weight[5, 5, 0] = -1
up_modules.1.0.residual_conv.weight[6, 6, 0] = -1
up_modules.1.0.residual_conv.weight[7, 7, 0] = -1
up_modules.1.0.residual_conv.weight[8, 8, 0] = -1
up_modules.1.0.residual_conv.weight[9, 9, 0] = -1
up_modules.1.0.residual_conv.weight[10, 10, 0] = -1
up_modules.1.0.residual_conv.weight[11, 11, 0] = -1
up_modules.1.0.residual_conv.weight[12, 12, 0] = -1
up_modules.1.0.residual_conv.weight[13, 13, 0] = -1
up_modules.1.0.residual_conv.weight[14, 14, 0] = -1
up_modules.1.0.residual_conv.weight[15, 15, 0] = -1
up_modules.1.0.residual_conv.weight[16, 16, 0] = -1
up_modules.1.0.residual_conv.weight[17, 17, 0] = -1
up_modules.1.0.residual_conv.weight[18, 18, 0] = -1
up_modules.1.0.residual_conv.weight[19, 19, 0] = -1
up_modules.1.0.residual_conv.weight[20, 20, 0] = -1
up_modules.1.0.residual_conv.weight[21, 21, 0] = -1
up_modules.1.0.residual_conv.weight[0, 512, 0] = 1
up_modules.1.0.residual_conv.weight[1, 513, 0] = 1
up_modules.1.0.residual_conv.weight[2, 514, 0] = 1
up_modules.1.0.residual_conv.weight[3, 515, 0] = 1
up_modules.1.0.residual_conv.weight[4, 516, 0] = 1
up_modules.1.0.residual_conv.weight[5, 517, 0] = 1
up_modules.1.0.residual_conv.weight[6, 518, 0] = 1
up_modules.1.0.residual_conv.weight[7, 519, 0] = 1
up_modules.1.0.residual_conv.weight[8, 520, 0] = 1
up_modules.1.0.residual_conv.weight[9, 521, 0] = 1
up_modules.1.0.residual_conv.weight[10, 522, 0] = 1
up_modules.1.0.residual_conv.weight[11, 523, 0] = 1
up_modules.1.0.residual_conv.weight[12, 524, 0] = 1
up_modules.1.0.residual_conv.weight[13, 525, 0] = 1
up_modules.1.0.residual_conv.weight[14, 526, 0] = 1
up_modules.1.0.residual_conv.weight[15, 527, 0] = 1
up_modules.1.0.residual_conv.weight[16, 528, 0] = 1
up_modules.1.0.residual_conv.weight[17, 529, 0] = 1
up_modules.1.0.residual_conv.weight[18, 530, 0] = 1
up_modules.1.0.residual_conv.weight[19, 531, 0] = 1
up_modules.1.0.residual_conv.weight[20, 532, 0] = 1
up_modules.1.0.residual_conv.weight[21, 533, 0] = 1
up_modules.1.0.residual_conv.weight[22, 0, 0] = -1
up_modules.1.0.residual_conv.weight[23, 1, 0] = -1
up_modules.1.0.residual_conv.weight[24, 2, 0] = -1
up_modules.1.0.residual_conv.weight[25, 3, 0] = -1
up_modules.1.0.residual_conv.weight[26, 4, 0] = -1
up_modules.1.0.residual_conv.weight[27, 5, 0] = -1
up_modules.1.0.residual_conv.weight[28, 6, 0] = -1
up_modules.1.0.residual_conv.weight[29, 7, 0] = -1
up_modules.1.0.residual_conv.weight[30, 8, 0] = -1
up_modules.1.0.residual_conv.weight[31, 9, 0] = -1
up_modules.1.0.residual_conv.weight[32, 10, 0] = -1
up_modules.1.0.residual_conv.weight[33, 11, 0] = -1
up_modules.1.0.residual_conv.weight[34, 12, 0] = -1
up_modules.1.0.residual_conv.weight[35, 13, 0] = -1
up_modules.1.0.residual_conv.weight[36, 14, 0] = -1
up_modules.1.0.residual_conv.weight[37, 15, 0] = -1
up_modules.1.0.residual_conv.weight[38, 16, 0] = -1
up_modules.1.0.residual_conv.weight[39, 17, 0] = -1
up_modules.1.0.residual_conv.weight[40, 18, 0] = -1
up_modules.1.0.residual_conv.weight[41, 19, 0] = -1
up_modules.1.0.residual_conv.weight[42, 20, 0] = -1
up_modules.1.0.residual_conv.weight[43, 21, 0] = -1
up_modules.1.0.residual_conv.weight[22, 534, 0] = 1
up_modules.1.0.residual_conv.weight[23, 535, 0] = 1
up_modules.1.0.residual_conv.weight[24, 536, 0] = 1
up_modules.1.0.residual_conv.weight[25, 537, 0] = 1
up_modules.1.0.residual_conv.weight[26, 538, 0] = 1
up_modules.1.0.residual_conv.weight[27, 539, 0] = 1
up_modules.1.0.residual_conv.weight[28, 540, 0] = 1
up_modules.1.0.residual_conv.weight[29, 541, 0] = 1
up_modules.1.0.residual_conv.weight[30, 542, 0] = 1
up_modules.1.0.residual_conv.weight[31, 543, 0] = 1
up_modules.1.0.residual_conv.weight[32, 544, 0] = 1
up_modules.1.0.residual_conv.weight[33, 545, 0] = 1
up_modules.1.0.residual_conv.weight[34, 546, 0] = 1
up_modules.1.0.residual_conv.weight[35, 547, 0] = 1
up_modules.1.0.residual_conv.weight[36, 548, 0] = 1
up_modules.1.0.residual_conv.weight[37, 549, 0] = 1
up_modules.1.0.residual_conv.weight[38, 550, 0] = 1
up_modules.1.0.residual_conv.weight[39, 551, 0] = 1
up_modules.1.0.residual_conv.weight[40, 552, 0] = 1
up_modules.1.0.residual_conv.weight[41, 553, 0] = 1
up_modules.1.0.residual_conv.weight[42, 554, 0] = 1
up_modules.1.0.residual_conv.weight[43, 555, 0] = 1
up_modules.1.0.blocks.1.block.1.weight[0:44] = 0
up_modules.1.1.blocks.1.block.1.weight[0:44] = 0
# upsample 1: interleave back to 16 steps: channels 0..21 = r = x - sqrt(abar) * prior
up_modules.1.2.conv.weight[:, 0:22, :] = 0
up_modules.1.2.conv.bias[0:22] = 0
up_modules.1.2.conv.weight[0, 0, 1] = 1
up_modules.1.2.conv.weight[1, 1, 1] = 1
up_modules.1.2.conv.weight[2, 2, 1] = 1
up_modules.1.2.conv.weight[3, 3, 1] = 1
up_modules.1.2.conv.weight[4, 4, 1] = 1
up_modules.1.2.conv.weight[5, 5, 1] = 1
up_modules.1.2.conv.weight[6, 6, 1] = 1
up_modules.1.2.conv.weight[7, 7, 1] = 1
up_modules.1.2.conv.weight[8, 8, 1] = 1
up_modules.1.2.conv.weight[9, 9, 1] = 1
up_modules.1.2.conv.weight[10, 10, 1] = 1
up_modules.1.2.conv.weight[11, 11, 1] = 1
up_modules.1.2.conv.weight[12, 12, 1] = 1
up_modules.1.2.conv.weight[13, 13, 1] = 1
up_modules.1.2.conv.weight[14, 14, 1] = 1
up_modules.1.2.conv.weight[15, 15, 1] = 1
up_modules.1.2.conv.weight[16, 16, 1] = 1
up_modules.1.2.conv.weight[17, 17, 1] = 1
up_modules.1.2.conv.weight[18, 18, 1] = 1
up_modules.1.2.conv.weight[19, 19, 1] = 1
up_modules.1.2.conv.weight[20, 20, 1] = 1
up_modules.1.2.conv.weight[21, 21, 1] = 1
up_modules.1.2.conv.weight[22, 0, 2] = 1
up_modules.1.2.conv.weight[23, 1, 2] = 1
up_modules.1.2.conv.weight[24, 2, 2] = 1
up_modules.1.2.conv.weight[25, 3, 2] = 1
up_modules.1.2.conv.weight[26, 4, 2] = 1
up_modules.1.2.conv.weight[27, 5, 2] = 1
up_modules.1.2.conv.weight[28, 6, 2] = 1
up_modules.1.2.conv.weight[29, 7, 2] = 1
up_modules.1.2.conv.weight[30, 8, 2] = 1
up_modules.1.2.conv.weight[31, 9, 2] = 1
up_modules.1.2.conv.weight[32, 10, 2] = 1
up_modules.1.2.conv.weight[33, 11, 2] = 1
up_modules.1.2.conv.weight[34, 12, 2] = 1
up_modules.1.2.conv.weight[35, 13, 2] = 1
up_modules.1.2.conv.weight[36, 14, 2] = 1
up_modules.1.2.conv.weight[37, 15, 2] = 1
up_modules.1.2.conv.weight[38, 16, 2] = 1
up_modules.1.2.conv.weight[39, 17, 2] = 1
up_modules.1.2.conv.weight[40, 18, 2] = 1
up_modules.1.2.conv.weight[41, 19, 2] = 1
up_modules.1.2.conv.weight[42, 20, 2] = 1
up_modules.1.2.conv.weight[43, 21, 2] = 1

# ---------------- final block, GroupNorm group 0 (channels 0..31): normalize r to unit noise ----------------
final_conv.0.block.0.weight[0:32, :, :] = 0
final_conv.0.block.0.bias[0:32] = 0
final_conv.0.block.0.weight[0, 0, 2] = 3
final_conv.0.block.0.weight[1, 1, 2] = 3
final_conv.0.block.0.weight[2, 2, 2] = 1
final_conv.0.block.0.weight[3, 3, 2] = 1
final_conv.0.block.0.weight[4, 4, 2] = 1
final_conv.0.block.0.weight[5, 5, 2] = 1
final_conv.0.block.0.weight[6, 6, 2] = 1
final_conv.0.block.0.weight[7, 7, 2] = 1
final_conv.0.block.0.weight[8, 8, 2] = 1
final_conv.0.block.0.weight[9, 9, 2] = 1
final_conv.0.block.0.weight[10, 10, 2] = 1
final_conv.0.block.0.weight[11, 11, 2] = 1
final_conv.0.block.0.weight[12, 12, 2] = 1
final_conv.0.block.0.weight[13, 13, 2] = 1
final_conv.0.block.0.weight[14, 14, 2] = 1
final_conv.0.block.0.weight[15, 15, 2] = 1
final_conv.0.block.0.weight[16, 16, 2] = 1
final_conv.0.block.0.weight[17, 17, 2] = 1
final_conv.0.block.0.weight[18, 18, 2] = 1
final_conv.0.block.0.weight[19, 19, 2] = 1
final_conv.0.block.0.weight[20, 20, 2] = 3
final_conv.0.block.0.weight[21, 21, 2] = 3
final_conv.0.block.1.weight[0:2] = 0.188
final_conv.0.block.1.weight[2:20] = 0.626
final_conv.0.block.1.weight[20:22] = 0.188
final_conv.0.block.1.weight[22] = 0.626
final_conv.0.block.1.weight[23] = 0.188
final_conv.0.block.1.weight[24:32] = 0
final_conv.0.block.1.bias[0:24] = 6
# output: 2 * (lane - reference); every other feature of the final block starts with output weight 0
final_conv.1.weight[:, :, 0] = 0
final_conv.1.bias[:] = 0
final_conv.1.weight[0, 0, 0] = 2
final_conv.1.weight[1, 1, 0] = 2
final_conv.1.weight[2, 2, 0] = 2
final_conv.1.weight[3, 3, 0] = 2
final_conv.1.weight[4, 4, 0] = 2
final_conv.1.weight[5, 5, 0] = 2
final_conv.1.weight[6, 6, 0] = 2
final_conv.1.weight[7, 7, 0] = 2
final_conv.1.weight[8, 8, 0] = 2
final_conv.1.weight[9, 9, 0] = 2
final_conv.1.weight[10, 10, 0] = 2
final_conv.1.weight[11, 11, 0] = 2
final_conv.1.weight[12, 12, 0] = 2
final_conv.1.weight[13, 13, 0] = 2
final_conv.1.weight[14, 14, 0] = 2
final_conv.1.weight[15, 15, 0] = 2
final_conv.1.weight[16, 16, 0] = 2
final_conv.1.weight[17, 17, 0] = 2
final_conv.1.weight[18, 18, 0] = 2
final_conv.1.weight[19, 19, 0] = 2
final_conv.1.weight[20, 20, 0] = 2
final_conv.1.weight[21, 21, 0] = 2
final_conv.1.weight[2:20, 22, 0] = -2
final_conv.1.weight[0:2, 23, 0] = -2
final_conv.1.weight[20:22, 23, 0] = -2
```
