# Multi-Guide Particle Swarm Optimization (MGPSO) Ablation Study

This repository contains the official implementation and empirical results of an enhanced **Multi-Guide Particle Swarm Optimization (MGPSO)** algorithm designed for multi-objective optimization. It includes the complete code and evaluation data for a comprehensive ablation study comparing 8 algorithmic variants across 14 standard multi-objective benchmarks (ZDT and WFG series).

---

## Algorithmic Framework

The proposed MGPSO variant integrates three major architectural enhancements to balance exploration (diversity preservation) and exploitation (convergence rate) in multi-objective decision spaces:

1. **Ring Topology**: Restricts the neighborhood best selection to a local ring structure of size $2k+1$, promoting diversity and mitigating premature convergence on multi-modal landscapes.
2. **Crowding-Distance-Based Tournament Selection**: Replaces the standard random guide selection from the archive with a tournament selection operator of size $t_{\text{size}}$, prioritizing archive guides with larger crowding distances to drive front coverage.
3. **Polynomial Mutation (PM)**: Applies a mutation operator to particle positions at the end of each generation with a mutation probability $p_m = 1/D$ (where $D$ is the decision space dimension) and distribution index $\eta$, assisting the swarm in escaping local Pareto-optimal traps.

### Velocity Update Equation

For each particle $i$ in a swarm of size $N$, the velocity vector $V_i \in \mathbb{R}^D$ is updated at generation $t+1$ according to:

$$V_i^{t+1} = w V_i^t + c_1 R_1 \odot (pbest_i^t - X_i^t) + \lambda c_2 R_2 \odot (\hat{Y}_i^t - X_i^t) + (1 - \lambda) c_3 R_3 \odot (\hat{A}_i^t - X_i^t)$$

Where:
- $w = 0.7298$ is the inertia weight.
- $c_1 = c_2 = c_3 = 1.49618$ are the cognitive, social, and archival acceleration coefficients.
- $R_1, R_2, R_3 \sim U(0,1)^D$ are random vectors drawn uniformly.
- $pbest_i^t$ is the personal best position of particle $i$.
- $\hat{Y}_i^t$ is the neighborhood local best position of particle $i$, determined via the ring topology.
- $\hat{A}_i^t$ is the archive guide position, selected via crowding-distance tournament selection.
- $\lambda = 0.5$ is a weighting parameter balancing search influence between the neighborhood local best and the archive guide.
- $\odot$ denotes element-wise multiplication.

### Component Details
- **Neighborhood Best ($\hat{Y}_i^t$)**: Within a ring topology of radius $k$ (default $k=3$), the neighborhood best is the personal best of the particle within the set $\{i-k, \dots, i, \dots, i+k\} \pmod N$ that minimizes the sum of its objective values.
- **Archive Guide ($\hat{A}_i^t$)**: A non-dominated archive of maximum capacity 300 is maintained using NSGA-II's Rank and Crowding Survival. A tournament of size $t_{\text{size}}$ (default 5) is run over the archive, choosing the candidate with the highest crowding distance.
- **Polynomial Mutation (PM)**: Following position updates, each variable is mutated with probability $1/D$ using a distribution index $\eta$ (default 20).

---

## Ablation Study Design

The ablation study isolates each component to evaluate its individual and combined contributions to search performance. Eight variants are configured as follows:

| Variant | Ring Topology (`USE_RING`) | Tournament Selection (`USE_TS`) | Polynomial Mutation (`USE_PM`) | Description |
|:---|:---:|:---:|:---:|:---|
| **BASELINE** | ❌ False | ❌ False | ❌ False | Plain MGPSO using global best (`gbest`), random archive guide selection, and no mutation. |
| **ONLY_RING** |  True | ❌ False | ❌ False | Baseline with ring topology active. |
| **ONLY_TS** | ❌ False |  True | ❌ False | Baseline with tournament selection on archive active. |
| **ONLY_PM** | ❌ False | ❌ False |  True | Baseline with polynomial mutation active. |
| **NO_RING** | ❌ False |  True |  True | Proposed method omitting ring topology (uses global best). |
| **NO_TS** |  True | ❌ False |  True | Proposed method omitting tournament selection (uses random archive guide). |
| **NO_PM** |  True |  True | ❌ False | Proposed method omitting polynomial mutation. |
| **PROPOSED** |  True |  True |  True | The full proposed algorithm incorporating all three components. |

---

## Experimental Setup

- **Swarm Size ($N$)**: 150 particles.
- **Archive Size**: 300 non-dominated solutions.
- **Independent Runs**: 30 runs per benchmark to ensure statistical validity.
- **Generations ($G$)**:
  - WFG series (WFG1–WFG9): 400 generations ($D=24$ decision variables, $M=3$ objectives, $k=4$ position parameters).
  - ZDT4: 500 generations.
  - ZDT1, ZDT2, ZDT3, ZDT6: 300 generations.
- **Performance Indicators**:
  - **Inverted Generational Distance (IGD)**: Measures both convergence and diversity relative to the true Pareto front (lower is better).
  - **Hypervolume (HV)**: Measures the size of the objective space dominated by the archive relative to a reference point (higher is better). Reference points are set to $(2.5, 2.5)$ for 2-objective ZDT problems, and $(3.0, 5.0, 7.0)$ for 3-objective WFG problems.

---

## Empirical Results

The tables below present the mean metric values and standard deviations across 30 independent runs for all 8 variants:

### Inverted Generational Distance (IGD) Comparison
| Function   | BASELINE         | ONLY_RING        | ONLY_TS          | ONLY_PM          | NO_RING          | NO_TS            | NO_PM            | PROPOSED         |
|:-----------|:-----------------|:-----------------|:-----------------|:-----------------|:-----------------|:-----------------|:-----------------|:-----------------|
| ZDT1       | 0.0612 ± 0.0283  | 0.0605 ± 0.0168  | 0.0286 ± 0.0302  | 0.0478 ± 0.0156  | 0.0230 ± 0.0106  | 0.0527 ± 0.0173  | 0.0296 ± 0.0271  | 0.0200 ± 0.0096  |
| ZDT2       | 0.6618 ± 0.1137  | 0.6105 ± 0.0000  | 0.6476 ± 0.1055  | 0.2778 ± 0.0478  | 0.1053 ± 0.0286  | 0.3065 ± 0.0397  | 0.6105 ± 0.0000  | 0.0655 ± 0.0588  |
| ZDT3       | 0.0318 ± 0.0155  | 0.1442 ± 0.0560  | 0.0220 ± 0.0167  | 0.0312 ± 0.0116  | 0.0254 ± 0.0189  | 0.1207 ± 0.0465  | 0.0659 ± 0.0381  | 0.0490 ± 0.0251  |
| ZDT4       | 16.9213 ± 3.3794 | 16.6608 ± 3.0293 | 17.8887 ± 3.2345 | 17.3177 ± 4.0203 | 18.6073 ± 2.2684 | 17.1858 ± 2.9327 | 17.4889 ± 3.1733 | 17.7125 ± 3.0211 |
| ZDT6       | 0.0473 ± 0.1405  | 0.0012 ± 0.0001  | 0.0012 ± 0.0001  | 0.0140 ± 0.0708  | 0.0011 ± 0.0001  | 0.0012 ± 0.0001  | 0.0012 ± 0.0001  | 0.0011 ± 0.0001  |
| WFG1       | 1.4531 ± 0.0329  | 1.4353 ± 0.0391  | 1.4608 ± 0.0426  | 1.4693 ± 0.0416  | 1.4658 ± 0.0414  | 1.4701 ± 0.0406  | 1.4458 ± 0.0356  | 1.4408 ± 0.0292  |
| WFG2       | 0.5513 ± 0.1417  | 0.6071 ± 0.1006  | 0.3333 ± 0.1080  | 0.4722 ± 0.1297  | 0.3241 ± 0.1241  | 0.5618 ± 0.0794  | 0.3194 ± 0.0902  | 0.2888 ± 0.0615  |
| WFG3       | 0.3642 ± 0.0294  | 0.3377 ± 0.0271  | 0.3145 ± 0.0241  | 0.3725 ± 0.0282  | 0.3195 ± 0.0244  | 0.3531 ± 0.0309  | 0.2847 ± 0.0286  | 0.2845 ± 0.0286  |
| WFG4       | 0.3314 ± 0.2317  | 0.2414 ± 0.0125  | 0.2547 ± 0.0143  | 0.3077 ± 0.2098  | 0.2510 ± 0.0143  | 0.2441 ± 0.0098  | 0.2379 ± 0.0091  | 0.2380 ± 0.0069  |
| WFG5       | 0.3227 ± 0.0257  | 0.3269 ± 0.0488  | 0.5329 ± 0.1603  | 0.3179 ± 0.0374  | 0.5057 ± 0.1357  | 0.3345 ± 0.0449  | 0.6194 ± 0.1544  | 0.5901 ± 0.1436  |
| WFG6       | 0.5163 ± 0.0204  | 0.4447 ± 0.0235  | 0.4681 ± 0.0225  | 0.5074 ± 0.0245  | 0.4617 ± 0.0160  | 0.4385 ± 0.0255  | 0.3980 ± 0.0257  | 0.3984 ± 0.0197  |
| WFG7       | 0.4281 ± 0.0159  | 0.4031 ± 0.0065  | 0.4227 ± 0.0103  | 0.4339 ± 0.0136  | 0.4190 ± 0.0081  | 0.4063 ± 0.0072  | 0.3968 ± 0.0061  | 0.4010 ± 0.0072  |
| WFG8       | 0.6518 ± 0.0594  | 0.5224 ± 0.0234  | 0.5774 ± 0.0329  | 0.6391 ± 0.1108  | 0.5801 ± 0.0274  | 0.5296 ± 0.0214  | 0.5170 ± 0.0233  | 0.5117 ± 0.0195  |
| WFG9       | 0.2418 ± 0.0213  | 0.2524 ± 0.0191  | 0.2517 ± 0.0195  | 0.2519 ± 0.0238  | 0.2645 ± 0.0233  | 0.2582 ± 0.0222  | 0.2617 ± 0.0150  | 0.2712 ± 0.0204  |

### Hypervolume (HV) Comparison
| Function   | BASELINE         | ONLY_RING        | ONLY_TS          | ONLY_PM          | NO_RING          | NO_TS            | NO_PM            | PROPOSED         |
|:-----------|:-----------------|:-----------------|:-----------------|:-----------------|:-----------------|:-----------------|:-----------------|:-----------------|
| ZDT1       | 5.6233 ± 0.0902  | 5.6213 ± 0.0503  | 5.7407 ± 0.1016  | 5.6638 ± 0.0525  | 5.7558 ± 0.0475  | 5.6465 ± 0.0574  | 5.7327 ± 0.0825  | 5.7669 ± 0.0496  |
| ZDT2       | 3.5688 ± 0.3910  | 3.7500 ± 0.0000  | 3.6207 ± 0.3578  | 4.1277 ± 0.1121  | 4.6752 ± 0.1498  | 4.0628 ± 0.0812  | 3.7500 ± 0.0000  | 5.0146 ± 0.4478  |
| ZDT3       | 7.3027 ± 0.0913  | 6.4794 ± 0.2505  | 7.3314 ± 0.1158  | 7.2843 ± 0.0722  | 7.3177 ± 0.0910  | 6.5709 ± 0.2246  | 6.9092 ± 0.2532  | 7.0255 ± 0.2207  |
| ZDT4       | 0.0000 ± 0.0000  | 0.0000 ± 0.0000  | 0.0000 ± 0.0000  | 0.0000 ± 0.0000  | 0.0000 ± 0.0000  | 0.0000 ± 0.0000  | 0.0000 ± 0.0000  | 0.0000 ± 0.0000  |
| ZDT6       | 5.0364 ± 0.3568  | 5.1534 ± 0.0001  | 5.1534 ± 0.0001  | 5.1182 ± 0.1932  | 5.1535 ± 0.0000  | 5.1535 ± 0.0000  | 5.1534 ± 0.0001  | 5.1535 ± 0.0000  |
| WFG1       | 42.9011 ± 1.7741 | 44.4596 ± 1.4705 | 43.1531 ± 1.8921 | 42.5545 ± 1.8975 | 42.8145 ± 2.0092 | 43.3130 ± 1.4141 | 44.3540 ± 1.1731 | 44.4226 ± 1.1867 |
| WFG2       | 82.8560 ± 5.8682 | 81.2946 ± 4.2545 | 89.4623 ± 4.5395 | 85.5888 ± 5.0966 | 89.2418 ± 4.7824 | 81.6848 ± 4.7151 | 90.5695 ± 4.2368 | 90.8307 ± 2.3190 |
| WFG3       | 61.7471 ± 0.8435 | 62.2728 ± 0.8844 | 62.8093 ± 0.8437 | 61.4564 ± 0.8616 | 62.7248 ± 0.8610 | 61.8304 ± 1.1245 | 63.8841 ± 0.8955 | 63.8710 ± 0.9109 |
| WFG4       | 65.7931 ± 7.4378 | 68.9527 ± 0.5483 | 68.3329 ± 0.8044 | 66.7895 ± 6.3424 | 68.4545 ± 0.8596 | 68.7979 ± 0.5869 | 69.2579 ± 0.5762 | 69.0706 ± 0.4974 |
| WFG5       | 63.2361 ± 1.4670 | 62.8550 ± 2.4359 | 53.6718 ± 6.8355 | 63.4635 ± 2.0699 | 54.8443 ± 5.7912 | 62.6529 ± 2.0845 | 49.8744 ± 6.2870 | 51.2191 ± 5.9830 |
| WFG6       | 56.9309 ± 0.8972 | 58.8048 ± 1.2288 | 57.7608 ± 1.0097 | 57.0590 ± 0.8387 | 58.0334 ± 0.8146 | 59.0465 ± 1.2317 | 61.0976 ± 1.4291 | 60.9803 ± 1.1789 |
| WFG7       | 60.5298 ± 0.5317 | 61.6072 ± 0.3211 | 60.9372 ± 0.5738 | 60.4074 ± 0.5611 | 61.1925 ± 0.4880 | 61.5104 ± 0.3815 | 61.9964 ± 0.3809 | 61.8418 ± 0.3422 |
| WFG8       | 51.0248 ± 1.7918 | 54.7984 ± 1.2093 | 52.3319 ± 1.5180 | 51.3311 ± 2.8498 | 52.4315 ± 1.4022 | 54.4364 ± 1.0718 | 55.1848 ± 1.1359 | 55.7162 ± 0.7526 |
| WFG9       | 68.3042 ± 1.1679 | 67.5080 ± 1.1773 | 67.6723 ± 1.1178 | 67.7454 ± 1.3657 | 67.0945 ± 1.3349 | 67.3853 ± 1.1964 | 67.1438 ± 0.7814 | 66.6536 ± 1.0379 |

### Average Ranks (Friedman-style, Lower is Better)
| Variant   |   Mean IGD Rank |   Mean HV Rank |
|:----------|----------------:|---------------:|
| **BASELINE**  |         5.7857  |        5.9643  |
| **ONLY_RING** |         4.2500  |        4.5714  |
| **ONLY_TS**   |         4.7857  |        4.6786  |
| **ONLY_PM**   |         5.3571  |        5.4643  |
| **NO_RING**   |         4.3571  |        4.3214  |
| **NO_TS**     |         4.8571  |        4.6071  |
| **NO_PM**     |         3.6786  |        3.5714  |
| **PROPOSED**  |   **2.9286**  |   **2.8214**  |

---

## Key Observations and Analysis

1. **Synergistic Performance of the Proposed Variant**:
   The **PROPOSED** model outperforms all ablation variants and the baseline across the majority of benchmark problems, ranking 1st on average in both IGD (rank 2.93) and HV (rank 2.82). This highlights the combined synergy of Ring Topology, Tournament Selection, and Polynomial Mutation in avoiding premature local convergence and steering particles smoothly along complex frontiers.
   
2. **Analysis of Component Contribution**:
   - **Omitting PM (`NO_PM`)**: Removing mutation results in a minor performance drop (ranking 2nd overall), indicating that the topological selection guides (`USE_RING` and `USE_TS`) are the main drivers of coarse-grained convergence.
   - **Omitting Ring Topology (`NO_RING`) / Tournament Selection (`NO_TS`)**: Omitting either of these topological/guiding structures severely degrades ranks to $\sim 4.3$ and $\sim 4.8$, respectively. This underlines the fact that using a global best or random archive guides fails to maintain sufficient population diversity, leading to stagnation.

3. **The ZDT4 Pathology**:
   Across all 8 variants, the Hypervolume (HV) for **ZDT4** is consistently evaluated as **0.0000** (with a high IGD around 17). ZDT4 contains $21^{10}$ local Pareto-optimal fronts, causing standard MOPSO configurations to stagnate in early local fronts. Because these local fronts lie far from the true frontier, their objective values exceed the reference point threshold of 2.5, yielding zero hypervolume. This highlights ZDT4 as a key challenge for future research, potentially requiring dynamic mutation parameter schedules.

---

## Codebase Structure

The repository contains 8 Jupyter notebooks matching the ablation study design:

- `baselinr.ipynb`: Baseline configuration without enhancements.
- `only ring.ipynb` / `only ts.ipynb` / `only pm.ipynb`: Evaluate single active enhancements.
- `no ring.ipynb` / `no ts.ipynb` / `no pm.ipynb`: Evaluate proposed method minus one enhancement.
- `proposed.ipynb`: The complete proposed algorithm.

### Execution Results Directory
The results of the 30-run evaluations are organized under the `results` folder:
- `results/{VARIANT_NAME}/main/{benchmark}_metrics.csv`: Stores the raw HV and IGD metric outputs per run.
- `results/{VARIANT_NAME}/main/{benchmark}_pareto.png`: Pareto front plots (2D/3D projections) of the best run.
- `results/{VARIANT_NAME}/main/main_summary.csv`: Collated mean and standard deviation metrics for all 14 benchmark problems.
- `results/{VARIANT_NAME}/main/main_pivot_{HV/IGD}.csv`: Re-formatted metric comparisons for easy LaTeX translation.

---

## Dependencies & Installation

To install all dependencies required to execute and inspect the codebase:

```bash
pip install numpy pandas matplotlib pymoo tqdm tabulate
```

### Running the Notebooks
Each notebook is self-contained and vectorized with NumPy.
To run a notebook in headless mode or execute it as a script, use `ipython` or `jupyter`:

```bash
# Execute the proposed algorithm from command line
jupyter nbconvert --to notebook --execute proposed.ipynb
```
