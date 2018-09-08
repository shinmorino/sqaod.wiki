## Welcome to the sqaod wiki!

### Beta2 Update 1 is going to be released (Sep 8th, 2018).
- Please refer to [Installation Process Improvement](https://github.com/shinmorino/sqaod/wiki/Installation-process-improvement)
- Packages have been already built, and placed at [gh-pages branch of repository](https://github.com/shinmorino/sqaod/tree/gh-pages/archive/sqaod-0.3.1-packages).
These packages are going to be added to repositories.
- Ubuntu 16.04(CUDA 9.0, 9.2), 17.10(CUDA 9.2), CentOS(RHEL) 7 (CUDA 9.0, 9.2) are supported.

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

