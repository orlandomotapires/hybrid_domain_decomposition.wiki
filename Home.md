<img src="https://raw.githubusercontent.com/wiki/orlandomotapires/hybrid_domain_decomposition/images/hdd-studio.svg" width="56" height="56" align="left" alt="HDD Studio icon">

# Hybrid Domain Decomposition wiki

Reorders a square sparse matrix $A$ into $A' = P A P^\top$ by partitioning its graph, classically with METIS or with quantum methods (annealing on D-Wave, QAOA on QLM), so that its nonzeros gather in diagonal blocks. It runs on your machine, from a desktop app or the command line.

<br clear="left">

![The same matrix before and after reordering: scattered nonzeros become six diagonal blocks](https://raw.githubusercontent.com/wiki/orlandomotapires/hybrid_domain_decomposition/images/reordering.png)

## Start here

- [Installation](Installation): environment, dependencies, application-menu launcher, troubleshooting.
- [How it works](How-it-works): the five pipeline stages and what a run writes.

## Use it

- [Desktop app](Desktop-app): the window, every page, shortcuts, jobs that keep running.
- [Command line](Command-line): every `run.sh` command.
- [Simulations](Simulations): configuring a pipeline run and its presets.
- [Matrix library](Matrix-library): adding and generating matrices.
- [Batch studies](Batch-studies): many matrices × methods × scales in one go.
- [Parameter tuning](Parameter-tuning): automatic selection and Optuna studies.
- [Workspaces](Workspaces): keeping project data outside the repository.
- [Quantum backends](Quantum-backends): D-Wave Leap and QLM access.

## Reference

- [Parameter reference](Parameter-reference): every parameter, method, output and metric (the same text as the app's F1 help).
- [Development](Development): code layout, architecture, tests, job protocol.

The method itself is described in the [paper](https://github.com/orlandomotapires/hybrid_domain_decomposition/blob/main/docs/Hybrid_Quantum_Classical_Graph_Partitioning_Algorithm_for_Domain_Decomposition.pdf).
