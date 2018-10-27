Sqaod version 1.0 provides binary packages for native backend libraries for Ubuntu 16.04/18.04 and CentOS(RHEL) 7.  
Here's a version matrix.

| distro       | version   | CUDA version |
|----          |----       |----          |
| Ubuntu       | 16.04 LTS | 9.0, 10.0    |
|              | 18.04 LTS | 10.0         |
| CentOS(RHEL) | 7         | 10.0         |

#### Policy to supporting versions.
1. For Ubuntu LTS, sqaod binary packages are released on Ubuntu 16.04 LTS or later.  Currently packages are released for Ubuntu 16.04/18.04.
1. For Ubuntu non-LTS releases, sqaod binary packages will be released only on releases, <BR>
   (1) which is newer than the latest LTS (currently 18.04), <BR>
   (2) for which CUDA officially released.<BR>
1. For CentOS(RHEL), binary packages are provided from CentOS 7.

## Python versions

Python C-extensions in sqaod are compatible with Python 2.7 and Python 3.3 or later.<BR>
But before Beta2 Update1, binary wheel was provided only for Python 2.7 and 3.5, so you need to build from source if you are using other versions of python.<BR>
From Beta2 Update1, binary wheel will be released for Python 2.7, 3.5, 3.6, 3.7.  For Python 3.3 and 3.4, c-extensions are automatically compiled during pip installation.

| Python ver | package in PyPI         | status      |
|----        |----                     |----         |
|2.7         | wheel                   | tested      |
|3.3         | compiled on pip install | should work |
|3.4         | compiled on pip install | should work |
|3.5         | wheel                   | tested      |
|3.6         | wheel                   | tested      |
|3.7         | wheel                   | tested      |
