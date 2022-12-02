
# 1. Flash SD
Please flash your SD card as specified in [here](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write)
After initial boot:
```bash
sudo apt update
sudo apt upgrade
```
# 2. OpenCV 4.6.0 + CUDA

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

# 3. Realsense SDK

Enable the Barrel Jack connector on the Jetson Nano as specified in https://jetsonhacks.com/2019/04/10/jetson-nano-use-more-power/ . Then run:

```bash
git clone https://github.com/jetsonhacks/installRealSenseSDK.git && cd installRealSenseSDK
./buildLibrealsense.sh
echo 'export PYTHONPATH=$PYTHONPATH:/usr/local/lib/python3.6/pyrealsense2' >> ~/.bashrc
source ~\.bashrc
```