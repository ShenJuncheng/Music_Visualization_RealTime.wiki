
```
cd Desktop

git clone https://github.com/ShenJuncheng/Music_Visualization_RealTime.git

cd /home/pi/Desktop/Music_Visualization_RealTime/src/ledAudio

sudo apt-get install qt5-default

sudo apt-get install qtcreator

sudo apt-get install qtdeclarative5-dev

sudo apt install qml-module-qtquick-controls2

sudo apt-get install qtmultimedia5-dev 

sudo apt-get install libqt5multimedia5-plugins


sudo apt-get install libqt5charts5-dev

sudo apt install lib*

sudo apt install qml*
```

```
mkdir build
cd build
qmake ../ledAudio.pro
make -j8
make install
sudo ./ledAudio
```
