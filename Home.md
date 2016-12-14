# 程序使用说明

## 环境搭建

### 安装ROS

* [安装ROS](http://www.ros.org/install/ )

### 安装附加包

* 注意版本号
 
```shell
sudo apt install libsdl1.2-dev libsdl-image1.2-dev
sudo apt install ros-kinetic-move-base
sudo apt install ros-kinetic-freenect-stack ros-kinetic-openni* libfreenect-dev ros-kinetic-serial
sudo apt install ros-kinetic-joy-listener ros-kinetic-joy-teleop ros-kinetic-teleop-tools ros-kinetic-teleop-twist-joy ros-kinetic-teleop-twist-keyboard
sudo apt install ros-kinetic-lms1xx
```
### 安装ARIA-1.9.2

``` shell
sudo dpkg -i libaria*
```

### 编译（在link-for-lv分支下）

```shell
catkin_make
```

### bashrc文件配置

```shell
source /opt/ros/indigo/setup.bash
export EDITOR='subl'
# source /home/zs/Downloads/TestingPackages/sim_ws/devel/setup.bash

# For multipule machine name resolution
# export ROS_IP=10.0.126.2
# export ROS_MASTER_URI=http://10.0.126.3:11311

# for new msg build
# (deprecated with rosbuild and be replaced with catkin)
#export ROS_PACKAGE_PATH=~/Documents/zsProjects/zsP3AT/zsROS_ws/:${ROS_PACKAGE_PATH}
#export ROS_WORKSPACE=~/Documents/zsProjects/zsP3AT/zsROS_ws/

# ROS 3dSimuation_ws
#export ROS_PACKAGE_PATH=/home/zs/Documents/zsProjects/zsP3AT/zssim_ws:${ROS_PACKAGE_PATH}
#export ROS_WORKSPACE=/home/zs/Documents/zsProjects/zsP3AT/zssim_ws/

# ROS Testing Packages
export ROS_WORKSPACE=/home/zs/Downloads/TestingPackages/sim_ws
export ROS_PACKAGE_PATH=${ROS_WORKSPACE}:${ROS_PACKAGE_PATH}

# to find the new executable, you have to update the config and source the setup.bash in your catkin_ws
# If you are using catkin, make sure you have sourced your workspace's setup.sh file after calling catkin_make but before trying to use your applications:

source ${ROS_WORKSPACE}/devel/setup.bash

# For usimg mobildrobots software
alias MobileSim="/usr/local/MobileSim/MobileSim"
```

### 模拟器上使用

```shell
roscore

roscd zs_launch_files/
./zs_tools.sh cmee

roslaunch zs_launch_files zs_rosaria.launch

roslaunch zs_launch_files zs_proxy.launch

roslaunch zs_launch_files zs_move_base.launch

roslaunch zs_launch_files zs_client.launch
```

* 或

```shell
# for simulator
roscore
roscd zs_launch_files/
./zs_tools.sh cmee
roslaunch zs_launch_files zs_p3at_rviz_full.launch
```

### 真机上运行

```shell
roscore

sudo chmod a+rwx /dev/ttyS0
roslaunch zs_launch_files zs_rosaria_ex.launch

roslaunch zs_launch_files zs_move_base_ex.launch

roslaunch zs_launch_files zs_proxy.launch
```

### 运行前请确定网络地址