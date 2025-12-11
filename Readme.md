基本信息介绍

文件

文件介绍

	run.sh // 现使用脚本,直接启动便可启动所有需要的程序
	
	log       // 日志文件
	
	src
	
        	All_Topic // 所有的话题汇总
        	
        	get_depth  // 得到深度信息
        	
        	Img_Handle // 处理图像，深度神经识别
        	
        	judge_test // 裁判系统测试程序
        	
        	map_test // 地图（现用）
        	
        	my_msgss // 自定义消息类型
        	
        	parameter_server // 参数管理程序，管理所有参数
        	
        	Qt5_displayer // Qt界面可视化显示
        	
        	ros2-hik-mutiple-camera // 启动相机,hikvision相机节点
        	
        	ros2-mindvision-camera  // 启动相机,mindvision相机节点
        	
        	serial // 串口程序，收发裁判系统
        	
        	Video_save // 保存录像，方便后期回顾
        	
 	.gitignore // git上传忽略的文件
 	
 	
环境准备

这里假设你是一台装好了操作系统，其他啥环境都没有的电脑

系统环境：Ubuntu22.04

安装ros2

	鱼香ros一键安装：
	
	wget http://fishros.com/install -O fishros && . fishros
	
安装opencv4.8.0（请看看自己现在的时代的版本）

sudo apt-get install libopencv-dev(我暂时只能下到4.5.2的版本)

安装 pcl库（点云数据处理库）

	简单apt安装：
	
	sudo apt-get install libpcl-dev
	
	（未经测试，有报错请先自行查找原因）
	
安装雷达驱动

	驱动地址：
	
	https://github.com/zyicome/lidar_driver.git
	
	使用方法：
	
	mkdir livox_ros2_driver
	
	cd livox_ros2_driver
	
	git clone https://github.com/zyicome/lidar_driver.git
	
	colcon build
	
	//可能会出现报错，这时候就按照ctrl+左键对应到错误的地方，加上#include <memory>
	
	//测试:
	
	. install/setup.bash
	
	ros2 launch livox_ros2_driver livox_lidar_launch.py
	
	//能启动不报错一般就没什么问题
	
	
安装nvinfer (用于神经网络加速)

	1：安装好CUDA

	2：安装CUDA扩展库 -- sudo apt-get install nvidia-cuda-toolkit

	3: 安装TensorRT -- 官网下载地址：https://developer.nvidia.com/nvidia-tensorrt-8x-download

	4：在Img_Handle的cmakelists下修改所需库的路径，确保能够引用到

	请参考网上资料 -- NVIDIA
	
	
可能出现的问题：

	1：./run.sh: Permission denied
	
   	解决方法：找到test.sh文件，右键打开属性，进入permission，把execute打开即可
   	
	2: run.sh文件的路径需要修改一下，根据雷达驱动的位置进行修改即可
	
