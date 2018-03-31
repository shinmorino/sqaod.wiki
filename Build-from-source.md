### OS

Sqaod is developed on Ubuntu 16.04, and the build instruction is on Ubuntu 16.04.<BR>
But sqaod does not use distribution-specific features, and should run on other common Linux distributions..

### 1. Install cuda-toolkit (If you run CUDA-based solvers.)
Please visit [CUDA downloads](https://developer.nvidia.com/cuda-downloads), and download 'deb(network)' or 'deb(local)' package.  The following is an example to install CUDA toolkit with the deb(network) package.
~~~
 $ sudo dpkg -i cuda-repo-ubuntu1604_9.1.85-1_amd64.deb
 $ sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub
 $ sudo apt-get update
 $ sudo apt--get install cuda-toolkit
~~~

### 2. Install dependencies 

~~~
$ apt-get install automake autoconf libtool libblas-dev
~~~

### 3. Clone sqaod repository, configure and build.

Run the instruction below.
~~~
$ git clone https://shinmorino.github.com/sqaod.git
$ cd sqaod
$ ./configure --with-blas --enable-cuda
$ make
$ make install
~~~

The following is configure options.<BR>
~~~
  --with-blas : (default) true.<BR>
    Enable blas library.<BR>

  --enable-cuda<=cuda-prefix> : (default) false.<BR>    
    If you want explicitly specify version, give cuda-prefix as an argument.
    ex.  ./configure --enable-cuda=/usr/local/cuda-9.1
~~~

If you want to specify SIMD options, use CFLAGS.
~~~
 $ export CFLAGS='-mavx2 -O2'
 $ ./configure --with-blas ...
~~~


### 4. Build python package and c-extensions

C-extensions and python packages are built for the python version currently used.<BR>
The following instruction is for python 2.7.

To build, run the following commands at sqaod top-level library.
~~~
$ apt-get install python-dev
$ pip install numpy setuptools
$ ./buid_py.sh
~~~

The binary distribution is created in sqaod/sqaodpy/dist.<BR>
To install, use pip.
~~~
$ pip install sqaodpy/dist/sqaod-0.1.dev0-cp27-cp27mu-linux_x86_64.whl
~~~
