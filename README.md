# NAKO

NAKO generates quantum circuits for evaluating reconfigurable neutral-atom compilers. Each circuit comes with a reference schedule that attains the target numbers of Rydberg stages (R), routing intervals (T), and movement layers (M).

![NAKO benchmarking framework](figures/framework.png)

## Repository layout

The [benchmark index](index.csv) lists each circuit's parameters, gate counts, resource targets, and file paths. The same ID identifies a circuit and its results across folders.

| Directory | Contents |
| --- | --- |
| `benchmarks/` | QASM circuits and matching JSON reference schedules, grouped by experiment (A–I). Each schedule gives the initial layout, gate sequence, and atom movements. |
| `compilations/` | Enola instructions and OLSQ-DPQA state sequences for completed runs, along with the status of timed-out runs. |
| `results/` | The [Excel workbook](results/NAKO.xlsx) and CSV tables of resource counts, completion rates, timings, and stage-by-stage measurements. |
| `results/experiments/` | One CSV per experiment with the measurements used in the paper's figures and tables. |
| `results/diagnosis/` | CSV comparisons of layout policies, gathering batches, alternative continuations, and local search outcomes. |
| `diagnosis/Enola/` | Initial layouts, placement scores, and gathering batches for the five circuits in G and the independent matching tests. |
| `diagnosis/OLSQ-DPQA/` | Shared checkpoints and alternative continuations for the four circuits in F, plus the four-qubit preparation tests. |

For example, `benchmarks/F/F-001.qasm` is the eight-qubit circuit with one 223 primitive. Its reference schedule is in `benchmarks/F/F-001.json`. Compare the compiler outputs in `compilations/F/F-001.json` with the two continuations in `diagnosis/OLSQ-DPQA/F-001.json`.

## Experiments

| Experiment | Variable or comparison | Runs |
|:---:|:---|---:|
| A | Circuit depth | 25 |
| B | Qubit count | 25 |
| C | CZ gate count | 30 |
| D | Primitive composition at different R, T, and M targets | 90 |
| E | Resource targets and gate densities | 120 |
| F | Four eight-qubit circuits | 4 |
| G | Default and NAKO initial layouts | 10 |
| H | Benchmark generation from 100 to 2000 qubits | 12 |
| I | Five circuits on four logical site grids | 20 |

Counts are per compiler except for H, which measures generation time and peak memory allocation. Enola completed all 324 runs. OLSQ-DPQA completed 312, with all 12 timeouts in experiment I.

## Results

The table gives the mean ratio of each compiler's resource count to the NAKO reference, calculated over 294 runs per compiler in experiments A–F.

| Resource | Enola | OLSQ-DPQA |
|:---|---:|---:|
| Rydberg stages | 1.000 | 2.366 |
| Routing intervals | 1.298 | 2.984 |
| Movement layers | 36.914 | 2.073 |

On the five circuits in G, supplying the NAKO initial layout reduced Enola's mean movement count from 758.8 to 553.0. Reusing that layout after each stage reduced it further to 160.0.

For each of the four circuits in F, an alternative continuation from the same OLSQ-DPQA checkpoint saved one Rydberg stage and one routing interval without increasing movement.
