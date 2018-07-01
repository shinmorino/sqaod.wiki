## Release history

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
