# Push-T runs

One folder per run; each folder's README is the full table for that run (settings, machine, time, results) and the folder holds its result files. 78 runs, 66 completed; 53 of them belong to the short-budget sweep, listed in the second half of this page.

## Full-length runs

| run | condition | demos | seed | machine | state | steps done | planned | validation every (steps) | started (UTC) | record made (UTC) | wall h | restarts | first score | best | last | mean last 10 | steps to 0.9 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [a40_random_d90_s42](a40_random_d90_s42/) | random | 90 | 42 | iris6 A40 | running | 69215 | 210000 | 42 | 2026-11-17 05:49 | 2026-11-17 13:01 | 7.20 | 0 | 0.116 | 0.932 | 0.896 | 0.894 | 14742 |
| [ws17_random_d90_s42](ws17_random_d90_s42/) | random | 90 | 42 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-17 05:33 | 2026-11-17 17:37 | 11.74 | 0 | 0.116 | 0.970 | 0.934 | 0.928 | 6342 |
| [ws17_random_d90_s43](ws17_random_d90_s43/) | random | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-17 05:33 | 2026-11-17 17:37 | 11.74 | 0 | 0.110 | 0.956 | 0.831 | 0.846 | 8442 |
| [a40_random_d90_s44](a40_random_d90_s44/) | random | 90 | 44 | iris6 A40 | running | 68627 | 210000 | 42 | 2026-11-17 05:49 | 2026-11-17 13:01 | 7.20 | 0 | 0.124 | 0.937 | 0.897 | 0.917 | 12642 |
| [a40_random_d90_s45](a40_random_d90_s45/) | random | 90 | 45 | iris6 A40 | running | 68627 | 210000 | 42 | 2026-11-17 05:49 | 2026-11-17 13:01 | 7.20 | 0 | 0.108 | 0.936 | 0.887 | 0.889 | 8442 |
| [a40_random_d90_s46](a40_random_d90_s46/) | random | 90 | 46 | iris6 A40 | running | 69276 | 210000 | 42 | 2026-11-17 05:49 | 2026-11-17 13:01 | 7.20 | 0 | 0.125 | 0.934 | 0.897 | 0.906 | 10542 |
| [a40_written_d_d90_s42](a40_written_d_d90_s42/) | d | 90 | 42 | iris6 A40 | running | 62797 | 210000 | 42 | 2026-11-17 06:11 | 2026-11-17 13:01 | 6.83 | 0 | 0.102 | 0.972 | 0.920 | 0.924 | 4242 |
| [ws17_written_d_d90_s43](ws17_written_d_d90_s43/) | d | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-17 17:21 | 2026-11-18 03:05 | 9.70 | 0 | 0.100 | 0.957 | 0.946 | 0.933 | 8442 |
| [a40_written_c_d90_s42](a40_written_c_d90_s42/) | c | 90 | 42 | iris6 A40 | running | 21041 | 210000 | 42 | 2026-11-17 09:57 | 2026-11-17 13:01 | 3.05 | 0 | 0.124 | 0.938 | 0.927 | 0.830 | 6342 |
| [a40_written_b_d90_s42](a40_written_b_d90_s42/) | b | 90 | 42 | iris6 A40 | running | 49415 | 210000 | 42 | 2026-11-17 07:15 | 2026-11-17 13:01 | 5.77 | 0 | 0.123 | 0.940 | 0.919 | 0.927 | 10542 |
| [ws17_written_b_d90_s43](ws17_written_b_d90_s43/) | b | 90 | 43 | ws17 RTX A5000 | completed | 210000 | 210000 | 42 | 2026-11-17 17:21 | 2026-11-18 03:05 | 9.70 | 0 | 0.128 | 0.958 | 0.922 | 0.920 | 10542 |
| [a40_written_a_d90_s42](a40_written_a_d90_s42/) | a | 90 | 42 | iris6 A40 | running | 18684 | 210000 | 42 | 2026-11-17 10:14 | 2026-11-17 13:01 | 2.79 | 0 | 0.120 | 0.915 | 0.915 | 0.814 | 4242 |
| [a40_written_p_d90_s42](a40_written_p_d90_s42/) | p | 90 | 42 | iris6 A40 | running | 11613 | 210000 | 42 | 2026-11-17 11:05 | 2026-11-17 13:01 | 1.94 | 0 | 0.190 | 0.190 | 0.088 | 0.126 | not reached |
| [pc_random_d30_s42](pc_random_d30_s42/) | random | 30 | 42 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-17 12:22 | 2026-11-18 02:25 | 13.64 | 1 | 0.115 | 0.625 | 0.570 | 0.546 | not reached |
| [pc_random_d30_s43](pc_random_d30_s43/) | random | 30 | 43 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-17 12:22 | 2026-11-18 02:25 | 13.64 | 1 | 0.128 | 0.653 | 0.576 | 0.598 | not reached |
| [pc_random_d30_s44](pc_random_d30_s44/) | random | 30 | 44 | PC RTX 5070 Ti | completed | 210000 | 210000 | 420 | 2026-11-17 12:22 | 2026-11-18 02:25 | 13.64 | 1 | 0.118 | 0.618 | 0.510 | 0.512 | not reached |
| [modal_written_e_d30_s44](modal_written_e_d30_s44/) | e | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 15:50 | 2026-11-17 20:46 | 4.87 | 0 | 0.104 | 0.616 | 0.479 | 0.500 | not reached |
| [modal_written_c_d30_s44](modal_written_c_d30_s44/) | c (90-demo network) | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 12:32 | 2026-11-17 20:33 | 4.89 | 0 | 0.108 | 0.672 | 0.566 | 0.567 | not reached |
| [modal_written_b_d30_s44](modal_written_b_d30_s44/) | b (90-demo network) | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 12:32 | 2026-11-17 20:32 | 5.59 | 0 | 0.129 | 0.594 | 0.497 | 0.495 | not reached |
| [modal_written_a_d30_s44](modal_written_a_d30_s44/) | a (90-demo network) | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 12:32 | 2026-11-17 20:32 | 5.62 | 0 | 0.105 | 0.626 | 0.495 | 0.497 | not reached |
| [modal_written_f_d30_s44](modal_written_f_d30_s44/) | f (90-demo network) | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 15:50 | 2026-11-17 20:46 | 4.88 | 0 | 0.113 | 0.620 | 0.522 | 0.533 | not reached |
| [modal_written_p_d30_s44](modal_written_p_d30_s44/) | p | 30 | 44 | Modal A10G | completed | 210000 | 210000 | 420 | 2026-11-17 12:31 | 2026-11-17 17:39 | 4.92 | 1 | 0.220 | 0.220 | 0.107 | 0.098 | not reached |
| [a40_random_d10_s42](a40_random_d10_s42/) | random | 10 | 42 | iris6 A40 | running | 2104 | 210000 | 420 | 2026-11-17 12:38 | 2026-11-17 13:01 | 0.34 | 0 | 0.118 | 0.118 | 0.118 | 0.118 | not reached |
| [a40_random_d10_s43](a40_random_d10_s43/) | random | 10 | 43 | iris6 A40 | running | 2104 | 210000 | 420 | 2026-11-17 12:38 | 2026-11-17 13:01 | 0.34 | 0 | 0.113 | 0.113 | 0.113 | 0.113 | not reached |
| [a40_random_d10_s44](a40_random_d10_s44/) | random | 10 | 44 | iris6 A40 | running | 2104 | 210000 | 420 | 2026-11-17 12:38 | 2026-11-17 13:01 | 0.34 | 0 | 0.123 | 0.123 | 0.123 | 0.123 | not reached |

## Short-budget sweep

Each run trains for the stated number of gradient steps in total, with its own learning-rate schedule (cosine to zero at the run's last step, warm-up as listed per run), and is scored at its last step. Cells: mean score at the last step over the finished seeds (number of seeds; lowest to highest).

| condition | group | 462 steps | 1092 steps | 2142 steps |
|---|---|---|---|---|
| random | no writer | 0.135 (5; 0.12 to 0.15) | 0.247 (5; 0.21 to 0.27) | 0.227 (1; 0.23 to 0.23) |
| d | writer needs no finished run | 0.273 (5; 0.23 to 0.31) | 0.319 (5; 0.30 to 0.36) | 0.350 (1; 0.35 to 0.35) |
| c | writer needs no finished run | 0.252 (5; 0.23 to 0.28) | 0.326 (5; 0.27 to 0.35) |  |
| b | writer reads finished runs | 0.236 (5; 0.19 to 0.29) | 0.652 (5; 0.55 to 0.69) | 0.835 (1; 0.84 to 0.84) |
| a | writer reads finished runs | 0.283 (5; 0.24 to 0.32) | 0.742 (5; 0.68 to 0.80) |  |

| run | condition | seed | budget (steps) | warm-up (steps) | evaluation every (steps) | machine | state | steps done | started (UTC) | wall min | restarts | first score | best | score at last step |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [pc_sb11_random_d90_s42](pc_sb11_random_d90_s42/) | random | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:14 | 3.9 | 0 | 0.122 | 0.159 | 0.134 |
| [pc_sb11_random_d90_s43](pc_sb11_random_d90_s43/) | random | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:19 | 4.7 | 0 | 0.116 | 0.134 | 0.134 |
| [pc_sb11_random_d90_s44](pc_sb11_random_d90_s44/) | random | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:28 | 5.0 | 0 | 0.115 | 0.122 | 0.118 |
| [pc_sb11_random_d90_s45](pc_sb11_random_d90_s45/) | random | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:39 | 5.0 | 0 | 0.099 | 0.154 | 0.154 |
| [pc_sb11_random_d90_s46](pc_sb11_random_d90_s46/) | random | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:45 | 5.0 | 0 | 0.136 | 0.136 | 0.133 |
| [pc_sb11_written_d_d90_s42](pc_sb11_written_d_d90_s42/) | d | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:13 | 4.4 | 0 | 0.112 | 0.305 | 0.305 |
| [pc_sb11_written_d_d90_s43](pc_sb11_written_d_d90_s43/) | d | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:23 | 4.9 | 0 | 0.113 | 0.234 | 0.234 |
| [pc_sb11_written_d_d90_s44](pc_sb11_written_d_d90_s44/) | d | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:28 | 5.0 | 0 | 0.116 | 0.289 | 0.289 |
| [pc_sb11_written_d_d90_s45](pc_sb11_written_d_d90_s45/) | d | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:39 | 5.0 | 0 | 0.101 | 0.285 | 0.285 |
| [pc_sb11_written_d_d90_s46](pc_sb11_written_d_d90_s46/) | d | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:50 | 5.6 | 0 | 0.101 | 0.253 | 0.253 |
| [pc_sb11_written_c_d90_s42](pc_sb11_written_c_d90_s42/) | c | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:18 | 4.8 | 0 | 0.151 | 0.267 | 0.267 |
| [pc_sb11_written_c_d90_s43](pc_sb11_written_c_d90_s43/) | c | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:24 | 4.3 | 0 | 0.183 | 0.240 | 0.240 |
| [pc_sb11_written_c_d90_s44](pc_sb11_written_c_d90_s44/) | c | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:34 | 5.0 | 0 | 0.169 | 0.244 | 0.244 |
| [pc_sb11_written_c_d90_s45](pc_sb11_written_c_d90_s45/) | c | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:45 | 5.0 | 0 | 0.176 | 0.280 | 0.280 |
| [pc_sb11_written_c_d90_s46](pc_sb11_written_c_d90_s46/) | c | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:50 | 5.7 | 0 | 0.201 | 0.228 | 0.228 |
| [pc_sb11_written_b_d90_s42](pc_sb11_written_b_d90_s42/) | b | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:13 | 4.4 | 0 | 0.187 | 0.220 | 0.220 |
| [pc_sb11_written_b_d90_s43](pc_sb11_written_b_d90_s43/) | b | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:23 | 4.9 | 0 | 0.187 | 0.234 | 0.234 |
| [pc_sb11_written_b_d90_s44](pc_sb11_written_b_d90_s44/) | b | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:34 | 5.0 | 0 | 0.224 | 0.286 | 0.286 |
| [pc_sb11_written_b_d90_s45](pc_sb11_written_b_d90_s45/) | b | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:39 | 5.0 | 0 | 0.167 | 0.198 | 0.193 |
| [pc_sb11_written_b_d90_s46](pc_sb11_written_b_d90_s46/) | b | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:50 | 5.7 | 0 | 0.196 | 0.245 | 0.245 |
| [pc_sb11_written_a_d90_s42](pc_sb11_written_a_d90_s42/) | a | 42 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:18 | 4.8 | 0 | 0.271 | 0.291 | 0.242 |
| [pc_sb11_written_a_d90_s43](pc_sb11_written_a_d90_s43/) | a | 43 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:28 | 5.0 | 0 | 0.215 | 0.279 | 0.279 |
| [pc_sb11_written_a_d90_s44](pc_sb11_written_a_d90_s44/) | a | 44 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:34 | 5.0 | 0 | 0.279 | 0.281 | 0.256 |
| [pc_sb11_written_a_d90_s45](pc_sb11_written_a_d90_s45/) | a | 45 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:45 | 5.0 | 0 | 0.229 | 0.318 | 0.318 |
| [pc_sb11_written_a_d90_s46](pc_sb11_written_a_d90_s46/) | a | 46 | 462 | 46 | 210 | PC RTX 5070 Ti | completed | 462 | 2026-11-18 02:56 | 8.1 | 0 | 0.193 | 0.321 | 0.321 |
| [pc_sb26_random_d90_s42](pc_sb26_random_d90_s42/) | random | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 02:56 | 13.4 | 0 | 0.121 | 0.260 | 0.213 |
| [pc_sb26_random_d90_s43](pc_sb26_random_d90_s43/) | random | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:14 | 10.0 | 0 | 0.111 | 0.285 | 0.248 |
| [pc_sb26_random_d90_s44](pc_sb26_random_d90_s44/) | random | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:32 | 10.2 | 0 | 0.107 | 0.267 | 0.267 |
| [pc_sb26_random_d90_s45](pc_sb26_random_d90_s45/) | random | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:54 | 12.6 | 0 | 0.101 | 0.294 | 0.262 |
| [pc_sb26_random_d90_s46](pc_sb26_random_d90_s46/) | random | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:11 | 10.0 | 0 | 0.127 | 0.247 | 0.247 |
| [pc_sb26_written_d_d90_s42](pc_sb26_written_d_d90_s42/) | d | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 02:56 | 13.4 | 0 | 0.109 | 0.338 | 0.322 |
| [pc_sb26_written_d_d90_s43](pc_sb26_written_d_d90_s43/) | d | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:21 | 10.1 | 0 | 0.103 | 0.404 | 0.361 |
| [pc_sb26_written_d_d90_s44](pc_sb26_written_d_d90_s44/) | d | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:35 | 10.2 | 0 | 0.104 | 0.363 | 0.314 |
| [pc_sb26_written_d_d90_s45](pc_sb26_written_d_d90_s45/) | d | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:55 | 12.0 | 0 | 0.098 | 0.318 | 0.298 |
| [pc_sb26_written_d_d90_s46](pc_sb26_written_d_d90_s46/) | d | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:17 | 11.7 | 0 | 0.097 | 0.425 | 0.302 |
| [pc_sb26_written_c_d90_s42](pc_sb26_written_c_d90_s42/) | c | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:10 | 10.4 | 0 | 0.132 | 0.349 | 0.347 |
| [pc_sb26_written_c_d90_s43](pc_sb26_written_c_d90_s43/) | c | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:25 | 10.1 | 0 | 0.141 | 0.330 | 0.330 |
| [pc_sb26_written_c_d90_s44](pc_sb26_written_c_d90_s44/) | c | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:42 | 12.3 | 0 | 0.131 | 0.337 | 0.337 |
| [pc_sb26_written_c_d90_s45](pc_sb26_written_c_d90_s45/) | c | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:07 | 10.1 | 0 | 0.132 | 0.347 | 0.347 |
| [pc_sb26_written_c_d90_s46](pc_sb26_written_c_d90_s46/) | c | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:28 | 21.4 | 0 | 0.140 | 0.281 | 0.269 |
| [pc_sb26_written_b_d90_s42](pc_sb26_written_b_d90_s42/) | b | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:05 | 9.3 | 0 | 0.136 | 0.679 | 0.679 |
| [pc_sb26_written_b_d90_s43](pc_sb26_written_b_d90_s43/) | b | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:21 | 10.1 | 0 | 0.152 | 0.648 | 0.648 |
| [pc_sb26_written_b_d90_s44](pc_sb26_written_b_d90_s44/) | b | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:42 | 11.6 | 0 | 0.167 | 0.689 | 0.689 |
| [pc_sb26_written_b_d90_s45](pc_sb26_written_b_d90_s45/) | b | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:01 | 10.1 | 0 | 0.143 | 0.691 | 0.691 |
| [pc_sb26_written_b_d90_s46](pc_sb26_written_b_d90_s46/) | b | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:18 | 12.9 | 0 | 0.151 | 0.557 | 0.552 |
| [pc_sb26_written_a_d90_s42](pc_sb26_written_a_d90_s42/) | a | 42 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:10 | 10.4 | 0 | 0.247 | 0.742 | 0.742 |
| [pc_sb26_written_a_d90_s43](pc_sb26_written_a_d90_s43/) | a | 43 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:31 | 10.2 | 0 | 0.203 | 0.685 | 0.685 |
| [pc_sb26_written_a_d90_s44](pc_sb26_written_a_d90_s44/) | a | 44 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 03:46 | 14.4 | 0 | 0.206 | 0.801 | 0.801 |
| [pc_sb26_written_a_d90_s45](pc_sb26_written_a_d90_s45/) | a | 45 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:07 | 10.1 | 0 | 0.230 | 0.739 | 0.739 |
| [pc_sb26_written_a_d90_s46](pc_sb26_written_a_d90_s46/) | a | 46 | 1092 | 109 | 210 | PC RTX 5070 Ti | completed | 1092 | 2026-11-18 04:30 | 20.6 | 0 | 0.144 | 0.742 | 0.742 |
| [pc_sb51_random_d90_s42](pc_sb51_random_d90_s42/) | random | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 04:32 | 34.6 | 0 | 0.106 | 0.254 | 0.227 |
| [pc_sb51_written_d_d90_s42](pc_sb51_written_d_d90_s42/) | d | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 04:50 | 30.7 | 0 | 0.104 | 0.356 | 0.350 |
| [pc_sb51_written_b_d90_s42](pc_sb51_written_b_d90_s42/) | b | 42 | 2142 | 214 | 210 | PC RTX 5070 Ti | completed | 2142 | 2026-11-18 04:51 | 30.7 | 0 | 0.123 | 0.916 | 0.835 |
