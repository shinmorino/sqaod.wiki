Welcome to the sqaod wiki!

Alpha release is planned in this month. (2018 May).

Sqaod is a collection of solvers for simulated quantum annealing.

Currently solvers shown below have been implemented.
- Brute-force searcher<BR>
  Getting combinations of bits(spins) for a given QUBO by evaluating all combination of bits(spins).
- Simulated quantum annealing.<BR>
  Quantum Monte-Carlo annealer.

Implementations are available for language/devices shown below:
- python : simple implementation to see algorithm.
- CPU    : CPU-based solvers, parallelized and accelerated with OpenMP.
- CUDA   : CUDA-based solvers, parallelized and accelerated by CUDA.

All solvers are callable from python 2.7 and 3.3 or later.
CPU/CUDA solvers are implemented by using C++11.
