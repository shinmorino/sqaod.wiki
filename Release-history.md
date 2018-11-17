## Release history

### Version 1.0.3 (2018/11/17)
- Fix: QUBO energy was not correctly calculated and in SA algorithms in CUDA-based solver.
- This version is only for deb and rpm packages.  Python packages stay at 1.0.2.

### Version 1.0.2 (2018/11/11)
- getSystemE() is added to solvers to calculate system energy during annealing. [#60]
- sqaod.algorithm.sa_default is added to select default SA algorithms in annealers. [#61]
- calculate_E() and make_solutions() are not required to get QUBO energy and solutions.  These functions are for caching energies and solutions. [#63]
- Python solvers return copies of objects.[#62]
- Fix: anneal_one_step() for SA algorithm did not work, since parameters are not correctly passed. [#65]
- Fix: QUBO energy was not correctly calculated and beta was not correctly applied in SQA algorithms. [#64]
- Fix: symmetrize() was not correctly handled. [#66]

### Version 1.0.1 Released (2018/11/3)
- Documentation prepared.
- Updated some version sinagures that were not updated.
- Only python packages were updated to 1.0.1.  The deb/rpm packages stay 1.0.0.

### Version 1.0 Released (Oct. 28th, 2018)
- All dense graph solvers and functions are able to accept upper/lower triangular matrices. [[#57]](https://github.com/shinmorino/sqaod/issues/57)
- Simulated annealing algorithms (not simulated quantum annealing) have been implemented. It's automatically selected when n_trotters == 1. [[#59]](https://github.com/shinmorino/sqaod/issues/59)
- Misc bug fixes.

### Beta2 Update 1(v0.3.1) has been released (Sep 16th, 2018).
- On Ubuntu 16.04 and **17.10(New)**, users are able to install sqaod by using apt and pip, without compiling source code.
  - Apt repository for Ubuntu 16.04 has been updated to 0.3.1.
  - Apt repository for Ubuntu 17.10 has been newly created, and available to install 0.3.1.
  - Python binary packages(wheel) for Python 2.7, 3.5, 3.6, 3.7 have been uploaded to PyPI.  
  - Integration of RPM repository is undergoing.  CentOS/RHEL 7 users need to download RPM packages from the link, [gh-pages branch of repository](https://github.com/shinmorino/sqaod/tree/gh-pages/archive/sqaod-0.3.1-packages).
- Default library is changed to avx2 version, while previous versions has sse2 version as a default lib.

### Packages for Beta2 Update1(v0.3.1) : 8, Sep 2018
- Binary packages are going to be provided to Ubuntu and CentOS(RHEL).<BR>Please refer to [Installation Process Improvement](https://github.com/shinmorino/sqaod/wiki/Installation-process-improvement)
  - Debs for Ubuntu 16.04, 17.10 and RPMs for CentOS(RHEL) 7 have been prepared.
  - Packages are placed at  [gh-pages branch of repository](https://github.com/shinmorino/sqaod/tree/gh-pages/archive/sqaod-0.3.1-packages).

### Beta2 : 1, Jul 2018
- important updates in Beta2 
  - Peformance tuning for both CPU-based and CUDA-based solvers(#33, #34).
  - Device memory leak fixed(#51).
  - BLAS disabled for better performance (#52).

### Beta2 : 5, May 2018
- important updates in Beta1 
  - Python interface is fixed.
  - API change : In alpha2, set_q() was previously used to set a bit vector and an array of bit vectors to annealers. In beta1, set_q() is to set a bit vector, and newly-introduced set_qset() is to set an array of bit vectors.
  - SQAOD_VERBOSE env var is introduced to control log output.
  - Setting SQAOD_VERBOSE as non '0' value to enable log output, otherwise logs are suppressed.
  - Stride is introduced to MatrixType<> and DeviceMatrixType<> to enable further optimizataion, which is the final library-wide modification.

### Alpha2
- important fixes and updates: 
  - Fixed: In alpha1, CPU/CUDA annealers with FP32 did not work due to incorrect numerical type conversion in python c-extension. In alpha2, this issue has been fixed and tested.
  - API change : set_x() is used to set initial bit vectors to annealers in alpha1. In alpha2, set_q() is used intead. The set_q() accepts one spin vector or an array of spin vectors.
  - Several fixes in python code and c-extensions.
  - Current versions are 1.0.1 for debs and 1.0.1a2 for whl in pypi.
