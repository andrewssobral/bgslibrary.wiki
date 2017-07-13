* Dependencies:

* * Boost library
* * Python library

## Building BGSLibrary with Python support on Windows

* Tested on:

* * Windows 10 Pro
* * Python 2.7.13 (Anaconda Python)
* * Visual Studio 2013 and 2015
* * OpenCV 2.4.10 and 3.2.0
* * Boost 1.64.0

### Compiling Boost with Python support on Windows

* Download **Boost 1.64.0** from https://dl.bintray.com/boostorg/release/1.64.0/source/

* Unzip at **C:\boost_1_64_0**

* Go to command line and run:
```
:: Setup
.\bootstrap.bat

:: Edit project-config.jam by adding the configuration below at the end of the file.
using python
    : 2.7                            # Version
    : C:\\Anaconda2\\python.exe      # Python Path
    : C:\\Anaconda2\\include         # include path
    : C:\\Anaconda2\\libs            # lib path(s)
    : <define>BOOST_ALL_NO_LIB=1
    ;

:: For Visual Studio 2013 users
.\b2 -j1 toolset=msvc-12.0 variant=release threading=multi link=static,shared runtime-link=static,shared --build-type=complete address-model=64 --stagedir=lib64-pyconda-msvc-12.0 --with-python stage

:: For Visual Studio 2015 users
.\b2 -j1 toolset=msvc-14.0 variant=release threading=multi link=static,shared runtime-link=static,shared --build-type=complete address-model=64 --stagedir=lib64-pyconda-msvc-14.0 --with-python stage
```

* At the end of compilation, all *.lib and *.dll files are available at:
```
:: For Visual Studio 2013
C:\boost_1_64_0\lib64-pyconda-msvc-12.0\lib

:: For Visual Studio 2015
C:\boost_1_64_0\lib64-pyconda-msvc-14.0\lib
```

### Compiling BGSLibrary with Python support on Windows

* Step-by-step Instructions
```
git clone https://github.com/andrewssobral/bgslibrary.git

cd build
cmake -DBGS_PYTHON_SUPPORT=ON ..
make

(add 'libbgs.so' to your Python path)

cd ..
python Demo.py
```


## Building BGSLibrary with Python support on Linux

* Tested on:

* * Ubuntu 14.04 
* * Python 2.7.6
* * GCC 4.8.4
* * OpenCV 2.x



* Step-by-step Instructions
```
git clone https://github.com/andrewssobral/bgslibrary.git

cd build
cmake -DBGS_PYTHON_SUPPORT=ON ..
make

(add 'libbgs.so' to your Python path)

cd ..
python Demo.py
```

### Building with Anaconda Python

```
conda install boost

git clone https://github.com/andrewssobral/bgslibrary.git
cd bgslibrary/build

cmake -DBGS_PYTHON_SUPPORT=ON \ 
  -DPYTHON_INCLUDE_DIR=$(python -c "from distutils.sysconfig import get_python_inc; print(get_python_inc())") \
  -DPYTHON_LIBRARY=$(python -c "import distutils.sysconfig as sysconfig; print(sysconfig.get_config_var('LIBDIR'))") \
  -DBOOST_INCLUDEDIR=$HOME/anaconda/include \
  -DBOOST_LIBRARYDIR=$HOME/anaconda/lib ..

make -j8

(add 'libbgs.so' to your Python path)

cd ..
python Demo.py
```

### Known Issues

* **error: variable type 'NumpyAllocator' is an abstract class** or **error: no member named 'refcount' in 'cv::Mat'**

* * Unsolved issue (Not compatible with OpenCV 3) 

* **fatal error: 'numpy/ndarrayobject.h' file not found**

* * Solution 1: 
```
Default Python:
export CFLAGS="-I /usr/local/lib/python2.7/site-packages/numpy/core/include $CFLAGS"

Anaconda Python:
export CFLAGS="-I $HOME/anaconda/lib/python2.7/site-packages/numpy/core/include $CFLAGS"
```

* * Solution 2: 
```
Default Python:
cd /usr/local/include
ln -s /usr/local/lib/python2.7/site-packages/numpy/core/include/numpy numpy

Anaconda Python:
cd $HOME/anaconda/include
ln -s $HOME/anaconda/lib/python2.7/site-packages/numpy/core/include/numpy numpy
```