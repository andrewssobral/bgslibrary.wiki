## Building BGSLibrary with Python support

* Tested on:

* * Ubuntu 14.04 
* * Python 2.7.6
* * GCC 4.8.4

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
