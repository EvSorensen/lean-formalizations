# Lean formalizations in probability

This catalogue collects Lean 4 proofs about the directed landscape, the KPZ fixed point, and random growth models. Each project has its own repository. Follow a project title for the full scope of the proofs, dependencies, and build instructions.

Evan Sorensen, Assistant Professor of Mathematics at Indiana University, directed these Lean formalizations. Some are completed with collaborations from others.

## Projects

| Project and reference | Main results in Lean |
| --- | --- |
| [The stationary horizon and semi-infinite geodesics in the directed landscape](https://github.com/EvSorensen/stationary-horizon)<br>Ofer Busani, Timo Seppäläinen, and Evan Sorensen · [Paper](https://doi.org/10.1214/23-AOP1655) | [Theorem 2.1](https://github.com/EvSorensen/stationary-horizon/blob/main/StationaryHorizon/Main.lean) proves invariance, attractiveness, and uniqueness for the stationary horizon under the KPZ fixed point. The proof uses Brownian last-passage percolation. The [theorem table](https://github.com/EvSorensen/stationary-horizon/blob/main/PROGRESS.md) also covers Busemann functions and semi-infinite geodesics. |
| [Directed landscape convergence for a generalized class of lattice growth models](https://github.com/EvSorensen/DL-convergence-generalized-lattice-models)<br>Bartosz Kołodziejek, Evan Sorensen, and Xiaolin Zeng prompted the AI agents that generated the proof.<br>[Manuscript](https://github.com/EvSorensen/DL-convergence-generalized-lattice-models/blob/main/output/pdf/ksz.pdf) | [Theorem 1.1](https://github.com/EvSorensen/DL-convergence-generalized-lattice-models/blob/main/DOV/KSZUnconditional/Conclusion.lean) proves convergence in distribution of the rescaled point-source field to the directed landscape under polymer convexity and exponential moment assumptions. The result covers the log-gamma, strict-weak, beta, and inverse-beta polymers. It also covers a large class of other lattice recursions which are not exactly solvable. |
| [Invariant measures and shocks in the KPZ fixed point](https://github.com/EvSorensen/kpz-fixed-point-shocks)<br>Alexander Dunlap and Evan Sorensen · [Paper](https://doi.org/10.1214/26-EJP1562) | [Theorem 1.1](https://github.com/EvSorensen/kpz-fixed-point-shocks/blob/main/Shocks/Theorem11.lean) proves invariance of the Brownian and radial profile viewed from a shock. [Theorem 1.3](https://github.com/EvSorensen/kpz-fixed-point-shocks/blob/main/Shocks/Theorem13.lean) classifies the extremal invariant laws. The [proof guide](https://github.com/EvSorensen/kpz-fixed-point-shocks/blob/main/PROGRESS.md) also covers recentered profiles and shock fluctuations. |

<!-- Add a row above when a project is ready to share. Link the title to its repository and each theorem number to the Lean source. -->

## Acknowledgment

Evan Sorensen benefited from access to a GPT Pro 200 seat provided by Amol Aggarwal as part of OpenAI’s support for researchers affiliated with the Simons Foundation, and in particular in relation to the Targeted Simons Research Group on Universality of Integrable Systems.
