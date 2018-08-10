### **Under construction ...**


Sqoad comprises python modules and c++-based libraries.  You can run solvers from both python and C++.

## Python modules overview

Below is a diagram for python modules.  All python modules are included in sqaod package.

Packages of sqaod.py, sqaod.cpu and sqaod.cuda include solvers.  Each package include 4 solvers as shown below.
The 2 algorithm have been implemented :
 * Simulated quantum annealing (path-intergral monte-carlo)
 * Brute force search
And each algorithm has 2 solvers for 2 graph types as shown below.
 * Dense graph
 * Bipartite graph
So we have 4 solvers in each packages.
For CPU- and GPU-based solvers, C-extensions are provided to invoke native libraries.  You can find the source code of these extensions under directories of sqaod/pyglue, sqaodpy/sqaod/cpu/src and sqaodpy/sqaod/cuda/src .

### Python packages

#### package sqaod
 * Including all python modules.

#### package sqaod.py
 * Pure python implementation of solvers are included.<BR>
   This implementation is to show algorithm of each solvers.

#### package sqaod.cpu
 * CPU-based implementation of solvers are included.<BR>
   The implementation is parallelized and accelerated by OpenMP.

#### package sqaod.cuda
 * CUDA-based implementation of solvers are included.<BR>
   The implementation is parallelized and accelerated by CUDA.

#### package sqaod.common
 * utility functions

### Native libraries overview

Below is a simplified diagram of libsqaodc/libsqaodc_cuda, native libraries of sqaod.


#### public interface <sqaodc/sqaodc.h>

Public interface of sqaod native library, declaring types, solver classes and factory functions.
This header (and included headers from <sqaodc/sqaodc.h>) only include system headers, thus it's portable, packaged as libsqaodc-dev.(deb|rpm).


Following classes are provided:

| solver class | algorithm | graph | device |
|----|----|----|----|
| CPU-based solvers (thread-parallel) |
| sqaod::cpu::DenseGraphAnnealer | Simulated quantum annealing | Dense graph | CPU |
| sqaod::cpu::BipartiteGraphAnnealer | Simulated quantum annealing | Bipartite graph | CPU |
| sqaod::cpu::DenseGraphBFSearcher | Brute force searcher | Dense graph | CPU |
| sqaod::cpu::BipartiteGraphBFSearcher | Brute force searcher | Bipartite graph | CPU |
| CUDA-based solvers (utilizing CUDA) |
| sqaod::cuda::DenseGraphAnnealer | Simulated quantum annealing | Dense graph | CUDA |
| sqaod::cuda::BipartiteGraphAnnealer | Simulated quantum annealing | Bipartite graph | CUDA |
| sqaod::cuda::DenseGraphBFSearcher | Brute force searcher | Dense graph | CUDA |
| sqaod::cuda::BipartiteGraphBFSearcher | Brute force searcher | Bipartite graph | CUDA |

#### native interface <sqaodc/sqaodc_native.h>

Native interface for sqaod.  It also includes 3rd party libraries of eigen and CUB which are placed in src directory.
By using this interface, developers are able to fully utilize sqaod.


#### sqaod/common

This directory includes types, basic classes and utility functions.
Important classes are MatrixType<>, VectorType<>, ArrayType<>, which are implemented as templates.  These classes are implemented as C++ templates since sqaod provides fp64 and fp32 versions of solvers.  The fp32 version is my recommendation, while fp64 version is provided since 

