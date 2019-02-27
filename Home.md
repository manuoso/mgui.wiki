Welcome to the mgui wiki!

## DEPENDENCIES
### MANDATORY
* [CMAKE >= 3.8](https://cmake.org/install/) 
* [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page)
* [rapidjson](https://github.com/Tencent/rapidjson)

### COMMUNICATIONS
* [Fastcom](https://github.com/Bardo91/fastcom) unicast_interface

### GUI's
* [PCL](https://github.com/PointCloudLibrary/pcl) 1.8 or later
* [Qt5](https://www.qt.io/download) 
* [motion_planning](https://github.com/Bardo91/motion_planning) 
* [Marble](https://marble.kde.org/sources.php) From source code installation

### Receivers
* [UAL](https://github.com/grvcTeam/grvc-ual)

## INSTALLATION GUIDE
1. Clone the repository
``` 
git clone https://github.com/manuoso/mgui.git
```
2. Create build folder and compile
``` 
mkdir build
cd build
cmake ..
make
```
3. Install the library

```
sudo make install
```

## INSTALLATION GUIDE (as ros package using catkin)
1. Create a your workspace folder
``` 
mkdir catkin_ws
```
2. Create the source folder 
``` 
cd catkin_ws 
mkdir  src
```
3. clone the repository
``` 
cd src
git clone https://github.com/manuoso/mgui.git
```
4. Go to the root of your workspace and compile
``` 
cd ..
catkin_make
```