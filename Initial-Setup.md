# 1. Flash SD
Please flash your SD card as specified in [here](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write).
After initial boot:
```bash
sudo apt update
sudo apt upgrade
```
Enable auto login to avoid losing ssh connection, by uncommenting the following lines in `AutomaticLoginEnable = true` and `AutomaticLogin = user` (put your username on `user`)
```bash
sudo nano /etc/gdm3/custom.conf
```

Include CUDA headers, by pasting this on `bashrc`
```
# cuda 10.2
export CUDA_HOME=/usr/local/cuda
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64:/usr/local/cuda/extras/CUPTI/lib64
export PATH=$PATH:$CUDA_HOME/bin
```

> **_NOTE:_** Its always good to disable wifi power saving when developing on the nano `sudo /sbin/iw dev wlan0 set power_save off`

# 2. Python 3.7

This project is based on Python 3.7 but the Jetson Nano Dev Kit comes with Python 3.6 preinstalled, so we must install it:
 ```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install -y python3.7-dev
sudo rm /usr/bin/python3
sudo ln -s /usr/bin/python3.7 /usr/bin/python3
sudo apt-get install python3-pip
sudo -H pip3 install --upgrade numpy
```

# 3. OpenCV 4.6.0 + CUDA

Pre-installed OpenCV on the Jetson Nano has no CUDA support, so we need to override it (this step might take up to 3hs). First check available RAM+swap space with

```bash
free -m
```

If available space is less than 8.5 GB we need to temporary expand swap space

```bash
sudo swapoff -a
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

> **_NOTE:_** Reverse swap to its previous size by re-running the above commands changing `8G` with the desired size

Then:

```bash
wget https://github.com/Qengineering/Install-OpenCV-Jetson-Nano/raw/main/OpenCV-4-6-0.sh
sudo chmod 755 ./OpenCV-4-6-0.sh
./OpenCV-4-6-0.sh
```

When working inside a virtual env, it might be that the system installed wrapper `cv2` is not found, so we have to add it. After activating the virtual env (i.e. `source venv/bin/activate`) run the following:

```bash
cp -r $(/usr/bin/python3 -c "import cv2, inspect; from pathlib import Path; print(Path(inspect.getfile(cv2)).parent)") $(python -c "import site; print(site.getsitepackages()[0])") 
```

# 4. Realsense SDK

Enable the Barrel Jack connector on the Jetson Nano as specified in https://jetsonhacks.com/2019/04/10/jetson-nano-use-more-power/ . Then run:

```bash
git clone https://github.com/jetsonhacks/installRealSenseSDK.git && cd installRealSenseSDK
./buildLibrealsense.sh
echo 'export PYTHONPATH=$PYTHONPATH:/usr/local/lib/python3.7/pyrealsense2' >> ~/.bashrc
source ~\.bashrc
```

# 5. Numba

```bash
git clone https://github.com/wjakob/tbb.git
cd tbb/build
cmake ..
make -j 1
sudo make install
sudo apt install -y llvm-10
export LLVM_CONFIG=/usr/bin/llvm-config-10
```

Then inside your Python virtual environment (see section below):
```bash
python -m pip install --upgrade pip
pip install llvmlite
pip install Cython
pip install wheel
pip install scipy==1.3.3
pip install numba
```

# 6. ROS Melodic

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt-get update
sudo apt install ros-melodic-desktop-full
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## a. Setup catkin workspace

First of all, we have to setup a catkin workspace for `Python 3` for which we need to install some tools

```bash
sudo apt-get install python3-venv python3-catkin-pkg-modules python3-rospkg-modules
mkdir -p ottobot_ws/src
cd ottobot_ws && catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3
python3 -m venv venv # Always good to work in virtual envs
source devel/setup.bash
source venv/bin/activate
```

> **_NOTE:_** Remember to add cv2 wrapper to this virtual environment as shown above on section 2

## b. cv_bridge support with Python3 and OpenCV 4.6.0

Download `cv_bridge` package for `noetic`. Although the Nano comes with Ubuntu 18.04(i.e. `melodic`), `noetic` is the one with support for installed OpenCv 4.*.

```bash
cd src
git clone -b noetic https://github.com/ros-perception/vision_opencv.git
```

Then, we need to modify line 11 in `~/ottobot_ws/src/vision_opencv/cv_bridge/CMakeLists.txt` from:

`find_package(Boost REQUIRED python37)`

to 

`find_package(Boost REQUIRED python3)`

Finally we build the package

```shell
cd ~/ottobot_ws
catkin_make
```

## c. tf2 support for Python 3
Install empy

```bash
sudo apt-get install python3-empy
```

Compile tf2 inside the catkin workspace

```bash
cd ~/ottobot_ws/src
git clone -b melodic-devel https://github.com/ros/geometry2.git
cd ..
catkin_make
```

## d. Get the Ottobot ROS package

```
cd src
git clone https://github.com/pfontana96/ottobot_ros.git
cd src/ottobot_ros && pip install -r requirements.txt
```

Now you need to enable hardware on PWM pins (32 and 33 on Jetson Nano) on:
```bash
sudo /opt/nvidia/jetson-io/jetson-io.py
```

> **_NOTE:_** There're some known issues with this python executable. See https://www.youtube.com/watch?v=eImDQ0PVu2Y if you encounter any