<p align="center"><img src="https://raw.githubusercontent.com/andrewssobral/bgslibrary/master/docs/images/bgslibrary_ubuntu.png" border="0" /></p>

### Step-by-step Instructions

```
git clone --recursive https://github.com/andrewssobral/bgslibrary.git

cd bgslibrary/build
cmake ..
make -j $(nproc)

####### OPTIONAL #######
make install
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib

# The BGSlibrary is typically installed in the following directories by default: 
# `/usr/local/bin/` for the executable files
# `/usr/local/lib/` for the library files
# `/usr/local/include/bgslibrary` for the include files
########################

cd ..
chmod +x *.sh
./run_video.sh
./run_camera.sh
```

* Try some examples

* * https://github.com/andrewssobral/bgslibrary/tree/master/examples

* * https://github.com/andrewssobral/bgslibrary-examples




### (Video) Build & Execute BGSLibrary on MacOSX using CMake

<p align="center"><a href=https://www.youtube.com/watch?v=E7gm6sGSoIA>https://www.youtube.com/watch?v=E7gm6sGSoIA</a></p>
<p align="center">
<a href="https://www.youtube.com/watch?v=E7gm6sGSoIA" target="_blank">
<img src="https://raw.githubusercontent.com/andrewssobral/bgslibrary/master/docs/images/bgslib_macosx.png" width="600" border="0" />
</a>
</p>


### Uninstall
To uninstall the BGSlibrary, follow these steps:
```
$ cd bgslibrary/build
$ cat install_manifest.txt | xargs echo rm | sh
$ rm -rf /usr/local/include/bgslibrary
$ rm -rf /usr/local/lib/cmake/BGSLibrary
```

