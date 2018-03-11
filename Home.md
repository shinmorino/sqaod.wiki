Welcome to the sqaod wiki!

Alpha release is planned in this month. (2018 May).

Sqaod is a collection of solvers for Quantum Annealing.
Currently solvers shown below have been implemented.
- Brute-force searcher<BR>
  Calculating energy for all combination of bits(spins) to get a solution.
- Simulated quantum annealing.<BR>
  Monte-Carlo annealer.

Implementations are available for language/devices shown below:
- python : simple implementation to see algorithm.
- CPU    : CPU-based solvers, parallelized and accelerated with OpenMP.
- CUDA   : CUDA-based solvers, parallelized and accelerated by CUDA.

All solvers are callable from python 2.7.
CPU/CUDA solvers are implemented by using C++11.
