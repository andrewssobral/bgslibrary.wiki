## BGSLibrary v2.0.0 with QT GUI 

* Download binaries for Windows (x86/x64):

* * Download [bgslibrary2_qtgui_opencv320_x64.zip](https://github.com/andrewssobral/bgslibrary/releases/download/bgslib_qtgui_2.0.0/bgslibrary2_qtgui_opencv320_x64.zip)

* * More info: https://github.com/andrewssobral/bgslibrary/releases/tag/bgslib_qtgui_2.0.0

![BGSLibrary QT GUI](https://sites.google.com/site/andrewssobral/bgslibrary_qt_gui.png "BGSLibrary QT GUI")

## Building QT GUI from Linux / Mac OS X 

* Dependencies:

* * OpenCV 2.x or 3.x

* * Qt 5 library (Tested with Qt 5.6.2)

* Installing dependencies on Mac OS X:
```
brew install opencv3 --with-ffmpeg --with-qt5 --HEAD
brew link --overwrite --dry-run opencv3
```

* Step-by-step Instructions
```
git clone https://github.com/andrewssobral/bgslibrary.git

cd bgslibrary/gui_qt/build
cmake ..
make

cp bgslibrary_gui ../../ 

./bgslibrary_gui 
```

![BGSLibrary QT GUI](https://sites.google.com/site/andrewssobral/bgslibrary2_qt_gui_osx.png "BGSLibrary QT GUI")