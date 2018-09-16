You need to install a native library and a python package to run sqaod solvers.<BR>
If you want to CUDA-based solvers, you also need to install NVIDIA GPU driver and an additional native library.

**Note:** Native libraries are provided for Ubuntu 16.04/17.04 and CentOS(RHEL) 7.
If you are using other Linux distros, you need to build sqaod from sources.
See wiki, [Build from source](https://github.com/shinmorino/sqaod/wiki/Build-from-source).

### 1. Clean up previous installation

If you already installed sqaod from source, clean up native libraries at first.
~~~
find /usr/lib | grep libsqaodc
# if you find libraries, remove them.
find /usr/lib | grep libsqaodc | sudo xargs rm -f
~~~

If you installed alpha versions (alpha1, alpha2) of libsqaod, uninstall them first, and remove apt-repository setting.
~~~
# removing older packages if you installed.
sudo apt-get remove libsqaod-cuda-9-0
sudo apt-get remove libsqaod-avx2
sudo apt-get remove libsqaod

# remove apt-repository setting.
sudo rm -f /etc/sources.list.d/sqaod.list
~~~

### 2. Installing native libraries

#### Ubuntu 16.04/17.10
Please run followings.
~~~
sudo apt-get update
sudo apt-get install apt-transport-https apt-utils

# adding apt repository setting.
 
. /etc/lsb-release
echo 'deb [arch=amd64] https://shinmorino.github.io/sqaod/ubuntu ${DISTRIB_CODENAME} multiverse' | \
   sudo tee /etc/apt/sources.list.d/sqaod.list

# install repository key.
curl -s -L https://shinmorino.github.io/sqaod/gpgkey | sudo apt-key add -

# update and install sqaodc native library.
sudo apt-get update
sudo apt-get install libsqaod
~~~

#### CentOS(RHEL) 7
Get RPM packages at [gh-pages branch of repository](https://github.com/shinmorino/sqaod/tree/gh-pages/archive/sqaod-0.3.1-packages).  To run solvers on CPU, please download 3 packages shown below.

- [libsqaodc](
https://github.com/shinmorino/sqaod/blob/gh-pages/archive/sqaod-0.3.1-packages/centos7/libsqaodc-0.3.1-1.el7.x86_64.rpm)
- [libsqaodc-avx2](https://github.com/shinmorino/sqaod/blob/gh-pages/archive/sqaod-0.3.1-packages/centos7/libsqaodc-avx2-0.3.1-1.el7.x86_64.rpm)
- [libsqaodc-sse2](https://github.com/shinmorino/sqaod/blob/gh-pages/archive/sqaod-0.3.1-packages/centos7/libsqaodc-sse2-0.3.1-1.el7.x86_64.rpm)

Install these 3 packages by using RPM command.

~~~
rpm -Uvh <RPM file>
~~~

You may need to resolve package dependency by using yum and/or rpm.


### 3. Installing NVIDIA Driver and the CUDA-based native library.
If you want to run CUDA-based solvers, you need NVIDIA GPU and NVIDIA driver installed on your machine.<BR>
GPUs of compute capabiity 3.5 (2nd gen Kepler) or later is required. Recommendation is Maxwell(compute capability 5.0) or later.  Please visit [CUDA GPUs](https://developer.nvidia.com/cuda-gpus) to check compute capability of GPUs.

To install NVIDIA driver, please visit [CUDA downloads](https://developer.nvidia.com/cuda-downloads), and download 'deb(network)' or 'deb(local)' package.<BR>
After downloading the deb package, run the following commands.  Here, CUDA 9.1, deb(network) package is assumed.
~~~
echo 'deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64 /' | \
   sudo tee /etc/apt/sources.list.d/cuda.list
sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub
sudo apt-get update
sudo apt--get install cuda-drivers
~~~

### 4. Installing CUDA-based native library.

#### Ubuntu 16.04/17.10
After driver installation, run followings to install the CUDA-based native library.
~~~
# install CUDA native library if you need CUDA-based solvers.
sudo apt-get install libsqaodc-cuda-9-0
~~~
libsqaodc-cuda packages are post-fixed by CUDA version.  If you use CUDA 9.2-based native libraries, package name is libsqaodc-cuda-**9-2**.

#### CentOS(RHEL) 7
Download one of RPMs shown below based according to CUDA versions of your preference.
- [libsqaodc-cuda-9-0](
https://github.com/shinmorino/sqaod/blob/gh-pages/archive/sqaod-0.3.1-packages/centos7/libsqaodc-cuda-9-0-0.3.1-1.el7.x86_64.rpm)
- [libsqaodc-cuda-9-2](https://github.com/shinmorino/sqaod/blob/gh-pages/archive/sqaod-0.3.1-packages/centos7/libsqaodc-cuda-9-2-0.3.1-1.el7.x86_64.rpm)

~~~
rpm -Uvh <RPM file>
~~~

### 5. installing python package

#### Python 2.7/3.5/3.6/3.7.
To install sqaod python package, use pip as shown below.
~~~
pip install -U sqaod
~~~

#### Python 3.3/3.4 (and 3.8) (Not tested on 3.3/3.4, but should work.)

##### Ubuntu
Please install the developer package of libsqaodc.
~~~
sudo apt-get install  libsqaodc-dev
~~~
##### CentOS(RHEL) 7
Please download the developer packages and install it with rpm command.
- [libsqaodc-devel](https://github.com/shinmorino/sqaod/blob/gh-pages/archive/sqaod-0.3.1-packages/centos7/libsqaodc-devel-0.3.1-1.el7.x86_64.rpm)
~~~
sudo rpm -Uvh libsqaodc-devel-0.3.1-1.el7.x86_64.rpm
~~~

##### Pip installation
~~~
pip install -U --global-option build_ext  sqaod
~~~

### 6. Running examples

Python examples are in [sqaod/sqaodpy/examples](https://github.com/shinmorino/sqaod/tree/master/sqaodpy/example).  The below is an example to run dense graph annealer.

~~~
wget https://raw.githubusercontent.com/shinmorino/sqaod/master/sqaodpy/example/dense_graph_annealer.py
python dense_graph_annealer.py
~~~

### 7. Using libraries of your choice.

 When installing libsqaodc package, sse2 and avx2 versions of native libraries are installed.  The default is the **avx2 version**.  With Haswell CPUs or later, avx2 version is the recommendation for better performance.<BR>
To choose which version to enable, use update-alternative as shown below.
##### Note: The default package is changed to avx2 version from Beta2 Update1.

~~~
 $ sudo update-alternatives --config libsqaodc.so.0
 There are 2 choices for the alternative libsqaodc.so.0 (providing /usr/lib/libsqaodc.so.0).

   Selection    Path                                    Priority   Status
 ------------------------------------------------------------
 * 0            /usr/lib/libsqaodc-avx2/libsqaodc.so.0   50        auto mode
   1            /usr/lib/libsqaodc-avx2/libsqaodc.so.0   50        manual mode
   2            /usr/lib/libsqaodc-sse2/libsqaodc.so.0   20        manual mode
 
 Press <enter> to keep the current choice[*], or type selection number: 
~~~
