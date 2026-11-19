# Design

**Strategy.** A hand-wired two-waypoint pushing controller. Each 8-action chunk commands the pusher to a point behind the block for 4 steps, then to a point near the goal for 4 steps.

- `c` is the block centroid (mean of the 9 keypoints, which is linear in the observation).
- `g` = (227.56, 284.52) px is the same centroid at the goal pose.
- `u` is a soft unit vector along `g - c`; it shrinks to 0 when the block is within about 30 px of the goal.
- Actions 1..4: `W1 = c - 110 px * u` (stand-off point on the far side of the block from the goal).
- Actions 5..8: `W2 = g - 60 px * u` (push through toward the goal).

Only translation of the block is controlled, not its angle. The plan relies on repeated passes through the goal at varying orientations to pick up coverage.

**How the denoising step enters.** It does not. `diffusion_step_encoder` stays zero, so every FiLM is a constant taken from the `cond_encoder` bias. The network outputs `eps = 39.8 * (x_action - A)` on the two action channels and 0 elsewhere. Since `1/sqrt(1 - alpha_bar[0])` is about 39.8, the last DDPM step (t = 0, where x = clamp(x0)) returns x0 = A exactly, whatever the earlier steps did; x0 is clamped throughout, so earlier steps stay bounded.

**How the known observations enter.** Only the current observation (sequence step 1) is used.

1. `down_modules.0.0.residual_conv` (linear, 1x1) builds per-position features: action x, action y, `(g - c)/6 px` (2 channels), `c` in action-scaled coordinates (2 channels), and a constant 1.
2. The stride-2 downsample splits the action into even/odd channels and picks the features at odd positions, so level-1 position j = 0 holds the current observation.
3. Zero padding gives a position gate: the constant-1 channel read at offset -1 is 0 only at j = 0, and a -60 bias on it switches every unit off at the noisy future positions.

**What the channels compute.**

- **L3** (`down_modules.1.0.blocks.0`): 16 directions `e_k` at 22.5 degree spacing, each with a pair `Mish(z_k + 3)`, `Mish(z_k - 3)` where `z_k = e_k . (g - c) / 6 px`. Their difference is a 0..6 soft step, and `sum_k e_k * step_k / 30.5` gives `u`. Twin channels `Mish(20 +/- c)` carry the centroid linearly.
- **L4** (`down_modules.1.0.blocks.1`): twin linear units `20 +/- W1` at j = 0 (same-position tap) and `20 +/- W2` at j = 2 (tap j-2).
- **Route to the output**: skip connection, then `up_modules.1.0.residual_conv` (takes twin differences), then the transposed conv (taps 2 and 3 write W1 to positions 1, 2 and W2 to positions 5, 6), then the final conv (taps p and p-2 extend these to positions 1..4 and 5..8 and subtract them from x), then the 1x1 conv with gain 39.8.

**GroupNorm.** Each used group has two channels with bias +/-B that fix the group std at 10000 (GN weight 10000 gives unit gain). Signals are arranged in sign-symmetric sets or twins, plus one balance channel, so the group mean is exactly 0. Linear units sit at offset 20 or 30, where Mish is the identity, and twin differences cancel the offsets.

Level 2 and all other blocks stay zero. This was written without any way to run it, so the arithmetic and the control law are untested.

```edits
# ---- level 0: linear features (residual 1x1 conv) ----
down_modules.0.0.residual_conv.weight[0, 0, 0] = 1
down_modules.0.0.residual_conv.weight[1, 1, 0] = 1
down_modules.0.0.residual_conv.weight[2, 2:20:2, 0] = [-3.698, -4.078, -3.891, -3.109, -4.230, -3.315, -3.461, -3.148, -3.523]
down_modules.0.0.residual_conv.weight[3, 3:21:2, 0] = [-3.569, -4.166, -3.966, -3.045, -4.203, -3.360, -3.462, -3.109, -3.634]
down_modules.0.0.residual_conv.weight[4, 2:20:2, 0] = [0.08893, 0.09806, 0.09356, 0.07477, 0.10171, 0.07971, 0.08323, 0.07571, 0.08473]
down_modules.0.0.residual_conv.weight[5, 3:21:2, 0] = [0.08811, 0.10286, 0.09792, 0.07519, 0.10377, 0.08297, 0.08548, 0.07677, 0.08974]
down_modules.0.0.residual_conv.bias[2:7] = [-3.3557, -1.8235, -0.05533, 0.11301, 1]
# ---- downsample 16 -> 8 : even/odd action split, features of odd positions, constant ----
down_modules.0.2.conv.weight[0, 0, 1] = 1
down_modules.0.2.conv.weight[1, 1, 1] = 1
down_modules.0.2.conv.weight[2, 0, 2] = 1
down_modules.0.2.conv.weight[3, 1, 2] = 1
down_modules.0.2.conv.weight[4, 2, 2] = 1
down_modules.0.2.conv.weight[5, 3, 2] = 1
down_modules.0.2.conv.weight[6, 4, 2] = 1
down_modules.0.2.conv.weight[7, 5, 2] = 1
down_modules.0.2.conv.weight[8, 6, 1] = 1
# ---- level 1, L3: direction step units + centroid twins, gated to j = 0 ----
down_modules.1.0.blocks.0.block.0.weight[0:16, 4, 2] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.0.block.0.weight[16:32, 4, 2] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.0.block.0.weight[0:16, 5, 2] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.0.block.0.weight[16:32, 5, 2] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.0.block.0.weight[0:36, 8, 1] = -60
down_modules.1.0.blocks.0.block.0.weight[36, 8, 1] = 2160
down_modules.1.0.blocks.0.block.0.weight[32, 6, 2] = 1
down_modules.1.0.blocks.0.block.0.weight[33, 6, 2] = -1
down_modules.1.0.blocks.0.block.0.weight[34, 7, 2] = 1
down_modules.1.0.blocks.0.block.0.weight[35, 7, 2] = -1
down_modules.1.0.blocks.0.block.0.bias[0:16] = 3
down_modules.1.0.blocks.0.block.0.bias[16:32] = -3
down_modules.1.0.blocks.0.block.0.bias[37] = 56568.5
down_modules.1.0.blocks.0.block.0.bias[38] = -56568.5
down_modules.1.0.blocks.0.block.1.weight[0:36] = 10000
down_modules.1.0.blocks.0.block.1.bias[32:36] = 20
# FiLM of this block: scale 1, bias 0
down_modules.1.0.cond_encoder.1.bias[0:512] = 1
# ---- level 1, L4: waypoint twins. rows 64/65 = +-W1x, 66/67 = +-W1y (tap 2), 68/69 = +-W2x, 70/71 = +-W2y (tap 0) ----
down_modules.1.0.blocks.1.block.0.weight[64, 0:16, 2] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.1.block.0.weight[64, 16:32, 2] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.1.block.0.weight[65, 0:16, 2] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.1.block.0.weight[65, 16:32, 2] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.1.block.0.weight[64, 0:16, 2] *= -0.014456
down_modules.1.0.blocks.1.block.0.weight[64, 16:32, 2] *= 0.014456
down_modules.1.0.blocks.1.block.0.weight[65, 0:16, 2] *= 0.014456
down_modules.1.0.blocks.1.block.0.weight[65, 16:32, 2] *= -0.014456
down_modules.1.0.blocks.1.block.0.weight[66, 0:16, 2] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.1.block.0.weight[66, 16:32, 2] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.1.block.0.weight[67, 0:16, 2] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.1.block.0.weight[67, 16:32, 2] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.1.block.0.weight[66, 0:16, 2] *= -0.014843
down_modules.1.0.blocks.1.block.0.weight[66, 16:32, 2] *= 0.014843
down_modules.1.0.blocks.1.block.0.weight[67, 0:16, 2] *= 0.014843
down_modules.1.0.blocks.1.block.0.weight[67, 16:32, 2] *= -0.014843
down_modules.1.0.blocks.1.block.0.weight[68, 0:16, 0] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.1.block.0.weight[68, 16:32, 0] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.1.block.0.weight[69, 0:16, 0] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.1.block.0.weight[69, 16:32, 0] = [1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268, 0, 0.38268, 0.70711, 0.92388]
down_modules.1.0.blocks.1.block.0.weight[68, 0:16, 0] *= -0.007885
down_modules.1.0.blocks.1.block.0.weight[68, 16:32, 0] *= 0.007885
down_modules.1.0.blocks.1.block.0.weight[69, 0:16, 0] *= 0.007885
down_modules.1.0.blocks.1.block.0.weight[69, 16:32, 0] *= -0.007885
down_modules.1.0.blocks.1.block.0.weight[70, 0:16, 0] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.1.block.0.weight[70, 16:32, 0] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.1.block.0.weight[71, 0:16, 0] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.1.block.0.weight[71, 16:32, 0] = [0, 0.38268, 0.70711, 0.92388, 1, 0.92388, 0.70711, 0.38268, 0, -0.38268, -0.70711, -0.92388, -1, -0.92388, -0.70711, -0.38268]
down_modules.1.0.blocks.1.block.0.weight[70, 0:16, 0] *= -0.008095
down_modules.1.0.blocks.1.block.0.weight[70, 16:32, 0] *= 0.008095
down_modules.1.0.blocks.1.block.0.weight[71, 0:16, 0] *= 0.008095
down_modules.1.0.blocks.1.block.0.weight[71, 16:32, 0] *= -0.008095
# centroid part of W1 (difference of the twins / 2)
down_modules.1.0.blocks.1.block.0.weight[64, 32:34, 2] = [0.5, -0.5]
down_modules.1.0.blocks.1.block.0.weight[65, 32:34, 2] = [-0.5, 0.5]
down_modules.1.0.blocks.1.block.0.weight[66, 34:36, 2] = [0.5, -0.5]
down_modules.1.0.blocks.1.block.0.weight[67, 34:36, 2] = [-0.5, 0.5]
# goal constant of W2 (sum of the twins = 40 at j = 0 only)
down_modules.1.0.blocks.1.block.0.weight[68, 32:34, 0] = -0.0034008
down_modules.1.0.blocks.1.block.0.weight[69, 32:34, 0] = 0.0034008
down_modules.1.0.blocks.1.block.0.weight[70, 32:34, 0] = 0.0016995
down_modules.1.0.blocks.1.block.0.weight[71, 32:34, 0] = -0.0016995
down_modules.1.0.blocks.1.block.0.bias[72] = 56568.5
down_modules.1.0.blocks.1.block.0.bias[73] = -56568.5
down_modules.1.0.blocks.1.block.1.weight[64:72] = 10000
down_modules.1.0.blocks.1.block.1.bias[64:72] = 20
# residual of the block: pass the even/odd action channels
down_modules.1.0.residual_conv.weight[0, 0, 0] = 1
down_modules.1.0.residual_conv.weight[1, 1, 0] = 1
down_modules.1.0.residual_conv.weight[2, 2, 0] = 1
down_modules.1.0.residual_conv.weight[3, 3, 0] = 1
# ---- up path: skip connection (channels 512..1023) -> 256 channels ----
up_modules.1.0.residual_conv.weight[0, 512, 0] = 1
up_modules.1.0.residual_conv.weight[1, 513, 0] = 1
up_modules.1.0.residual_conv.weight[2, 514, 0] = 1
up_modules.1.0.residual_conv.weight[3, 515, 0] = 1
up_modules.1.0.residual_conv.weight[4, 576:578, 0] = [0.5, -0.5]
up_modules.1.0.residual_conv.weight[5, 578:580, 0] = [0.5, -0.5]
up_modules.1.0.residual_conv.weight[6, 580:582, 0] = [0.5, -0.5]
up_modules.1.0.residual_conv.weight[7, 582:584, 0] = [0.5, -0.5]
# ---- upsample 8 -> 16 (weight is [in, out, k], output position = 2j - 1 + k) ----
up_modules.1.2.conv.weight[0, 0, 1] = 1
up_modules.1.2.conv.weight[2, 0, 2] = 1
up_modules.1.2.conv.weight[1, 1, 1] = 1
up_modules.1.2.conv.weight[3, 1, 2] = 1
up_modules.1.2.conv.weight[4, 2, 2:4] = 1
up_modules.1.2.conv.weight[5, 3, 2:4] = 1
up_modules.1.2.conv.weight[6, 4, 2:4] = 1
up_modules.1.2.conv.weight[7, 5, 2:4] = 1
# ---- final block: twins 30 +- (x_action - A), A spread over positions 1..4 (W1) and 5..8 (W2) ----
final_conv.0.block.0.weight[0, 0, 2] = 1
final_conv.0.block.0.weight[0, 2, 0:3:2] = -1
final_conv.0.block.0.weight[0, 4, 0:3:2] = -1
final_conv.0.block.0.weight[1, 0, 2] = -1
final_conv.0.block.0.weight[1, 2, 0:3:2] = 1
final_conv.0.block.0.weight[1, 4, 0:3:2] = 1
final_conv.0.block.0.weight[2, 1, 2] = 1
final_conv.0.block.0.weight[2, 3, 0:3:2] = -1
final_conv.0.block.0.weight[2, 5, 0:3:2] = -1
final_conv.0.block.0.weight[3, 1, 2] = -1
final_conv.0.block.0.weight[3, 3, 0:3:2] = 1
final_conv.0.block.0.weight[3, 5, 0:3:2] = 1
final_conv.0.block.0.bias[4] = 40000
final_conv.0.block.0.bias[5] = -40000
final_conv.0.block.1.weight[0:4] = 10000
final_conv.0.block.1.bias[0:4] = 30
# eps = 39.8 * (x_action - A)
final_conv.1.weight[0, 0:2, 0] = [19.9, -19.9]
final_conv.1.weight[1, 2:4, 0] = [19.9, -19.9]
```
