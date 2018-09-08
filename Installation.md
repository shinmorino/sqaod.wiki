You need to install a native library and a python package to run sqaod solvers.<BR>
If you want to CUDA-based solvers, you also need to install NVIDIA GPU driver and an additional native library.

**Note:** Native libraries are provided only on Ubuntu 16.04 for Beta2 release.  If you are using other Linux distros, you need to build sqaod from sources.
See wiki, [Build from source](https://github.com/shinmorino/sqaod/wiki/Build-from-source).

**Note2:** Beta2 update1 (v0.3.1) will have binary packages for Ubuntu 16.04/17.10 and CentOS(RHEL) 7.  Please visit [Installation process improvement](https://github.com/shinmorino/sqaod/wiki/Installation-process-improvement) for details.
Binary packages have been already placed at [gh-pages branch of repository](https://github.com/shinmorino/sqaod/tree/gh-pages/archive/sqaod-0.3.1-packages)

### 1. Clean up previous installation

If you already installed sqaod from source, you need to clean up native libraries.
~~~
$ find /usr/lib | grep libsqaodc
# if you find libraries, remove them.
$ find /usr/lib | grep libsqaodc | sudo xargs rm -f
~~~

If you installed alpha versions (alpha1, alpha2) of libsqaod, uninstall them first, and remove apt-repository setting.
~~~
 # removing older packages if you instsalled.
 $ sudo apt-get remove libsqaod-cuda-9-0
 $ sudo apt-get remove libsqaod-avx2
 $ sudo apt-get remove libsqaod

 # remove apt-repository setting.
 $ sudo rm -f /etc/sources.list.d/sqaod.list
~~~

### 2. Installing native libraries

 Please run following.<BR>
~~~
 $ sudo apt-get update
 $ sudo apt-get install apt-transport-https apt-utils

 # adding apt repository setting.
 $ echo 'deb [arch=amd64] https://shinmorino.github.io/sqaod/ubuntu xenial multiverse' | \
   sudo tee /etc/apt/sources.list.d/sqaod.list

 # install repository key.
 $ curl -s -L https://shinmorino.github.io/sqaod/gpgkey | sudo apt-key add -

 # update and install sqaodc native library.
 $ sudo apt-get update
 $ sudo apt-get install libsqaod
 ~~~

### 3. Installing NVIDIA Driver and the CUDA-based native library.
If you want to run CUDA-based solvers, you need NVIDIA GPU and NVIDIA driver installed on your machine.<BR>
GPUs of compute capabiity 3.5 (2nd gen Kepler) or later is required. Recommendation is Maxwell(compute capability 5.0) or later.  Please visit [CUDA GPUs](https://developer.nvidia.com/cuda-gpus) to check compute capability of GPUs.

To install NVIDIA driver, please visit [CUDA downloads](https://developer.nvidia.com/cuda-downloads), and download 'deb(network)' or 'deb(local)' package.<BR>
After downloading the deb package, run the following commands.  Here, CUDA 9.1, deb(network) package is assumed.
~~~
 $ sudo dpkg -i cuda-repo-ubuntu1604_9.1.85-1_amd64.deb
 $ sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub
 $ sudo apt-get update
 $ sudo apt--get install cuda-drivers
~~~

After driver installation, run the following to install the CUDA-based native library.
~~~
 # install CUDA native library if you need CUDA-based solvers.
 $ sudo apt-get install libsqaodc-cuda-9-0
~~~

### 4. installing python package

Sqaod is currently supporting python 2.7 and python 3.5.  For details, please visit the project [sqaod project page](https://pypi.python.org/pypi/sqaod/) on PyPI.<BR>
To install sqaod python package, use pip as shown below.
~~~
 $ pip install -U sqaod
~~~

### 5. Running examples

Python examples are in [sqaod/sqaodpy/examples](https://github.com/shinmorino/sqaod/tree/master/sqaodpy/example).  The below is an example to run dense graph annealer.

~~~
$ wget https://raw.githubusercontent.com/shinmorino/sqaod/master/sqaodpy/example/dense_graph_annealer.py
$ python dense_graph_annealer.py
~~~

### 6. Using libraries of your choice.

 When installing libsqaodc package, sse2 and avx2 versions of native libraries are installed.  The default is the sse2 version.  With Haswell CPUs or later, avx2 version is the recommendation for better performance.<BR>
To choose which version to enable, use update-alternative as shown below.

~~~
 $ sudo update-alternatives --config libsqaodc.so.0
 There are 2 choices for the alternative libsqaodc.so.0 (providing /usr/lib/libsqaodc.so.0).

   Selection    Path                                    Priority   Status
 ------------------------------------------------------------
 * 0            /usr/lib/libsqaodc-sse2/libsqaodc.so.0   50        auto mode
   1            /usr/lib/libsqaodc-avx2/libsqaodc.so.0   20        manual mode
   2            /usr/lib/libsqaodc-sse2/libsqaodc.so.0   50        manual mode
 
 Press <enter> to keep the current choice[*], or type selection number: 1
~~~
