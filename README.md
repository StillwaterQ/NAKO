# NAKO: A Benchmarking Framework for Evaluating and Diagnosing Neutral-Atom Quantum Compilers

[Benchmarks](index.csv) · [Evaluation results](results/NAKO.xlsx) · [Compiler outputs](compilations/) · [Reference-guided diagnosis](diagnosis/)

NAKO pairs each generated quantum circuit with an executable reference schedule. This pairing makes it possible to measure how much a compiler spends on entangling stages and atom transport, then trace the excess cost to decisions about placement, routing, or gate scheduling.

<p align="center">
  <img src="figures/framework.png" width="720" alt="NAKO constructs a circuit, an attainable resource target, and a physical reference schedule for evaluation and diagnosis.">
</p>

## Benchmark construction

An eight-qubit backbone establishes the resource targets. Each primitive extends the current matching and contributes a known number of Rydberg stages, routing intervals, and movement layers. Static CZ pairs adjust the interaction load while reusing the existing pulses.

| Primitive | Rydberg stages added | Routing intervals added | Movement layers added |
|:---|---:|---:|---:|
| 100 | 1 | 0 | 0 |
| 111 | 1 | 1 | 1 |
| 223 | 2 | 2 | 3 |

The initial matching contributes one Rydberg stage. For example, adding three instances of 100 and six instances of 223 gives the target **(16, 12, 18)**. Under the modeled physical constraints and dependency-preserving execution, the reference minimizes Rydberg stages and routing intervals. It also minimizes movement among schedules with the minimum Rydberg-stage count.

![Construction of a benchmark with target (5, 3, 4), including the backbone, static CZ pairs, and single-qubit gates.](figures/benchmark_generation.png)

## Experiments

Both compilers receive the CZ portion of the circuit, retaining all qubits and the CZ order on each qubit. Run counts are per compiler, except for H, which measures benchmark generation.

| Experiment | Comparison | Runs | Results |
|:---:|:---|---:|:---|
| [A](benchmarks/A/) | Circuit depth from 10 to 50 | 25 | [Depth scaling](results/experiments/A.csv) · [Figure 5](figures/depth_scaling.png) |
| [B](benchmarks/B/) | Qubit count at fixed depth and reference costs | 25 | [Width scaling](results/experiments/B.csv) · [Figure 6](figures/width_scaling.png) |
| [C](benchmarks/C/) | Achieved CZ count from 64 to 144 | 30 | [Interaction load](results/experiments/C.csv) · [Figure 7](figures/interaction_load.png) |
| [D](benchmarks/D/) | Separate sweeps of the three resource targets | 90 | [Primitive composition](results/experiments/D.csv) · [Figure 8](figures/primitive_composition_sweeps.png) |
| [E](benchmarks/E/) | Joint variation of resource targets and gate load | 120 | [Resource sweeps](results/experiments/E.csv) · [Figure 9](figures/exploratory_resource_sweeps.png) |
| [F](benchmarks/F/) | Four eight-qubit primitive compositions | 4 | [Small circuits, Table 6](results/experiments/F.csv) |
| [G](benchmarks/G/) | Default and reference initial layouts on the same five circuits | 10 | [Initial mappings](results/experiments/G.csv) · [Figure 10](figures/initial_mapping_comparison.png) |
| [H](benchmarks/H/) | Generation time and peak allocation from 100 to 2000 qubits | 12 | [Generation measurements](results/experiments/H.csv) · [Figure 11](figures/generator_scalability.png) |
| [I](benchmarks/I/) | Five fixed circuits across four logical site grids | 20 | [Completion and movement](results/experiments/I.csv) · [Figure 12](figures/hardware_capacity.png) |

## Resource evaluation

For each circuit, the resource ratio divides the compiler's count by the corresponding NAKO target. The [reference schedules](results/reference-stages.csv) and [compiler schedules](results/compiled-stages.csv) show how CZ gates and movement layers are distributed across Rydberg stages.

| Resource | Measurement | Enola | OLSQ-DPQA |
|:---:|:---|---:|---:|
| **R** | Nonempty Rydberg entangling pulses | 1.000 | 2.366 |
| **T** | Intervals between consecutive nonempty pulses that contain movement | 1.298 | 2.984 |
| **M** | Nonzero movement layers across the full schedule | 36.914 | 2.073 |

The [mean ratios](results/resource-ratios.csv) cover 294 runs per compiler in A–F. Enola attains the reference Rydberg-stage count in all 294 runs. Its largest relative overhead is in movement. OLSQ-DPQA exceeds the reference Rydberg-stage and routing-interval counts throughout these experiments.

[Compilation runs](results/compilation-runs.csv) · [Means and standard deviations](results/sweep-means.csv) · [Completion by experiment](results/completion.csv)

### Circuit structure and movement

In experiment D, two sweeps hold the CZ count at 128. As the movement target increases from 12 to 18, OLSQ-DPQA's mean resource counts rise from (22.4, 20.8, 20.8) to (38.8, 36.2, 36.6). In the routing-interval sweep, the reference stage and movement counts remain fixed while the mean counts fall from (40.0, 38.2, 38.8) to (29.0, 28.0, 28.0).

![Experiment D. Separate movement, routing-interval, and Rydberg-stage sweeps for Enola and OLSQ-DPQA.](figures/primitive_composition_sweeps.png)

### Generation and compilation

NAKO generates [2000-qubit benchmarks](results/generation-means.csv) in 4.97 seconds on average. Enola completes all 324 compilation runs. OLSQ-DPQA completes 312, with all 12 timeouts occurring in experiment I. Its completion count increases from zero on the two smallest grids to three on the 2 × 12 grid and five on the 2 × 16 grid.

![Experiment I. Completion fractions and movement counts for successful compilations of the same five circuits.](figures/hardware_capacity.png)

## Reference-guided compiler diagnosis

### Enola

[Experiment G](results/initial-mappings.csv) isolates initial placement by holding the circuit and subsequent compiler settings fixed. All five circuits require fewer movement layers under the NAKO mapping. Restoring that layout after each Rydberg stage lets successive stages reuse the configuration.

| Initial layout | Cross-stage policy | Mean M | Modeled fidelity |
|:---|:---|---:|---:|
| Default | Dynamic | 758.8 | 0.171 |
| Default | Return | 777.2 | 0.167 |
| NAKO | Dynamic | 553.0 | 0.188 |
| NAKO | Return | 160.0 | 0.235 |

Combining the reference layout with reuse reduces mean movement by **78.9%** relative to the default execution. With the default layouts held fixed, minimum-batch selection reduces the mean number of gathering batches from 34.0 to 32.8 and mean movement from 777.2 to 754.4.

[Layout comparisons](results/diagnosis/enola-layouts.csv) · [Batch selection](results/diagnosis/enola-batches.csv) · [Four-CZ executions](diagnosis/Enola/four-cz.json) · [QV and QFT matching slices](results/diagnosis/enola-matching-slices.csv) · [Figure 13](figures/enola_diagnosis.png)

### OLSQ-DPQA

In the [single-223 circuit](benchmarks/F/F-001.qasm), four CZ gates remain ready after the third pulse. The [original execution](compilations/F/F-001.json) splits them into two batches. From the [same checkpoint](diagnosis/OLSQ-DPQA/F-001.json), the first movement can prepare the layout and the second can bring all four pairs into position for one pulse.

| Construction | NAKO reference (R, T, M) | Original execution | Improved execution |
|:---|:---:|:---:|:---:|
| [All-111](diagnosis/OLSQ-DPQA/F-000.json) | (4, 3, 3) | (6, 5, 5) | (5, 4, 5) |
| [One-223](diagnosis/OLSQ-DPQA/F-001.json) | (3, 2, 3) | (5, 4, 4) | (4, 3, 4) |
| [Mixed](diagnosis/OLSQ-DPQA/F-002.json) | (6, 5, 7) | (16, 15, 15) | (15, 14, 15) |
| [Consecutive-223](diagnosis/OLSQ-DPQA/F-003.json) | (7, 6, 9) | (16, 15, 15) | (15, 14, 15) |

Each replacement saves one Rydberg stage and one routing interval at unchanged movement. A separate [four-qubit, one-CZ comparison](diagnosis/OLSQ-DPQA/local-queries.json) examines movement-only preparation states. The modified local queries find a feasible execution in three steps at width three and within two steps at widths four and five.

[Gate-batch bounds](results/diagnosis/olsq-dpqa-gate-bounds.csv) · [Continuation costs](results/diagnosis/olsq-dpqa-continuations.csv) · [Capacity constraints](results/diagnosis/olsq-dpqa-capacity.csv) · [Search horizons](results/diagnosis/olsq-dpqa-horizons.csv) · [Figure 14](figures/olsq_dpqa_diagnosis.png)
