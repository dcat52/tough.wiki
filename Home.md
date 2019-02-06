# Welcome to the wpi-humanoid-tough wiki!

Adapted from [WPI Install Instructions](https://github.com/WPI-Humanoid-Robotics-Lab/tough/wiki/Tough-0.11-Installation-using-vcstool). Adaptation uses catkin build.

Follow instructions above replacing catkin-make with "catkin build".

Additionally needed to follow these instructions found [here](https://github.com/AppImage/AppImageKit/issues/571):
`sudo apt-get install cmake libgtest-dev`
`cd /usr/src/gtest`
`sudo cmake CMakeLists.txt`
`sudo make`
 
`# copy or symlink libgtest.a and libgtest_main.a to your /usr/lib folder`
`sudo cp *.a /usr/lib`