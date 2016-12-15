# 程序使用说明

## 环境搭建

### 安装ROS

* [安装ROS](http://www.ros.org/install/ )

### 安装附加包

* 注意版本号
 
```shell
# Needed
sudo apt install libsdl1.2-dev libsdl-image1.2-dev
sudo apt install ros-kinetic-navigation ros-kinetic-teleop-twist-joy
sudo apt install ros-kinetic-rosbridge-suite ros-kinetic-serial
# Optional
sudo apt install ros-kinetic-freenect-stack ros-kinetic-openni* libfreenect-dev 
sudo apt install ros-kinetic-joy-listener ros-kinetic-joy-teleop ros-kinetic-teleop-tools ros-kinetic-teleop-twist-keyboard
sudo apt install ros-kinetic-lms1xx
```
### 安装ARIA-1.9.2

* [下载地址](http://robots.mobilerobots.com/wiki/ARIA )

``` shell
sudo dpkg -i libaria*
```

### 编译（在link-for-lv分支下）

```shell
catkin_make
```

### bashrc文件配置

* 仅为示例

```shell
# P3AT
alias MobileSim="/usr/local/MobileSim/MobileSim"

# ROS
source /opt/ros/kinetic/setup.bash
export ROS_WORKSPACE=/home/zs/catkin_ws
export ROS_PACKAGE_PATH=${ROS_WORKSPACE}:${ROS_PACKAGE_PATH}
source ${ROS_WORKSPACE}/devel/setup.bash
export ROS_IP=192.168.1.117
# current machine
# export ROS_MASTER_URI=http://192.168.1.117:11311
# remote machine
# export ROS_MASTER_URI=http://192.168.1.134:11311
```

## 使用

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

## 程序学习

* [ROS wiki](https://wiki.ros.org)