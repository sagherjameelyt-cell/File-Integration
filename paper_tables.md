### Table 2. Rule-engine ablation (correct / silent-wrong %, repository-clustered 95% CI)

| data                    | variant   | correct % [95% CI]   |   silent wrong % |   refused_% |
|:------------------------|:----------|:---------------------|-----------------:|------------:|
| Bench clean (apply)     | R1        | 100.0 [100.0, 100.0] |             0    |         0   |
| Bench clean (apply)     | R2        | 96.1 [95.1, 97.0]    |             2.03 |         1.9 |
| Bench clean (apply)     | R3        | 100.0 [100.0, 100.0] |             0    |         0   |
| Bench clean (apply)     | R4        | 96.9 [96.0, 97.6]    |             1.19 |         1.9 |
| Bench clean (apply)     | R4G       | 95.4 [94.4, 96.3]    |             0.84 |         3.8 |
| Bench clean (apply)     | SR        | 97.8 [97.0, 98.5]    |             0.22 |         2   |
| Bench clean (apply)     | R5G       | 92.9 [90.1, 94.9]    |             3.23 |         3.8 |
| Bench clean (apply)     | SR5       | 97.8 [97.0, 98.5]    |             0.22 |         2   |
| Bench realistic (apply) | R1        | 18.1 [17.2, 19.1]    |            60.85 |        21.1 |
| Bench realistic (apply) | R2        | 70.3 [68.7, 72.0]    |            27.68 |         2   |
| Bench realistic (apply) | R3        | 32.2 [30.6, 33.8]    |            67.38 |         0.4 |
| Bench realistic (apply) | R4        | 90.1 [89.0, 91.2]    |             5.55 |         4.4 |
| Bench realistic (apply) | R4G       | 88.5 [87.4, 89.7]    |             2.27 |         9.2 |
| Bench realistic (apply) | SR        | 90.2 [89.0, 91.4]    |             3.08 |         6.7 |
| Bench realistic (apply) | R5G       | 86.8 [84.0, 88.9]    |             4.92 |         8.3 |
| Bench realistic (apply) | SR5       | 90.2 [89.0, 91.4]    |             3.08 |         6.7 |
| aiXapply main (1,637)   | R1        | 50.2 [47.8, 52.7]    |            15.15 |        34.6 |
| aiXapply main (1,637)   | R2        | 56.3 [53.8, 58.6]    |             9.41 |        34.3 |
| aiXapply main (1,637)   | R3        | 51.4 [49.0, 53.8]    |            15.7  |        32.9 |
| aiXapply main (1,637)   | R4        | 56.6 [54.2, 58.9]    |             3.6  |        39.8 |
| aiXapply main (1,637)   | R4G       | 56.4 [54.0, 58.8]    |             2.26 |        41.3 |
| aiXapply main (1,637)   | SR        | 57.2 [54.7, 59.6]    |             6.11 |        36.7 |
| aiXapply main (1,637)   | R5G       | 58.8 [56.4, 61.1]    |             8.86 |        32.4 |
| aiXapply main (1,637)   | SR5       | 59.7 [57.4, 62.1]    |            10.08 |        30.2 |

### Table 3. Safety-gate ablation (V1 big deletion, V2 syntax, V3 placeholder left)

| data                    | gates_on   |   correct_% |   silent_wrong_% |   refused_% |   precision_when_applied_% |
|:------------------------|:-----------|------------:|-----------------:|------------:|---------------------------:|
| Bench realistic (apply) | none       |        90.1 |             5.55 |         4.4 |                       94.2 |
| Bench realistic (apply) | V1         |        89   |             2.66 |         8.4 |                       97.1 |
| Bench realistic (apply) | V2         |        89.6 |             3.32 |         7   |                       96.4 |
| Bench realistic (apply) | V3         |        90.1 |             5.55 |         4.4 |                       94.2 |
| Bench realistic (apply) | V1+V2      |        88.5 |             2.27 |         9.2 |                       97.5 |
| Bench realistic (apply) | V1+V3      |        89   |             2.66 |         8.4 |                       97.1 |
| Bench realistic (apply) | V2+V3      |        89.6 |             3.32 |         7   |                       96.4 |
| Bench realistic (apply) | V1+V2+V3   |        88.5 |             2.27 |         9.2 |                       97.5 |
| aiXapply main (1,637)   | none       |        56.6 |             3.6  |        39.8 |                       94   |
| aiXapply main (1,637)   | V1         |        56.5 |             2.75 |        40.7 |                       95.4 |
| aiXapply main (1,637)   | V2         |        56.6 |             3.05 |        40.4 |                       94.9 |
| aiXapply main (1,637)   | V3         |        56.6 |             3.6  |        39.8 |                       94   |
| aiXapply main (1,637)   | V1+V2      |        56.4 |             2.26 |        41.3 |                       96.1 |
| aiXapply main (1,637)   | V1+V3      |        56.5 |             2.75 |        40.7 |                       95.4 |
| aiXapply main (1,637)   | V2+V3      |        56.6 |             3.05 |        40.4 |                       94.9 |
| aiXapply main (1,637)   | V1+V2+V3   |        56.4 |             2.26 |        41.3 |                       96.1 |

### Table 4. Robustness to snippet noise (R4G, SafeApply-Bench apply rows)

| perturbation      |    n | correct % [95% CI]   |   silent_wrong_% |   refused_% |
|:------------------|-----:|:---------------------|-----------------:|------------:|
| P0_clean          | 2262 | 95.4 [94.4, 96.3]    |             0.84 |         3.8 |
| P1_wording        | 2242 | 95.5 [94.5, 96.4]    |             0.8  |         3.7 |
| P2_no_boundary_ph | 2262 | 87.6 [85.7, 89.5]    |             1.5  |        10.9 |
| P3_indent_drift   | 1541 | 91.0 [89.2, 92.8]    |             4.41 |         4.5 |
| P4_short_context  |  867 | 70.1 [64.8, 75.0]    |             0.69 |        29.2 |
| P5_combo          | 2262 | 87.8 [86.2, 89.5]    |             3.63 |         8.5 |

### Table 5. Router comparison on 600 aiXapply main files (aiXapply-4B RL)

| router                                     |   accuracy_% |   change_pts | change_ci95    |   heavy_calls_saved_% |   aix_gpu_seconds_saved_% |   generated_tokens_saved_% |
|:-------------------------------------------|-------------:|-------------:|:---------------|----------------------:|--------------------------:|---------------------------:|
| A aiXapply only                            |         93.3 |         0    | (0.0, 0.0)     |                   0   |                       0   |                        0   |
| B R4G -> aiXapply                          |         93.5 |         0.17 | (-1.33, 1.67)  |                  63.5 |                      58.6 |                       62.2 |
| C R4G -> model(gated) -> aiXapply          |         89.2 |        -4.17 | (-6.67, -1.67) |                  81.7 |                      73.8 |                       75.6 |
| D R4G -> model if prompt<=500 -> aiXapply  |         93.5 |         0.17 | (-1.33, 1.67)  |                  63.8 |                      58.7 |                       62.4 |
| D R4G -> model if prompt<=1000 -> aiXapply |         93.2 |        -0.17 | (-2.0, 1.67)   |                  69.3 |                      63.3 |                       66.7 |
| D R4G -> model if prompt<=1500 -> aiXapply |         92   |        -1.33 | (-3.33, 0.83)  |                  74.7 |                      66.9 |                       70.5 |
| D R4G -> model if prompt<=2000 -> aiXapply |         91.3 |        -2    | (-4.17, 0.17)  |                  77   |                      69.5 |                       72.6 |
| D R4G -> model if prompt<=3000 -> aiXapply |         89.8 |        -3.5  | (-5.83, -1.17) |                  80.3 |                      72.3 |                       74.9 |

### Table 6. SafeApply small model (Qwen3-1.7B + LoRA), gated: Chunk 7 vs 7b

| set         |   correct_% (ch7) |   applied_wrong_% (ch7) |   refused_% (ch7) |   correct_% (ch7b) |   applied_wrong_% (ch7b) |   refused_% (ch7b) |
|:------------|------------------:|------------------------:|------------------:|-------------------:|-------------------------:|-------------------:|
| c4_test     |              72.3 |                    13.3 |              14.3 |               75.7 |                     11.7 |               12.7 |
| c4_abstain  |              72   |                    28   |              72   |               73   |                     27   |               73   |
| c4_ood      |              70   |                     9   |              21   |               74   |                      7.5 |               18.5 |
| fresh_main  |              44.7 |                    14.7 |              40.7 |               50.3 |                     17.3 |               32.3 |
| hard        |              12.7 |                    15.3 |              72   |               15.3 |                     14.7 |               70   |
| long        |              35   |                    22   |              43   |               35.5 |                     20.5 |               44   |
| refuse      |              89.3 |                    10.7 |              89.3 |               90   |                     10   |               90   |
| aix_main600 |              30.2 |                    13.8 |              56   |               43.5 |                     17.5 |               39   |
| aix_long51  |              27.5 |                     3.9 |              68.6 |               35.3 |                     23.5 |               41.2 |
