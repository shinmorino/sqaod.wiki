## Welcome to the sqaod wiki!

### Version 1.0.1 Released (2018/11/3)
- [Documentation](https://shinmorino.github.io/sqaod/docs/1.0/) prepared.
- Updated some version signatures that were not updated.
- This is an update for python packages. Deb/RPM packages stay 1.0.0.

### Version 1.0 Released (Oct. 28th, 2018)
- All dense graph solvers and functions are able to accept upper/lower triangular matrices. [[#57]](https://github.com/shinmorino/sqaod/issues/57)
- Simulated annealing algorithms (not simulated quantum annealing) have been implemented. It's automatically selected when n_trotters == 1. [[#59]](https://github.com/shinmorino/sqaod/issues/59)
- Ubuntu 16.04(CUDA 9.0, 10.0), 18.04(CUDA 10.0), CentOS(RHEL) 7 (CUDA 10.0) are supported.  See [Supported platforms and versions](https://github.com/shinmorino/sqaod/wiki/Supported-platforms-and-versions).
- Misc bug fixes.

#### Future plan
- Version 1.1 planning is undergoing.  Please file your requests to [Version 1.1 planning(Issue #55)]( https://github.com/shinmorino/sqaod/issues/55).

Please visit the '[Release history](https://github.com/shinmorino/sqaod/wiki/Release-history)' page for changes and updates.

### Sqaod

Sqaod is a collection of sovlers for simulated quantum annealing, providing a high-performance and stable implementation.
This package is intended for researchers and engineers to explore various problems on quantum computing with conventional workstations and servers. Sqaod is also available for deployment in commercial use-cases.

### Features
Solving annealing problems with simple mathematical definitions.

#### 1. Python
All solvers are callable from python 2.7 and python 3.3 or later.

#### 2. QUBO Graphs
Sqaod is capable to deal with two graphs of **dense graph** and **bipartite graph**. These graphs have simple mathematical representations, and directly solved without any modifications.
- Dense graph is the most generic form of QUBO, and utilized for problems such as TSP.
- Bipartite graph is for problems that have input and output nodes in graph. An example is RBM.

#### 3. Algorithm
Two solver algorithm, **monte-carlo-based simulated quantum annealer** and **brute-force search** are implemented.
- Monte-carlo based simulated quantum annealer is to get approximated solutions for problems with larger number of bits.  One can solve problems with thousands of bits for dense graph and bipartite graph with simulated quantum annealers.
- Brute-force search is for getting strict solutions for problems with smaller number of bits. With brute-force solvers, strict solutions for problems with 30 bits or larger can be obtained within tens of seconds when high-end GPUs are utilized.

#### 4. Reproducibility
Since sqaod solvers are based on numerical calculation, one can reproduce simulation when parameters are defined.

#### 5. Parallelized and accelerated
Sqaod solvers have **CUDA(NVIDIA-GPU)-based** and **CPU(multicore)-based** backends for acceleration.
- Multi-core CPUs with OpenMP are utilized for CPU-based solvers.
- NVIDIA GPUs by using CUDA are utilized for GPU-based solvers.

#### 6. Problem size
Since sqaod is a pure software implementation, solvers are able to deal with problems with a large number of bits as long as memory capacity allows.  Sqaod is also accelerated by modern high-performance devices such as CPUs and GPUs, and able to solve large sized problems.

  
### Implementation

Sqaod has 3 sub packages for solvers.

| language | python package | description |
| ----     | ----           | ----        |
| python   | sqaod.py       | Provided to show algorithm. |
| CPU      | sqaod.cpu      | CPU-based solvers, parallelized and accelerated by OpenMP. |
| CUDA     | sqaod.cuda     | GPU solvers, parallelized and accelerated by CUDA. |


### Examples
Please visit [example](https://github.com/shinmorino/sqaod/tree/master/sqaodpy/example) directory.  Examples are provided to show typical procedure to solve optimization problem defined by QUBO.

| File name | graph | algorithm |
|----|----|----|
| dense_graph_annealer.py     | dense graph | simulated quantum annealing |
| bipartite_graph_annealer.py | bipartite graph | simulated quantum annealing |
| dense_graph_bf_searcher.py  | dense graph | brute-force searcher |
| bipartite_graph_bf_searcher.py | bipartite graph | brute-force searcher |

