### 1. Dockerfiles
The new docker files are available at https://github.com/andrewssobral/docker/tree/master/bgslibrary

### 2. Docker images

The docker images are available at https://hub.docker.com/r/andrewssobral/bgslibrary/

### 3. Using pre-built docker images

#### 3.1 - BGSLibrary + OpenCV 3.4.7 + Python Wrapper + QT Gui + Examples
Dockerfile: https://github.com/andrewssobral/docker/blob/master/bgslibrary/opencv_3.4.7py38/Dockerfile
```
docker run -it --rm -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=$DISPLAY andrewssobral/bgslibrary:opencv_3.4.7py38 bash
```

#### 3.2 - BGSLibrary + OpenCV 3.4.16 + Python Wrapper + QT Gui + Examples
Dockerfile: https://github.com/andrewssobral/docker/blob/master/bgslibrary/opencv_3.4.16py38/Dockerfile
```
docker run -it --rm -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=$DISPLAY andrewssobral/bgslibrary:opencv_3.4.16py38 bash
```

#### 3.3 - BGSLibrary + OpenCV 4.6.0 + Python Wrapper + QT Gui + Examples
Dockerfile: https://github.com/andrewssobral/docker/blob/master/bgslibrary/opencv_4.6.0py38/Dockerfile
```
docker run -it --rm -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=$DISPLAY andrewssobral/bgslibrary:opencv_4.6.0py38 bash
```

---
## !!! Deprecated !!!

### Video tutorial

[Compiling BGSLibrary with Python support on Docker (Windows)](https://www.youtube.com/watch?v=j8mLDykqwmQ)

### Docker images

The docker images are available at https://hub.docker.com/r/andrewssobral/bgslibrary/

* **BGSLibrary 2.x + OpenCV 3.4.1 + Python 3.6**

* * docker pull andrewssobral/bgslibrary:opencv_3.4.1py36
* * https://github.com/andrewssobral/docker/blob/master/bgslibrary/from_opencv_341py36/Dockerfile

* **BGSLibrary 2.x + Python Wrapper + OpenCV 3.4.1 + Python 3.6**

* * docker pull andrewssobral/bgslibrary:opencv_3.4.1py36_boost_167py
* * https://github.com/andrewssobral/docker/blob/master/bgslibrary/from_opencv_341py36_boost_167py/Dockerfile

#### Older images
Docker images for BGSLibrary with OpenCV 2.4.13 and OpenCV 3.1.0.

* **Ubuntu 16.04 + VNC + OpenCV 2.4.13 + Python 2.7 + BGSLibrary (master branch)**
https://hub.docker.com/r/andrewssobral/bgslibrary_opencv2/

* **Ubuntu 16.04 + VNC + OpenCV 3.1.0 (+ contrib) + Python 2.7 + BGSLibrary (opencv3 branch)**
https://hub.docker.com/r/andrewssobral/bgslibrary_opencv3/

#### How to run

* Pull the latest image: ``` docker pull andrewssobral/bgslibrary_opencv3 ```

* Start the container: ``` docker run -it -p 5901:5901 andrewssobral/bgslibrary_opencv3 bash ```

* Start VNC: ``` /usr/bin/vncserver :1 -geometry 1280x800 -depth 24 && tail -f /root/.vnc/*:1.log ```

* VNC password: **password**

* Note: if you want to kill VNC: ``` vncserver -kill :1 ```

Enjoy it! ;-)



<p align="center"><img src="https://raw.githubusercontent.com/andrewssobral/bgslibrary/master/docs/images/bgslibrary_opencv3_docker.png" width="640" border="0" /></p>

