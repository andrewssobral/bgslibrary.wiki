## Building BGSLibrary with Python support

* Tested on:

* * Ubuntu 14.04 
* * Python 2.7.6
* * GCC 4.8.4
* * OpenCV 2.x

* Dependencies:

* * Boost library
* * Python library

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