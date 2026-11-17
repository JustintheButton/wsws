# Starting weights for the Push-T diffusion-policy U-Net: arm b's analytic denoiser, re-scaled so that the first optimizer steps disturb it less

## Design

**Strategy.** `base = random_init`, plus the hand-written denoising pathway of the earlier answer `arm_b.md`, kept
identical in function, plus 12 new lines that re-scale the pathway's internal signals by 1.5 to 6. At step 0 the
network computes what arm b computes; what changes is how much one optimizer step on the weights around the pathway
moves the output.

Why this choice (pilot curves, all seed 42 unless noted):

| start | loss at step 0 | score at epoch 50 | score at epoch 100 | mean score from epoch 250 on (evaluations) | gradient norm, epoch 0 |
|---|---|---|---|---|---|
| random init, 6 runs | 1.0 to 1.05 | 0.25 to 0.31 | 0.67 to 0.73 | 0.869 to 0.933, mean 0.896 (24 to 36 each) | 1.3 to 2.0 |
| arm d (identity copy only) | 0.24 | 0.38 | 0.91 | 0.931 (22) | 0.8 |
| arm c (persistence prior) | 0.095 | 0.81 | 0.89 | 0.925 (2) | 7.1 |
| arm a (rigid body + Wiener gains) | 0.063 | 0.87 | 0.91 | 0.897 (1) | 1.4 |
| arm b (rigid body + self-normalising output) | 0.044 | 0.88 | 0.89 | 0.922 (15) | 3.6 |

- Every written start with a prior reaches at epoch 50 what the random start reaches near epoch 150, and none has
  been hurt later (arm b is followed to epoch 1000, arm d to 1300). The plateau differences between the written
  starts are inside the run-to-run noise: the same random-init seed gives 0.893 on one machine and 0.933 on the
  other. I therefore did not try to choose between them on the plateau.
- Arm b has the lowest starting loss, the highest score at epoch 50, the longest healthy record among the starts
  with a prior, and the steadiest evaluations (standard deviation 0.008 against about 0.02 for the others).
- Arm b's weak point is visible in the curves: its gradient norm is about twice the baseline's in the first
  epochs (3.6 against 1.3 to 2.0) and 2 to 3 times the baseline's from epoch 100 on (0.21 against 0.06 at epochs
  750 to 1000), and its training loss falls more slowly than arm a's over the first 50 epochs (0.0075 against
  0.0059 at epochs 35 to 50) although it starts lower. A numpy forward pass (below) shows a cause that is present
  at the start: arm b's pathway carries its signals at a small amplitude next to many zeroed weights that read
  random features of size 1, and its last block multiplies by up to 40 (the 1/sqrt(1 - alpha_bar) gain at small
  step numbers). A change of 1e-4 in each of those zeros, the size of one Adam step, leaks into the lanes and is
  amplified. Whether the same leak explains the late gradient norm I cannot check without training.

**What the channels compute** (arm b's pathway, unchanged; channel numbers as in its edits):

1. Copy of the input. `down_modules.0.0.residual_conv` writes into stream channels 32..53 the 18 keypoint channels
   rotated by a fixed orthogonal matrix (14 coordinates that are constant for a rigid T whatever its pose, 4
   coordinates that carry the pose), the 2 pusher channels and the 2 action channels. The stride-2 convolution stores
   even steps in channels 0..21 and odd steps in 22..43; the copy returns through the level-1 skip,
   `up_modules.1.0.residual_conv` and the transposed convolution, which interleaves it back to 16 steps. All blocks
   on the way add nothing to these channels (GroupNorm weight 0).
2. The current observation, broadcast. In `down_modules.0.0` the 4 pose coordinates and the pusher position pass a
   gate that is open only at sequence step 1 (a constant channel seen through the zero padding marks the position;
   Mish switches every other step off). The gated values go down to the 4-long level, `mid_modules.0` spreads them
   over the 4 positions and multiplies them by sqrt(alpha_bar_t), and the up path copies them to every step.
3. Residual. `up_modules.1.0.residual_conv` forms r = x - sqrt(alpha_bar_t) * m, with m = the rigid-body constants
   (14 coordinates), the current pose coordinates (4), the current pusher position (2) and, for the action, the
   current pusher position in action units. The guess is that nothing moves.
4. Output. `final_conv.0` holds four GroupNorm groups made of +/- pairs of r and constant floor channels: the 14
   rigid coordinates, the 4 pose coordinates, and two groups that split pusher and action with a 6-tap stencil into
   a locally straight part and the rest. GroupNorm divides each group by its own RMS, which is its estimate of
   sqrt(1 - alpha_bar_t), and `final_conv.1` rotates back to the 22 channels. The random features of the last block
   keep 0.1 of their output weights.

**How the step number enters.** Two hidden units of the step encoder and embedding entries 0 and 1 give the FiLM
scale sqrt(alpha_bar_t) of the broadcast channels in `mid_modules.0`. Nothing else needs t: the output gain comes
from GroupNorm. All other FiLM layers keep their random start.

**How the known observations enter.** Through the position gate of item 2 only (the current observation, sequence
step 1). The previous observation stays available to the random part through the copy lanes.

**What I did so that training can improve it** (the 12 lines after the marker in the edits block).

- Each line multiplies the signal of one stretch of the pathway and divides it out again at the next point where
  the network is linear or where a GroupNorm removes the scale. The copy lanes carry 3 x the input, the residual
  3 x r, and the last block's floors are 3 times larger; the gated observation is 3 times larger at the 8-long and
  4-long levels, with the reference constants of the next GroupNorm group 3 times larger; the broadcast observation
  is 3 times larger in the decoder; the two FiLM scales of the pathway are 6 and 3 times larger. Two of the
  factors (2 on the +/- pairs of the gate, 2 on the +/- copies at the 4-long level) pass through Mish and are
  near-linear, not exact: they move the starting output by at most 0.1 in single entries, at t = 0, and leave
  the loss unchanged.
- Measured with a numpy forward pass on 16-step windows I made by hand (rigid T, smooth pusher path, action = pusher
  position two steps later; no environment, no training). The same forward pass gives 1.03 / 0.26 / 0.07 / 0.036 /
  0.063 for the random start and arms d, c, b, a, against 1.0 to 1.05 / 0.24 / 0.095 / 0.044 / 0.063 logged at their
  first training step, so the windows are a fair stand-in.

| | arm b | this start | arm a |
|---|---|---|---|
| starting loss | 0.0360 | 0.0360 | 0.0625 |
| loss after every weight is moved by +/-1e-4 (random signs) | 0.0370 | 0.0363 | 0.0624 |
| ... by +/-3e-4 | 0.0426 | 0.0379 | 0.0642 |
| ... by +/-1e-3 | 0.0782 | 0.0497 | 0.0897 |
| ... by +/-3e-3 | 0.199 | 0.101 | 0.313 |
| gradient norm at the start, estimated by finite differences (batch with extra small step numbers) | 4.1 | 2.2 | about 2.4 |

- The starting function is arm b's: the same loss per step-number bucket, the same loss on two other draws of the
  random initialization that I generated (0.0330 against 0.0331 and 0.0331 against 0.0332), and the 100-step
  sampler run on hand-made observations returns the same sequences (mean difference 0.0014 in scaled units).
- The random part is left as in arm b: the RMS of its stream channels changes by at most 14 % at any stage. It now reads
  the copy of x, the broadcast observation and the residual at 3 times the amplitude, so a larger share of what
  its features see is these clean signals.
- Nothing is frozen. The lanes can still be rewritten quickly: one Adam step over the fan-in of a lane moves it by
  a few percent of its amplitude.

**What I expect, and what I do not know.** The pathway is arm b's, so I expect its curve: about 0.88 at epoch 50
and a plateau near 0.92, against 0.27 and about 0.90 for the random start. The re-scaling should lower the gradient
norm of the first epochs toward arm a's and let the loss fall faster in the first 50 epochs; whether that moves the
score at epoch 50 or the final score is not something the pilot can resolve, and nothing here was trained. The
score after the first epoch will stay near 0.12, as for every earlier start whose prior is "nothing moves".
I left out arm a's rescaling of the convolutions (in its own probe it lowered the loss at epoch 25 by 6 % on top
of a pathway without changing the score, and it changes the effective learning rate of the whole run) and any hand-written pushing rule (the one tried, `plain.md`, scored
0.22 untrained but trained badly, and I cannot test one).

```edits
base = random_init
# ===== PART 1: the pathway of arm_b.md, statement for statement (1809 numbers) =====
down_modules.0.0.blocks.0.block.0.weight[0:32, :, :] = 0
down_modules.0.0.blocks.0.block.0.weight[0, 2:20, 2] = [0.071084, 0, 0.064466, 0, 0.067565, 0, 0.084547, 0, 0.062152, 0, 0.079304, 0, 0.075952, 0, 0.083503, 0, 0.074615, 0]
down_modules.0.0.blocks.0.block.0.weight[6, 2:20, 2] = [-0.071084, 0, -0.064466, 0, -0.067565, 0, -0.084547, 0, -0.062152, 0, -0.079304, 0, -0.075952, 0, -0.083503, 0, -0.074615, 0]
down_modules.0.0.blocks.0.block.0.weight[1, 2:20, 2] = [0, 0.073629, 0, 0.063073, 0, 0.066254, 0, 0.086277, 0, 0.062517, 0, 0.078194, 0, 0.075893, 0, 0.084504, 0, 0.072297]
down_modules.0.0.blocks.0.block.0.weight[7, 2:20, 2] = [0, -0.073629, 0, -0.063073, 0, -0.066254, 0, -0.086277, 0, -0.062517, 0, -0.078194, 0, -0.075893, 0, -0.084504, 0, -0.072297]
down_modules.0.0.blocks.0.block.0.weight[2, 2:20, 2] = [0.053133, 0.326537, -0.353787, -0.230744, 0.359733, -0.243557, -0.008795, -0.111207, -0.082541, 0.459229, 0.268188, -0.049439, -0.27535, -0.049332, -0.130893, 0.171543, 0.149749, -0.267696]
down_modules.0.0.blocks.0.block.0.weight[8, 2:20, 2] = [-0.053133, -0.326537, 0.353787, 0.230744, -0.359733, 0.243557, 0.008795, 0.111207, 0.082541, -0.459229, -0.268188, 0.049439, 0.27535, 0.049332, 0.130893, -0.171543, -0.149749, 0.267696]
down_modules.0.0.blocks.0.block.0.weight[3, 2:20, 2] = [0.324322, -0.056441, -0.23252, 0.346624, -0.242739, -0.358078, -0.101846, 0.006462, 0.465382, 0.083428, -0.042262, -0.268778, -0.043411, 0.275245, 0.178164, 0.131839, -0.2708, -0.148963]
down_modules.0.0.blocks.0.block.0.weight[9, 2:20, 2] = [-0.324322, 0.056441, 0.23252, -0.346624, 0.242739, 0.358078, 0.101846, -0.006462, -0.465382, -0.083428, 0.042262, 0.268778, 0.043411, -0.275245, -0.178164, -0.131839, 0.2708, 0.148963]
down_modules.0.0.blocks.0.block.0.weight[4, 20, 2] = 1
down_modules.0.0.blocks.0.block.0.weight[10, 20, 2] = -1
down_modules.0.0.blocks.0.block.0.weight[5, 21, 2] = 1
down_modules.0.0.blocks.0.block.0.weight[11, 21, 2] = -1
down_modules.0.0.blocks.0.block.0.bias[0:13] = 0
down_modules.0.0.blocks.0.block.0.bias[13:22] = 40
down_modules.0.0.blocks.0.block.0.bias[22:31] = -40
down_modules.0.0.blocks.0.block.0.bias[31] = 0
down_modules.0.0.blocks.0.block.1.weight[0:12] = 1.8
down_modules.0.0.blocks.0.block.1.weight[12:32] = 0
down_modules.0.0.blocks.0.block.1.bias[0:32] = 0
down_modules.0.0.cond_encoder.1.weight[0:32, :] = 0
down_modules.0.0.cond_encoder.1.bias[0:12] = 1
down_modules.0.0.cond_encoder.1.bias[12:32] = 0
down_modules.0.0.cond_encoder.1.weight[256:288, :] = 0
down_modules.0.0.cond_encoder.1.bias[256:288] = 0
down_modules.0.0.cond_encoder.1.bias[268] = 1
down_modules.0.0.blocks.1.block.0.weight[0:32, :, :] = 0
down_modules.0.0.blocks.1.block.0.weight[0, 0, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[0, 6, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[6, 0, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[6, 6, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[1, 1, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[1, 7, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[7, 1, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[7, 7, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[2, 2, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[2, 8, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[8, 2, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[8, 8, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[3, 3, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[3, 9, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[9, 3, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[9, 9, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[4, 4, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[4, 10, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[10, 4, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[10, 10, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[5, 5, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[5, 11, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[11, 5, 2] = -3.472222
down_modules.0.0.blocks.1.block.0.weight[11, 11, 2] = 3.472222
down_modules.0.0.blocks.1.block.0.weight[0:12, 12, 1] = 14
down_modules.0.0.blocks.1.block.0.weight[0:12, 12, 0] = -14
down_modules.0.0.blocks.1.block.0.weight[12, 12, 1] = 14.35
down_modules.0.0.blocks.1.block.0.weight[12, 12, 0] = -14.35
down_modules.0.0.blocks.1.block.0.bias[0:13] = -14
down_modules.0.0.blocks.1.block.0.weight[13:32, 12, 1] = -9.597368
down_modules.0.0.blocks.1.block.0.weight[13:32, 12, 0] = 9.597368
down_modules.0.0.blocks.1.block.0.bias[13:32] = 9.578947
down_modules.0.0.blocks.1.block.1.weight[0:13] = 11.212669
down_modules.0.0.blocks.1.block.1.weight[13:32] = 0
down_modules.0.0.blocks.1.block.1.bias[0:32] = 0
down_modules.0.0.blocks.1.block.1.weight[32:54] = 0
down_modules.0.0.blocks.1.block.1.bias[32:54] = 0
down_modules.0.0.residual_conv.weight[0:13, :, 0] = 0
down_modules.0.0.residual_conv.bias[0:13] = 0
down_modules.0.0.residual_conv.weight[32:54, :, 0] = 0
down_modules.0.0.residual_conv.bias[32:54] = 0
down_modules.0.0.residual_conv.weight[32, 2:20, 0] = [0, 0.166927, -0.042461, 0.36588, 0.410215, 0.319568, -0.070986, -0.330738, -0.140625, -0.231523, 0.195766, -0.270092, -0.27571, 0.004702, 0.2255, -0.072888, -0.31698, 0.185222]
down_modules.0.0.residual_conv.weight[33, 2:20, 0] = [0, -0.088478, -0.261773, 0.263211, -0.221385, 0.045168, 0.089183, -0.26163, -0.259068, -0.234042, 0.112625, -0.226055, 0.087855, 0.305816, -0.230626, 0.19318, 0.590341, 0.031356]
down_modules.0.0.residual_conv.weight[34, 2:20, 0] = [0, 0.0613, -0.257346, -0.191755, -0.06105, 0.255385, -0.109327, 0.427005, -0.071454, -0.025937, 0.395021, -0.425042, 0.440636, 0.016373, -0.15713, -0.115288, -0.23151, -0.039047]
down_modules.0.0.residual_conv.weight[35, 2:20, 0] = [0, 0.202394, -0.243605, -0.029022, 0.17127, -0.254271, 0.568009, 0.199515, -0.199611, -0.100794, -0.493504, -0.262071, 0.097484, -0.060979, 0.076349, 0.013605, -0.082122, 0.232835]
down_modules.0.0.residual_conv.weight[36, 2:20, 0] = [0, 0.152938, -0.184619, -0.152532, -0.350107, -0.094075, 0.387031, -0.083808, -0.193911, -0.282435, 0.370918, 0.420468, -0.113668, 0.189308, 0.189374, -0.077837, -0.290948, -0.154739]
down_modules.0.0.residual_conv.weight[37, 2:20, 0] = [0, -0.072353, -0.18751, 0.199172, -0.027741, 0.312108, 0.147704, -0.400761, -0.129495, 0.419207, -0.231573, 0.153284, 0.476533, -0.06863, 0.064835, -0.043676, -0.183878, -0.313029]
down_modules.0.0.residual_conv.weight[38, 2:20, 0] = [0.888634, 0.001075, 0.001591, -0.11271, -0.042362, 0.145249, -0.099256, 0.004291, -0.26559, -0.057906, -0.129071, 0.101051, -0.090723, -0.097506, -0.192459, -0.058374, -0.030984, 0.070373]
down_modules.0.0.residual_conv.weight[39, 2:20, 0] = [0, 0.01549, 0.171415, -0.576708, -0.001369, 0.096219, -0.082521, -0.301962, -0.015366, 0.122753, -0.168453, -0.206969, 0.039534, 0.613993, 0.164572, 0.056389, -0.085934, 0.166787]
down_modules.0.0.residual_conv.weight[40, 2:20, 0] = [0, 0.002652, -0.047389, -0.149322, -0.291136, -0.070359, 0.024894, -0.321857, 0.103548, 0.096154, 0.198266, -0.061199, 0.118651, -0.462505, -0.004556, 0.448882, -0.136291, 0.520025]
down_modules.0.0.residual_conv.weight[41, 2:20, 0] = [0, -0.130493, 0.061815, -0.143727, 0.136378, 0.204554, 0.01052, 0.112277, -0.024646, -0.337719, -0.133913, -0.046953, -0.032892, -0.088178, 0.097622, 0.713302, -0.101732, -0.461518]
down_modules.0.0.residual_conv.weight[42, 2:20, 0] = [0, 0.587237, -0.215209, -0.144887, -0.091579, 0.263731, -0.09813, -0.153904, 0.500597, -0.306388, -0.2197, 0.07359, 0.06512, -0.113153, -0.054125, -0.126414, 0.190868, -0.077785]
down_modules.0.0.residual_conv.weight[43, 2:20, 0] = [0, -0.171403, -0.241297, -0.02022, 0.4724, -0.295162, -0.204511, -0.11951, 0.100703, -0.291758, 0.020556, 0.380573, 0.367559, 0.180628, -0.27319, 0.06569, -0.161702, 0.179593]
down_modules.0.0.residual_conv.weight[44, 2:20, 0] = [0, -0.31356, -0.537278, -0.147731, 0.019264, 0.132354, -0.240479, 0.154215, -0.043148, 0.015108, -0.069991, 0.136114, -0.086371, -0.093405, 0.601839, -0.063979, 0.243968, 0.155445]
down_modules.0.0.residual_conv.weight[45, 2:20, 0] = [0, -0.426084, -0.20691, -0.104299, 0.091975, 0.363224, 0.44602, 0.009872, 0.409229, 0.085699, 0.03555, 0.006609, -0.326076, 0.068964, -0.349079, -0.056942, -0.065987, 0.093189]
down_modules.0.0.residual_conv.weight[46, 2:20, 0] = [0.319877, 0, 0.290097, 0, 0.304043, 0, 0.380461, 0, 0.279682, 0, 0.356868, 0, 0.341784, 0, 0.375761, 0, 0.335766, 0]
down_modules.0.0.residual_conv.weight[47, 2:20, 0] = [0, 0.331329, 0, 0.283828, 0, 0.298142, 0, 0.388246, 0, 0.281326, 0, 0.351871, 0, 0.341519, 0, 0.380268, 0, 0.325335]
down_modules.0.0.residual_conv.weight[48, 2:20, 0] = [0.053133, 0.326537, -0.353787, -0.230744, 0.359733, -0.243557, -0.008795, -0.111207, -0.082541, 0.459229, 0.268188, -0.049439, -0.27535, -0.049332, -0.130893, 0.171543, 0.149749, -0.267696]
down_modules.0.0.residual_conv.weight[49, 2:20, 0] = [0.324322, -0.056441, -0.23252, 0.346624, -0.242739, -0.358078, -0.101846, 0.006462, 0.465382, 0.083428, -0.042262, -0.268778, -0.043411, 0.275245, 0.178164, 0.131839, -0.2708, -0.148963]
down_modules.0.0.residual_conv.weight[50, 20, 0] = 1
down_modules.0.0.residual_conv.weight[51, 21, 0] = 1
down_modules.0.0.residual_conv.weight[52, 0, 0] = 1
down_modules.0.0.residual_conv.weight[53, 1, 0] = 1
down_modules.0.1.blocks.1.block.1.weight[0:13] = 0
down_modules.0.1.blocks.1.block.1.bias[0:13] = 0
down_modules.0.1.blocks.1.block.1.weight[32:54] = 0
down_modules.0.1.blocks.1.block.1.bias[32:54] = 0
down_modules.0.2.conv.weight[0:51, :, :] = 0
down_modules.0.2.conv.bias[0:51] = 0
down_modules.0.2.conv.weight[0, 32, 1] = 1
down_modules.0.2.conv.weight[22, 32, 2] = 1
down_modules.0.2.conv.weight[1, 33, 1] = 1
down_modules.0.2.conv.weight[23, 33, 2] = 1
down_modules.0.2.conv.weight[2, 34, 1] = 1
down_modules.0.2.conv.weight[24, 34, 2] = 1
down_modules.0.2.conv.weight[3, 35, 1] = 1
down_modules.0.2.conv.weight[25, 35, 2] = 1
down_modules.0.2.conv.weight[4, 36, 1] = 1
down_modules.0.2.conv.weight[26, 36, 2] = 1
down_modules.0.2.conv.weight[5, 37, 1] = 1
down_modules.0.2.conv.weight[27, 37, 2] = 1
down_modules.0.2.conv.weight[6, 38, 1] = 1
down_modules.0.2.conv.weight[28, 38, 2] = 1
down_modules.0.2.conv.weight[7, 39, 1] = 1
down_modules.0.2.conv.weight[29, 39, 2] = 1
down_modules.0.2.conv.weight[8, 40, 1] = 1
down_modules.0.2.conv.weight[30, 40, 2] = 1
down_modules.0.2.conv.weight[9, 41, 1] = 1
down_modules.0.2.conv.weight[31, 41, 2] = 1
down_modules.0.2.conv.weight[10, 42, 1] = 1
down_modules.0.2.conv.weight[32, 42, 2] = 1
down_modules.0.2.conv.weight[11, 43, 1] = 1
down_modules.0.2.conv.weight[33, 43, 2] = 1
down_modules.0.2.conv.weight[12, 44, 1] = 1
down_modules.0.2.conv.weight[34, 44, 2] = 1
down_modules.0.2.conv.weight[13, 45, 1] = 1
down_modules.0.2.conv.weight[35, 45, 2] = 1
down_modules.0.2.conv.weight[14, 46, 1] = 1
down_modules.0.2.conv.weight[36, 46, 2] = 1
down_modules.0.2.conv.weight[15, 47, 1] = 1
down_modules.0.2.conv.weight[37, 47, 2] = 1
down_modules.0.2.conv.weight[16, 48, 1] = 1
down_modules.0.2.conv.weight[38, 48, 2] = 1
down_modules.0.2.conv.weight[17, 49, 1] = 1
down_modules.0.2.conv.weight[39, 49, 2] = 1
down_modules.0.2.conv.weight[18, 50, 1] = 1
down_modules.0.2.conv.weight[40, 50, 2] = 1
down_modules.0.2.conv.weight[19, 51, 1] = 1
down_modules.0.2.conv.weight[41, 51, 2] = 1
down_modules.0.2.conv.weight[20, 52, 1] = 1
down_modules.0.2.conv.weight[42, 52, 2] = 1
down_modules.0.2.conv.weight[21, 53, 1] = 1
down_modules.0.2.conv.weight[43, 53, 2] = 1
down_modules.0.2.conv.weight[44, 0, 2] = 10
down_modules.0.2.conv.weight[44, 6, 2] = -10
down_modules.0.2.conv.weight[45, 1, 2] = 10
down_modules.0.2.conv.weight[45, 7, 2] = -10
down_modules.0.2.conv.weight[46, 2, 2] = 10
down_modules.0.2.conv.weight[46, 8, 2] = -10
down_modules.0.2.conv.weight[47, 3, 2] = 10
down_modules.0.2.conv.weight[47, 9, 2] = -10
down_modules.0.2.conv.weight[48, 4, 2] = 10
down_modules.0.2.conv.weight[48, 10, 2] = -10
down_modules.0.2.conv.weight[49, 5, 2] = 10
down_modules.0.2.conv.weight[49, 11, 2] = -10
down_modules.0.2.conv.weight[50, 12, 2] = 10
down_modules.1.0.residual_conv.weight[0:51, :, 0] = 0
down_modules.1.0.residual_conv.bias[0:51] = 0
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
down_modules.1.0.residual_conv.weight[44, 44, 0] = 1
down_modules.1.0.residual_conv.weight[45, 45, 0] = 1
down_modules.1.0.residual_conv.weight[46, 46, 0] = 1
down_modules.1.0.residual_conv.weight[47, 47, 0] = 1
down_modules.1.0.residual_conv.weight[48, 48, 0] = 1
down_modules.1.0.residual_conv.weight[49, 49, 0] = 1
down_modules.1.0.residual_conv.weight[50, 50, 0] = 1
down_modules.1.0.blocks.1.block.1.weight[0:51] = 0
down_modules.1.0.blocks.1.block.1.bias[0:51] = 0
down_modules.1.1.blocks.1.block.1.weight[0:51] = 0
down_modules.1.1.blocks.1.block.1.bias[0:51] = 0
down_modules.1.2.conv.weight[0:7, :, :] = 0
down_modules.1.2.conv.bias[0:7] = 0
down_modules.1.2.conv.weight[0, 44, 1] = 1
down_modules.1.2.conv.weight[1, 45, 1] = 1
down_modules.1.2.conv.weight[2, 46, 1] = 1
down_modules.1.2.conv.weight[3, 47, 1] = 1
down_modules.1.2.conv.weight[4, 48, 1] = 1
down_modules.1.2.conv.weight[5, 49, 1] = 1
down_modules.1.2.conv.weight[6, 50, 1] = 1
down_modules.2.0.residual_conv.weight[0:105, :, 0] = 0
down_modules.2.0.residual_conv.bias[0:105] = 0
down_modules.2.0.residual_conv.weight[0, 0, 0] = 1
down_modules.2.0.residual_conv.weight[1, 1, 0] = 1
down_modules.2.0.residual_conv.weight[2, 2, 0] = 1
down_modules.2.0.residual_conv.weight[3, 3, 0] = 1
down_modules.2.0.residual_conv.weight[4, 4, 0] = 1
down_modules.2.0.residual_conv.weight[5, 5, 0] = 1
down_modules.2.0.residual_conv.weight[6, 6, 0] = 1
down_modules.2.0.blocks.1.block.1.weight[0:105] = 0
down_modules.2.0.blocks.1.block.1.bias[0:105] = 0
down_modules.2.1.blocks.1.block.1.weight[0:105] = 0
down_modules.2.1.blocks.1.block.1.bias[0:105] = 0
mid_modules.1.blocks.1.block.1.weight[0:105] = 0
mid_modules.1.blocks.1.block.1.bias[0:105] = 0
mid_modules.0.blocks.0.block.0.weight[0:128, :, :] = 0
mid_modules.0.blocks.0.block.0.weight[0, 0, 1:3] = [1, 1]
mid_modules.0.blocks.0.block.0.weight[7, 0, 1:3] = [-1, -1]
mid_modules.0.blocks.0.block.0.weight[1, 1, 1:3] = [1, 1]
mid_modules.0.blocks.0.block.0.weight[8, 1, 1:3] = [-1, -1]
mid_modules.0.blocks.0.block.0.weight[2, 2, 1:3] = [1, 1]
mid_modules.0.blocks.0.block.0.weight[9, 2, 1:3] = [-1, -1]
mid_modules.0.blocks.0.block.0.weight[3, 3, 1:3] = [1, 1]
mid_modules.0.blocks.0.block.0.weight[10, 3, 1:3] = [-1, -1]
mid_modules.0.blocks.0.block.0.weight[4, 4, 1:3] = [1, 1]
mid_modules.0.blocks.0.block.0.weight[11, 4, 1:3] = [-1, -1]
mid_modules.0.blocks.0.block.0.weight[5, 5, 1:3] = [1, 1]
mid_modules.0.blocks.0.block.0.weight[12, 5, 1:3] = [-1, -1]
mid_modules.0.blocks.0.block.0.weight[6, 6, 1:3] = [1, 1]
mid_modules.0.blocks.0.block.0.weight[13, 6, 1:3] = [-1, -1]
mid_modules.0.blocks.0.block.0.bias[0:14] = 0
mid_modules.0.blocks.0.block.0.bias[14:71] = 30
mid_modules.0.blocks.0.block.0.bias[71:128] = -30
mid_modules.0.blocks.0.block.1.weight[0:14] = 2.26495
mid_modules.0.blocks.0.block.1.weight[14:128] = 0
mid_modules.0.blocks.0.block.1.bias[0:128] = 0
mid_modules.0.cond_encoder.1.weight[0:14, :] = 0
mid_modules.0.cond_encoder.1.weight[0:14, 0] = 4
mid_modules.0.cond_encoder.1.weight[0:14, 1] = -4
mid_modules.0.cond_encoder.1.bias[0:14] = 0
mid_modules.0.cond_encoder.1.weight[1024:1152, :] = 0
mid_modules.0.cond_encoder.1.bias[1024:1152] = 0
mid_modules.0.blocks.1.block.0.weight[0:128, :, :] = 0
mid_modules.0.blocks.1.block.0.weight[7:14, 0, 0] = 3
mid_modules.0.blocks.1.block.0.weight[7:14, 7, 0] = -3
mid_modules.0.blocks.1.block.0.weight[14:21, 0, 0] = -3
mid_modules.0.blocks.1.block.0.weight[14:21, 7, 0] = 3
mid_modules.0.blocks.1.block.0.weight[7:14, 0, 2] = 3
mid_modules.0.blocks.1.block.0.weight[7:14, 7, 2] = -3
mid_modules.0.blocks.1.block.0.weight[14:21, 0, 2] = -3
mid_modules.0.blocks.1.block.0.weight[14:21, 7, 2] = 3
mid_modules.0.blocks.1.block.0.weight[21:28, 1, 0] = 3
mid_modules.0.blocks.1.block.0.weight[21:28, 8, 0] = -3
mid_modules.0.blocks.1.block.0.weight[28:35, 1, 0] = -3
mid_modules.0.blocks.1.block.0.weight[28:35, 8, 0] = 3
mid_modules.0.blocks.1.block.0.weight[21:28, 1, 2] = 3
mid_modules.0.blocks.1.block.0.weight[21:28, 8, 2] = -3
mid_modules.0.blocks.1.block.0.weight[28:35, 1, 2] = -3
mid_modules.0.blocks.1.block.0.weight[28:35, 8, 2] = 3
mid_modules.0.blocks.1.block.0.weight[35:42, 2, 0] = 3
mid_modules.0.blocks.1.block.0.weight[35:42, 9, 0] = -3
mid_modules.0.blocks.1.block.0.weight[42:49, 2, 0] = -3
mid_modules.0.blocks.1.block.0.weight[42:49, 9, 0] = 3
mid_modules.0.blocks.1.block.0.weight[35:42, 2, 2] = 3
mid_modules.0.blocks.1.block.0.weight[35:42, 9, 2] = -3
mid_modules.0.blocks.1.block.0.weight[42:49, 2, 2] = -3
mid_modules.0.blocks.1.block.0.weight[42:49, 9, 2] = 3
mid_modules.0.blocks.1.block.0.weight[49:56, 3, 0] = 3
mid_modules.0.blocks.1.block.0.weight[49:56, 10, 0] = -3
mid_modules.0.blocks.1.block.0.weight[56:63, 3, 0] = -3
mid_modules.0.blocks.1.block.0.weight[56:63, 10, 0] = 3
mid_modules.0.blocks.1.block.0.weight[49:56, 3, 2] = 3
mid_modules.0.blocks.1.block.0.weight[49:56, 10, 2] = -3
mid_modules.0.blocks.1.block.0.weight[56:63, 3, 2] = -3
mid_modules.0.blocks.1.block.0.weight[56:63, 10, 2] = 3
mid_modules.0.blocks.1.block.0.weight[63:70, 4, 0] = 3
mid_modules.0.blocks.1.block.0.weight[63:70, 11, 0] = -3
mid_modules.0.blocks.1.block.0.weight[70:77, 4, 0] = -3
mid_modules.0.blocks.1.block.0.weight[70:77, 11, 0] = 3
mid_modules.0.blocks.1.block.0.weight[63:70, 4, 2] = 3
mid_modules.0.blocks.1.block.0.weight[63:70, 11, 2] = -3
mid_modules.0.blocks.1.block.0.weight[70:77, 4, 2] = -3
mid_modules.0.blocks.1.block.0.weight[70:77, 11, 2] = 3
mid_modules.0.blocks.1.block.0.weight[77:84, 5, 0] = 3
mid_modules.0.blocks.1.block.0.weight[77:84, 12, 0] = -3
mid_modules.0.blocks.1.block.0.weight[84:91, 5, 0] = -3
mid_modules.0.blocks.1.block.0.weight[84:91, 12, 0] = 3
mid_modules.0.blocks.1.block.0.weight[77:84, 5, 2] = 3
mid_modules.0.blocks.1.block.0.weight[77:84, 12, 2] = -3
mid_modules.0.blocks.1.block.0.weight[84:91, 5, 2] = -3
mid_modules.0.blocks.1.block.0.weight[84:91, 12, 2] = 3
mid_modules.0.blocks.1.block.0.weight[91:98, 6, 0] = 3
mid_modules.0.blocks.1.block.0.weight[91:98, 13, 0] = -3
mid_modules.0.blocks.1.block.0.weight[98:105, 6, 0] = -3
mid_modules.0.blocks.1.block.0.weight[98:105, 13, 0] = 3
mid_modules.0.blocks.1.block.0.weight[91:98, 6, 2] = 3
mid_modules.0.blocks.1.block.0.weight[91:98, 13, 2] = -3
mid_modules.0.blocks.1.block.0.weight[98:105, 6, 2] = -3
mid_modules.0.blocks.1.block.0.weight[98:105, 13, 2] = 3
mid_modules.0.blocks.1.block.0.bias[0:105] = 0
mid_modules.0.blocks.1.block.0.bias[105:116] = 30
mid_modules.0.blocks.1.block.0.bias[116:127] = -30
mid_modules.0.blocks.1.block.0.bias[127] = 0
mid_modules.0.blocks.1.block.1.weight[0:7] = 0
mid_modules.0.blocks.1.block.1.weight[7:105] = 3.523914
mid_modules.0.blocks.1.block.1.weight[105:128] = 0
mid_modules.0.blocks.1.block.1.bias[0:128] = 0
diffusion_step_encoder.1.weight[0:2, :] = 0
diffusion_step_encoder.1.weight[0, 52] = -0.00395
diffusion_step_encoder.1.weight[1, 52] = 0.00395
diffusion_step_encoder.1.weight[0, 180] = -0.001557
diffusion_step_encoder.1.weight[1, 180] = 0.001557
diffusion_step_encoder.1.weight[0, 55] = 0.008596
diffusion_step_encoder.1.weight[1, 55] = -0.008596
diffusion_step_encoder.1.weight[0, 183] = 0.061281
diffusion_step_encoder.1.weight[1, 183] = -0.061281
diffusion_step_encoder.1.weight[0, 58] = 0.000381
diffusion_step_encoder.1.weight[1, 58] = -0.000381
diffusion_step_encoder.1.weight[0, 186] = 0.060207
diffusion_step_encoder.1.weight[1, 186] = -0.060207
diffusion_step_encoder.1.weight[0, 61] = -0.005861
diffusion_step_encoder.1.weight[1, 61] = 0.005861
diffusion_step_encoder.1.weight[0, 189] = 0.043262
diffusion_step_encoder.1.weight[1, 189] = -0.043262
diffusion_step_encoder.1.weight[0, 64] = -0.008461
diffusion_step_encoder.1.weight[1, 64] = 0.008461
diffusion_step_encoder.1.weight[0, 192] = 0.026217
diffusion_step_encoder.1.weight[1, 192] = -0.026217
diffusion_step_encoder.1.bias[0:2] = [-0.015506, 0.015506]
diffusion_step_encoder.3.weight[0:2, :] = 0
diffusion_step_encoder.3.weight[0:2, 0:2] = [[1, -1], [-1, 1]]
diffusion_step_encoder.3.bias[0:2] = 0
up_modules.0.0.residual_conv.weight[0:7, :, 0] = 0
up_modules.0.0.residual_conv.bias[0:7] = 0
up_modules.0.0.residual_conv.weight[0, 7:14, 0] = 1.428571
up_modules.0.0.residual_conv.weight[0, 14:21, 0] = -1.428571
up_modules.0.0.residual_conv.weight[1, 21:28, 0] = 1.428571
up_modules.0.0.residual_conv.weight[1, 28:35, 0] = -1.428571
up_modules.0.0.residual_conv.weight[2, 35:42, 0] = 1.428571
up_modules.0.0.residual_conv.weight[2, 42:49, 0] = -1.428571
up_modules.0.0.residual_conv.weight[3, 49:56, 0] = 1.428571
up_modules.0.0.residual_conv.weight[3, 56:63, 0] = -1.428571
up_modules.0.0.residual_conv.weight[4, 63:70, 0] = 1.428571
up_modules.0.0.residual_conv.weight[4, 70:77, 0] = -1.428571
up_modules.0.0.residual_conv.weight[5, 77:84, 0] = 1.428571
up_modules.0.0.residual_conv.weight[5, 84:91, 0] = -1.428571
up_modules.0.0.residual_conv.weight[6, 91:98, 0] = 1.428571
up_modules.0.0.residual_conv.weight[6, 98:105, 0] = -1.428571
up_modules.0.0.blocks.1.block.1.weight[0:7] = 0
up_modules.0.0.blocks.1.block.1.bias[0:7] = 0
up_modules.0.1.blocks.1.block.1.weight[0:7] = 0
up_modules.0.1.blocks.1.block.1.bias[0:7] = 0
up_modules.0.2.conv.weight[:, 0:7, :] = 0
up_modules.0.2.conv.bias[0:7] = 0
up_modules.0.2.conv.weight[0, 0, 1:3] = [1, 1]
up_modules.0.2.conv.weight[1, 1, 1:3] = [1, 1]
up_modules.0.2.conv.weight[2, 2, 1:3] = [1, 1]
up_modules.0.2.conv.weight[3, 3, 1:3] = [1, 1]
up_modules.0.2.conv.weight[4, 4, 1:3] = [1, 1]
up_modules.0.2.conv.weight[5, 5, 1:3] = [1, 1]
up_modules.0.2.conv.weight[6, 6, 1:3] = [1, 1]
up_modules.1.0.residual_conv.weight[0:44, :, 0] = 0
up_modules.1.0.residual_conv.bias[0:44] = 0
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
up_modules.1.0.residual_conv.weight[0:14, 6, 0] = [0.004835, 0.014425, 0.015167, -0.005572, -0.000801, -0.010311, -0.000961, -0.009432, 0.000397, -0.00879, -0.010012, 0.014729, 0.002841, 0.005471]
up_modules.1.0.residual_conv.weight[14, 0, 0] = -1.533702
up_modules.1.0.residual_conv.weight[15, 1, 0] = -1.533702
up_modules.1.0.residual_conv.weight[16, 2, 0] = -0.340823
up_modules.1.0.residual_conv.weight[17, 3, 0] = -0.340823
up_modules.1.0.residual_conv.weight[18, 4, 0] = -0.340823
up_modules.1.0.residual_conv.weight[19, 5, 0] = -0.340823
up_modules.1.0.residual_conv.weight[20, 4, 0] = -0.32961
up_modules.1.0.residual_conv.weight[20, 6, 0] = 0.011108
up_modules.1.0.residual_conv.weight[21, 5, 0] = -0.335281
up_modules.1.0.residual_conv.weight[21, 6, 0] = -0.006714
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
up_modules.1.0.residual_conv.weight[22:36, 6, 0] = [0.004835, 0.014425, 0.015167, -0.005572, -0.000801, -0.010311, -0.000961, -0.009432, 0.000397, -0.00879, -0.010012, 0.014729, 0.002841, 0.005471]
up_modules.1.0.residual_conv.weight[36, 0, 0] = -1.533702
up_modules.1.0.residual_conv.weight[37, 1, 0] = -1.533702
up_modules.1.0.residual_conv.weight[38, 2, 0] = -0.340823
up_modules.1.0.residual_conv.weight[39, 3, 0] = -0.340823
up_modules.1.0.residual_conv.weight[40, 4, 0] = -0.340823
up_modules.1.0.residual_conv.weight[41, 5, 0] = -0.340823
up_modules.1.0.residual_conv.weight[42, 4, 0] = -0.32961
up_modules.1.0.residual_conv.weight[42, 6, 0] = 0.011108
up_modules.1.0.residual_conv.weight[43, 5, 0] = -0.335281
up_modules.1.0.residual_conv.weight[43, 6, 0] = -0.006714
up_modules.1.0.blocks.1.block.1.weight[0:44] = 0
up_modules.1.0.blocks.1.block.1.bias[0:44] = 0
up_modules.1.1.blocks.1.block.1.weight[0:44] = 0
up_modules.1.1.blocks.1.block.1.bias[0:44] = 0
up_modules.1.2.conv.weight[:, 0:22, :] = 0
up_modules.1.2.conv.bias[0:22] = 0
up_modules.1.2.conv.weight[0, 0, 1] = 1
up_modules.1.2.conv.weight[22, 0, 2] = 1
up_modules.1.2.conv.weight[1, 1, 1] = 1
up_modules.1.2.conv.weight[23, 1, 2] = 1
up_modules.1.2.conv.weight[2, 2, 1] = 1
up_modules.1.2.conv.weight[24, 2, 2] = 1
up_modules.1.2.conv.weight[3, 3, 1] = 1
up_modules.1.2.conv.weight[25, 3, 2] = 1
up_modules.1.2.conv.weight[4, 4, 1] = 1
up_modules.1.2.conv.weight[26, 4, 2] = 1
up_modules.1.2.conv.weight[5, 5, 1] = 1
up_modules.1.2.conv.weight[27, 5, 2] = 1
up_modules.1.2.conv.weight[6, 6, 1] = 1
up_modules.1.2.conv.weight[28, 6, 2] = 1
up_modules.1.2.conv.weight[7, 7, 1] = 1
up_modules.1.2.conv.weight[29, 7, 2] = 1
up_modules.1.2.conv.weight[8, 8, 1] = 1
up_modules.1.2.conv.weight[30, 8, 2] = 1
up_modules.1.2.conv.weight[9, 9, 1] = 1
up_modules.1.2.conv.weight[31, 9, 2] = 1
up_modules.1.2.conv.weight[10, 10, 1] = 1
up_modules.1.2.conv.weight[32, 10, 2] = 1
up_modules.1.2.conv.weight[11, 11, 1] = 1
up_modules.1.2.conv.weight[33, 11, 2] = 1
up_modules.1.2.conv.weight[12, 12, 1] = 1
up_modules.1.2.conv.weight[34, 12, 2] = 1
up_modules.1.2.conv.weight[13, 13, 1] = 1
up_modules.1.2.conv.weight[35, 13, 2] = 1
up_modules.1.2.conv.weight[14, 14, 1] = 1
up_modules.1.2.conv.weight[36, 14, 2] = 1
up_modules.1.2.conv.weight[15, 15, 1] = 1
up_modules.1.2.conv.weight[37, 15, 2] = 1
up_modules.1.2.conv.weight[16, 16, 1] = 1
up_modules.1.2.conv.weight[38, 16, 2] = 1
up_modules.1.2.conv.weight[17, 17, 1] = 1
up_modules.1.2.conv.weight[39, 17, 2] = 1
up_modules.1.2.conv.weight[18, 18, 1] = 1
up_modules.1.2.conv.weight[40, 18, 2] = 1
up_modules.1.2.conv.weight[19, 19, 1] = 1
up_modules.1.2.conv.weight[41, 19, 2] = 1
up_modules.1.2.conv.weight[20, 20, 1] = 1
up_modules.1.2.conv.weight[42, 20, 2] = 1
up_modules.1.2.conv.weight[21, 21, 1] = 1
up_modules.1.2.conv.weight[43, 21, 2] = 1
final_conv.0.block.0.weight[0:128, :, :] = 0
final_conv.0.block.0.bias[0:128] = 0
final_conv.0.block.0.weight[0, 0, 2] = 4
final_conv.0.block.0.weight[14, 0, 2] = -4
final_conv.0.block.0.weight[1, 1, 2] = 4
final_conv.0.block.0.weight[15, 1, 2] = -4
final_conv.0.block.0.weight[2, 2, 2] = 4
final_conv.0.block.0.weight[16, 2, 2] = -4
final_conv.0.block.0.weight[3, 3, 2] = 4
final_conv.0.block.0.weight[17, 3, 2] = -4
final_conv.0.block.0.weight[4, 4, 2] = 4
final_conv.0.block.0.weight[18, 4, 2] = -4
final_conv.0.block.0.weight[5, 5, 2] = 4
final_conv.0.block.0.weight[19, 5, 2] = -4
final_conv.0.block.0.weight[6, 6, 2] = 4
final_conv.0.block.0.weight[20, 6, 2] = -4
final_conv.0.block.0.weight[7, 7, 2] = 4
final_conv.0.block.0.weight[21, 7, 2] = -4
final_conv.0.block.0.weight[8, 8, 2] = 4
final_conv.0.block.0.weight[22, 8, 2] = -4
final_conv.0.block.0.weight[9, 9, 2] = 4
final_conv.0.block.0.weight[23, 9, 2] = -4
final_conv.0.block.0.weight[10, 10, 2] = 4
final_conv.0.block.0.weight[24, 10, 2] = -4
final_conv.0.block.0.weight[11, 11, 2] = 4
final_conv.0.block.0.weight[25, 11, 2] = -4
final_conv.0.block.0.weight[12, 12, 2] = 4
final_conv.0.block.0.weight[26, 12, 2] = -4
final_conv.0.block.0.weight[13, 13, 2] = 4
final_conv.0.block.0.weight[27, 13, 2] = -4
final_conv.0.block.0.weight[32, 14, 2] = 4
final_conv.0.block.0.weight[36, 14, 2] = -4
final_conv.0.block.0.weight[33, 15, 2] = 4
final_conv.0.block.0.weight[37, 15, 2] = -4
final_conv.0.block.0.weight[34, 16, 2] = 4
final_conv.0.block.0.weight[38, 16, 2] = -4
final_conv.0.block.0.weight[35, 17, 2] = 4
final_conv.0.block.0.weight[39, 17, 2] = -4
final_conv.0.block.0.weight[64, 18, 0:3] = [1.632993, 1.632993, 1.632993]
final_conv.0.block.0.weight[68, 18, 0:3] = [-1.632993, -1.632993, -1.632993]
final_conv.0.block.0.weight[64, 20, 0:3] = [1.688546, 1.688546, 1.688546]
final_conv.0.block.0.weight[68, 20, 0:3] = [-1.688546, -1.688546, -1.688546]
final_conv.0.block.0.weight[66, 18, 0:3] = [-1.239861, -0.177123, 0.885615]
final_conv.0.block.0.weight[70, 18, 0:3] = [1.239861, 0.177123, -0.885615]
final_conv.0.block.0.weight[66, 20, 0:3] = [0.915743, 2.014634, 3.113526]
final_conv.0.block.0.weight[70, 20, 0:3] = [-0.915743, -2.014634, -3.113526]
final_conv.0.block.0.weight[96, 18, 0:3] = [-0.730297, -0.730297, 3.651484]
final_conv.0.block.0.weight[100, 18, 0:3] = [0.730297, 0.730297, -3.651484]
final_conv.0.block.0.weight[96, 20, 0:3] = [-0.755141, -0.755141, -0.755141]
final_conv.0.block.0.weight[100, 20, 0:3] = [0.755141, 0.755141, 0.755141]
final_conv.0.block.0.weight[98, 18, 0:3] = [1.417835, 0.202548, -1.012739]
final_conv.0.block.0.weight[102, 18, 0:3] = [-1.417835, -0.202548, 1.012739]
final_conv.0.block.0.weight[98, 20, 0:3] = [-1.047192, -2.303822, 2.722699]
final_conv.0.block.0.weight[102, 20, 0:3] = [1.047192, 2.303822, -2.722699]
final_conv.0.block.0.weight[65, 19, 0:3] = [1.632993, 1.632993, 1.632993]
final_conv.0.block.0.weight[69, 19, 0:3] = [-1.632993, -1.632993, -1.632993]
final_conv.0.block.0.weight[65, 21, 0:3] = [1.659985, 1.659985, 1.659985]
final_conv.0.block.0.weight[69, 21, 0:3] = [-1.659985, -1.659985, -1.659985]
final_conv.0.block.0.weight[67, 19, 0:3] = [-1.239861, -0.177123, 0.885615]
final_conv.0.block.0.weight[71, 19, 0:3] = [1.239861, 0.177123, -0.885615]
final_conv.0.block.0.weight[67, 21, 0:3] = [0.900253, 1.980557, 3.06086]
final_conv.0.block.0.weight[71, 21, 0:3] = [-0.900253, -1.980557, -3.06086]
final_conv.0.block.0.weight[97, 19, 0:3] = [-0.730297, -0.730297, 3.651484]
final_conv.0.block.0.weight[101, 19, 0:3] = [0.730297, 0.730297, -3.651484]
final_conv.0.block.0.weight[97, 21, 0:3] = [-0.742368, -0.742368, -0.742368]
final_conv.0.block.0.weight[101, 21, 0:3] = [0.742368, 0.742368, 0.742368]
final_conv.0.block.0.weight[99, 19, 0:3] = [1.417835, 0.202548, -1.012739]
final_conv.0.block.0.weight[103, 19, 0:3] = [-1.417835, -0.202548, 1.012739]
final_conv.0.block.0.weight[99, 21, 0:3] = [-1.029479, -2.264853, 2.676645]
final_conv.0.block.0.weight[103, 21, 0:3] = [1.029479, 2.264853, -2.676645]
final_conv.0.block.1.weight[0:128] = 0
final_conv.0.block.1.bias[0:128] = 0
final_conv.0.block.0.bias[28:30] = 0.158745
final_conv.0.block.0.bias[30:32] = -0.158745
final_conv.0.block.1.weight[0:28] = 0.437556
final_conv.0.block.0.bias[40:52] = 0.161658
final_conv.0.block.0.bias[52:64] = -0.161658
final_conv.0.block.1.weight[32:40] = 0.234507
final_conv.0.block.0.bias[72:84] = 2.309401
final_conv.0.block.0.bias[84:96] = -2.309401
final_conv.0.block.1.weight[64:72] = 0.345666
final_conv.0.block.0.bias[104:116] = 0.069282
final_conv.0.block.0.bias[116:128] = -0.069282
final_conv.0.block.1.weight[96:104] = 0.237795
final_conv.1.weight[:, :, 0] *= 0.1
final_conv.1.bias[:] = 0
final_conv.1.weight[:, 0:28, 0] = 0
final_conv.1.weight[:, 32:40, 0] = 0
final_conv.1.weight[:, 64:72, 0] = 0
final_conv.1.weight[:, 96:104, 0] = 0
final_conv.1.weight[2, 0:14, 0] = [0, 0, 0, 0, 0, 0, 1.509943, 0, 0, 0, 0, 0, 0, 0]
final_conv.1.weight[2, 14:28, 0] = [0, 0, 0, 0, 0, 0, -1.509943, 0, 0, 0, 0, 0, 0, 0]
final_conv.1.weight[2, 32:36, 0] = [0.543527, 0, 0.090281, 0.55108]
final_conv.1.weight[2, 36:40, 0] = [-0.543527, 0, -0.090281, -0.55108]
final_conv.1.weight[3, 0:14, 0] = [0.283638, -0.15034, 0.104159, 0.343902, 0.259869, -0.12294, 0.001827, 0.02632, 0.004506, -0.22173, 0.997817, -0.291244, -0.532792, -0.723991]
final_conv.1.weight[3, 14:28, 0] = [-0.283638, 0.15034, -0.104159, -0.343902, -0.259869, 0.12294, -0.001827, -0.02632, -0.004506, 0.22173, -0.997817, 0.291244, 0.532792, 0.723991]
final_conv.1.weight[3, 32:36, 0] = [0, 0.562985, 0.554843, -0.095903]
final_conv.1.weight[3, 36:40, 0] = [0, -0.562985, -0.554843, 0.095903]
final_conv.1.weight[4, 0:14, 0] = [-0.072149, -0.444797, -0.437275, -0.413926, -0.313699, -0.318613, 0.002703, 0.291264, -0.080522, 0.105034, -0.365677, -0.410006, -0.912928, -0.351576]
final_conv.1.weight[4, 14:28, 0] = [0.072149, 0.444797, 0.437275, 0.413926, 0.313699, 0.318613, -0.002703, -0.291264, 0.080522, -0.105034, 0.365677, 0.410006, 0.912928, 0.351576]
final_conv.1.weight[4, 32:36, 0] = [0.492926, 0, -0.601145, -0.395091]
final_conv.1.weight[4, 36:40, 0] = [-0.492926, 0, 0.601145, 0.395091]
final_conv.1.weight[5, 0:14, 0] = [0.621694, 0.44724, -0.325825, -0.049314, -0.259179, 0.338428, -0.191514, -0.979928, -0.253724, -0.244217, -0.246189, -0.034358, -0.25102, -0.177222]
final_conv.1.weight[5, 14:28, 0] = [-0.621694, -0.44724, 0.325825, 0.049314, 0.259179, -0.338428, 0.191514, 0.979928, 0.253724, 0.244217, 0.246189, 0.034358, 0.25102, 0.177222]
final_conv.1.weight[5, 32:36, 0] = [0, 0.482272, -0.392074, 0.588975]
final_conv.1.weight[5, 36:40, 0] = [0, -0.482272, 0.392074, -0.588975]
final_conv.1.weight[6, 0:14, 0] = [0.697026, -0.376171, -0.103735, 0.291018, -0.594893, -0.047137, -0.07198, -0.002326, -0.494691, 0.231731, -0.155609, 0.80269, 0.032733, 0.156281]
final_conv.1.weight[6, 14:28, 0] = [-0.697026, 0.376171, 0.103735, -0.291018, 0.594893, 0.047137, 0.07198, 0.002326, 0.494691, -0.231731, 0.155609, -0.80269, -0.032733, -0.156281]
final_conv.1.weight[6, 32:36, 0] = [0.516622, 0, 0.611249, -0.412456]
final_conv.1.weight[6, 36:40, 0] = [-0.516622, 0, -0.611249, 0.412456]
final_conv.1.weight[7, 0:14, 0] = [0.543001, 0.076748, 0.433944, -0.43205, -0.159849, 0.530325, 0.246804, 0.163492, -0.119552, 0.347573, 0.448124, -0.501532, 0.224893, 0.617181]
final_conv.1.weight[7, 14:28, 0] = [-0.543001, -0.076748, -0.433944, 0.43205, 0.159849, -0.530325, -0.246804, -0.163492, 0.119552, -0.347573, -0.448124, 0.501532, -0.224893, -0.617181]
final_conv.1.weight[7, 32:36, 0] = [0, 0.506594, -0.413845, -0.608436]
final_conv.1.weight[7, 36:40, 0] = [0, -0.506594, 0.413845, 0.608436]
final_conv.1.weight[8, 0:14, 0] = [-0.120617, 0.151538, -0.185766, 0.965146, 0.657633, 0.250974, -0.168654, -0.140218, 0.042299, 0.017876, -0.166739, -0.3475, -0.408616, 0.757866]
final_conv.1.weight[8, 14:28, 0] = [0.120617, -0.151538, 0.185766, -0.965146, -0.657633, -0.250974, 0.168654, 0.140218, -0.042299, -0.017876, 0.166739, 0.3475, 0.408616, -0.757866]
final_conv.1.weight[8, 32:36, 0] = [0.64647, 0, -0.014945, -0.173054]
final_conv.1.weight[8, 36:40, 0] = [-0.64647, 0, 0.014945, 0.173054]
final_conv.1.weight[9, 0:14, 0] = [-0.561982, -0.444555, 0.725555, 0.33901, -0.142404, -0.680962, 0.007291, -0.513086, -0.546891, 0.190778, -0.261509, -0.203068, 0.262038, 0.016774]
final_conv.1.weight[9, 14:28, 0] = [0.561982, 0.444555, -0.725555, -0.33901, 0.142404, 0.680962, -0.007291, 0.513086, 0.546891, -0.190778, 0.261509, 0.203068, -0.262038, -0.016774]
final_conv.1.weight[9, 32:36, 0] = [0, 0.659697, -0.18896, 0.01098]
final_conv.1.weight[9, 36:40, 0] = [0, -0.659697, 0.18896, -0.01098]
final_conv.1.weight[10, 0:14, 0] = [-0.238946, -0.440202, -0.121413, -0.339174, -0.329488, -0.220035, -0.451283, -0.026109, 0.175946, -0.041878, 0.8506, 0.171112, -0.073316, 0.695352]
final_conv.1.weight[10, 14:28, 0] = [0.238946, 0.440202, 0.121413, 0.339174, 0.329488, 0.220035, 0.451283, 0.026109, -0.175946, 0.041878, -0.8506, -0.171112, 0.073316, -0.695352]
final_conv.1.weight[10, 32:36, 0] = [0.475229, 0, -0.140251, 0.790765]
final_conv.1.weight[10, 36:40, 0] = [-0.475229, 0, 0.140251, -0.790765]
final_conv.1.weight[11, 0:14, 0] = [-0.393398, -0.397677, -0.044071, -0.171266, -0.479905, 0.712305, -0.098393, 0.208578, 0.163382, -0.573843, -0.520606, -0.495748, 0.025671, 0.145617]
final_conv.1.weight[11, 14:28, 0] = [0.393398, 0.397677, 0.044071, 0.171266, 0.479905, -0.712305, 0.098393, -0.208578, -0.163382, 0.573843, 0.520606, 0.495748, -0.025671, -0.145617]
final_conv.1.weight[11, 32:36, 0] = [0, 0.478022, 0.780309, 0.141758]
final_conv.1.weight[11, 36:40, 0] = [0, -0.478022, -0.780309, -0.141758]
final_conv.1.weight[12, 0:14, 0] = [0.332641, 0.19137, 0.671209, -0.838549, 0.630254, -0.393483, -0.219315, -0.28623, 0.336888, -0.227541, -0.373308, 0.034928, -0.118926, 0.060405]
final_conv.1.weight[12, 14:28, 0] = [-0.332641, -0.19137, -0.671209, 0.838549, -0.630254, 0.393483, 0.219315, 0.28623, -0.336888, 0.227541, 0.373308, -0.034928, 0.118926, -0.060405]
final_conv.1.weight[12, 32:36, 0] = [0.606381, 0, 0.455698, -0.07181]
final_conv.1.weight[12, 36:40, 0] = [-0.606381, 0, -0.455698, 0.07181]
final_conv.1.weight[13, 0:14, 0] = [-0.458934, -0.384106, -0.722219, -0.445304, 0.714447, 0.260456, 0.171703, -0.351677, -0.103988, -0.079782, 0.125043, 0.64666, 0.231282, 0.01123]
final_conv.1.weight[13, 14:28, 0] = [0.458934, 0.384106, 0.722219, 0.445304, -0.714447, -0.260456, -0.171703, 0.351677, 0.103988, 0.079782, -0.125043, -0.64666, -0.231282, -0.01123]
final_conv.1.weight[13, 32:36, 0] = [0, 0.59789, -0.084006, -0.4567]
final_conv.1.weight[13, 36:40, 0] = [0, -0.59789, 0.084006, 0.4567]
final_conv.1.weight[14, 0:14, 0] = [-0.46848, 0.149282, 0.748717, 0.165642, -0.193141, 0.809712, -0.154155, 0.067176, 0.201608, -0.055889, 0.110651, 0.624546, -0.146759, -0.55406]
final_conv.1.weight[14, 14:28, 0] = [0.46848, -0.149282, -0.748717, -0.165642, 0.193141, -0.809712, 0.154155, -0.067176, -0.201608, 0.055889, -0.110651, -0.624546, 0.146759, 0.55406]
final_conv.1.weight[14, 32:36, 0] = [0.58075, 0, -0.467867, -0.073762]
final_conv.1.weight[14, 36:40, 0] = [-0.58075, 0, 0.467867, 0.073762]
final_conv.1.weight[15, 0:14, 0] = [0.007989, 0.519635, 0.027821, -0.103613, 0.321668, -0.116615, -0.165679, 1.04328, -0.785876, -0.14983, -0.192266, 0.306918, -0.158711, 0.117183]
final_conv.1.weight[15, 14:28, 0] = [-0.007989, -0.519635, -0.027821, 0.103613, -0.321668, 0.116615, 0.165679, -1.04328, 0.785876, 0.14983, 0.192266, -0.306918, 0.158711, -0.117183]
final_conv.1.weight[15, 32:36, 0] = [0, 0.5803, -0.083823, 0.467688]
final_conv.1.weight[15, 36:40, 0] = [0, -0.5803, 0.083823, -0.467688]
final_conv.1.weight[16, 0:14, 0] = [0.383164, -0.391873, -0.266991, 0.12973, 0.321779, 0.110166, -0.327021, 0.279637, -0.007742, 0.165876, -0.091968, -0.464197, 1.022629, -0.593146]
final_conv.1.weight[16, 14:28, 0] = [-0.383164, 0.391873, 0.266991, -0.12973, -0.321779, -0.110166, 0.327021, -0.279637, 0.007742, -0.165876, 0.091968, 0.464197, -1.022629, 0.593146]
final_conv.1.weight[16, 32:36, 0] = [0.638484, 0, -0.22241, 0.302732]
final_conv.1.weight[16, 36:40, 0] = [-0.638484, 0, 0.22241, -0.302732]
final_conv.1.weight[17, 0:14, 0] = [-0.123849, 0.328246, -0.195895, 0.023117, -0.132258, -0.074214, -0.099187, 0.095815, 0.762727, 1.212024, -0.214798, 0.111619, -0.108712, -0.096754]
final_conv.1.weight[17, 14:28, 0] = [0.123849, -0.328246, 0.195895, -0.023117, 0.132258, 0.074214, 0.099187, -0.095815, -0.762727, -1.212024, 0.214798, -0.111619, 0.108712, 0.096754]
final_conv.1.weight[17, 32:36, 0] = [0, 0.646141, 0.291482, 0.224018]
final_conv.1.weight[17, 36:40, 0] = [0, -0.646141, -0.291482, -0.224018]
final_conv.1.weight[18, 0:14, 0] = [-0.538604, 1.003092, -0.393375, -0.139539, -0.494372, -0.31244, -0.052648, -0.146017, -0.231582, -0.17286, 0.324318, -0.274759, 0.414544, -0.112124]
final_conv.1.weight[18, 14:28, 0] = [0.538604, -1.003092, 0.393375, 0.139539, 0.494372, 0.31244, 0.052648, 0.146017, 0.231582, 0.17286, -0.324318, 0.274759, -0.414544, 0.112124]
final_conv.1.weight[18, 32:36, 0] = [0.570524, 0, 0.254449, -0.460137]
final_conv.1.weight[18, 36:40, 0] = [-0.570524, 0, -0.254449, 0.460137]
final_conv.1.weight[19, 0:14, 0] = [0.314724, 0.053279, -0.066348, 0.395628, -0.262929, -0.531891, 0.119575, 0.2834, 0.883612, -0.7842, -0.132171, 0.30516, 0.264127, 0.158344]
final_conv.1.weight[19, 14:28, 0] = [-0.314724, -0.053279, 0.066348, -0.395628, 0.262929, 0.531891, -0.119575, -0.2834, -0.883612, 0.7842, 0.132171, -0.30516, -0.264127, -0.158344]
final_conv.1.weight[19, 32:36, 0] = [0, 0.552801, -0.454863, -0.253114]
final_conv.1.weight[19, 36:40, 0] = [0, -0.552801, 0.454863, 0.253114]
final_conv.1.weight[20, 64, 0] = 0.693685
final_conv.1.weight[20, 68, 0] = -0.693685
final_conv.1.weight[0, 66, 0] = 1.237009
final_conv.1.weight[0, 70, 0] = -1.237009
final_conv.1.weight[20, 96, 0] = 1.551126
final_conv.1.weight[20, 100, 0] = -1.551126
final_conv.1.weight[0, 98, 0] = 1.081733
final_conv.1.weight[0, 102, 0] = -1.081733
final_conv.1.weight[21, 65, 0] = 0.693685
final_conv.1.weight[21, 69, 0] = -0.693685
final_conv.1.weight[1, 67, 0] = 1.258293
final_conv.1.weight[1, 71, 0] = -1.258293
final_conv.1.weight[21, 97, 0] = 1.551126
final_conv.1.weight[21, 101, 0] = -1.551126
final_conv.1.weight[1, 99, 0] = 1.100345
final_conv.1.weight[1, 103, 0] = -1.100345
# ===== PART 2: re-scaling of the pathway signals (12 lines; the starting function stays the same) =====
# copy lanes: 3 x the (rotated) input from here to the last block
down_modules.0.0.residual_conv.weight[32:54, :, 0] *= 3
# last block: floors x 3, so that 3 x r is normalised exactly as r was (GroupNorm removes the scale)
final_conv.0.block.0.bias[0:128] *= 3
# broadcast observation in the decoder: x 1.5 here and x 2 on the +/- copies at the 4-long level = x 3, matching the copy lanes
up_modules.0.0.residual_conv.weight[0:7, 7:105, 0] *= 1.5
mid_modules.0.blocks.1.block.1.weight[7:105] *= 2
# gated observation: +/- pairs x 2 at level 0, x 3 in total at levels 1 and 2 (the reference channel 12 is not a pair: x 3 in the stride-2 conv only)
down_modules.0.0.blocks.1.block.1.weight[0:12] *= 2
down_modules.0.2.conv.weight[44:50, 0:12, :] *= 1.5
down_modules.0.2.conv.weight[50, 12, :] *= 3
# the reference constants of the group that reads the gated observation follow it (x 3)
mid_modules.0.blocks.0.block.0.bias[14:128] *= 3
# FiLM scale of the gate signal channels 1 -> 6, divided out in the next convolution
down_modules.0.0.cond_encoder.1.bias[0:12] *= 6
down_modules.0.0.blocks.1.block.0.weight[0:32, 0:12, :] *= 0.166667
# sqrt(alpha_bar) FiLM scale x 3, with the reference constants of the next group x 3
mid_modules.0.cond_encoder.1.weight[0:14, 0:2] *= 3
mid_modules.0.blocks.1.block.0.bias[105:127] *= 3
```
