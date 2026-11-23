# 工作日志3（2026-11-23）

## 一、工作小记

### 1. anaconda + pytorch（GPU）
- 用清华镜像安装 **Miniconda**，创建 conda 环境 `cv`（Python 3.11）
- 从阿里云镜像下载 **torch 2.10.0+cu129** + **torchvision 0.25.0+cu129**（官方源超时，改用国内镜像）
- 验证：`torch.cuda.is_available()` = True，设备 **RTX 5050**，CUDA 12.9，GPU 矩阵运算正常

### 2. ROS2 Jazzy + 小海龟
- 配置清华 ROS2 源，安装 `ros-jazzy-desktop`
- 源码 `source /opt/ros/jazzy/setup.bash` 写入 `.bashrc`
- 跑通 **turtlesim**（小海龟成功出现）

### 3. 修复 man 手册
- 发现 WSL 是**精简版**（`/usr/bin/man` 是桩脚本，只打印"系统已精简"）
- 尝试 `unminimize` 但 `dpkg --verify` 太慢
- 最终用 `dpkg-divert` 找回真 man（`/usr/bin/man.REAL`），`man man` 能正常翻页

## 二、关键命令记录

```bash
# anaconda + pytorch
conda create -n cv python=3.11 -y
pip install torch torchvision --index-url https://mirrors.aliyun.com/pytorch-wheels/cu129/

# ROS2
apt-get install -y ros-jazzy-desktop
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtlesim_node

# man 修复
dpkg-divert --list | grep man
rm -f /usr/bin/man && mv /usr/bin/man.REAL /usr/bin/man
```

## 三、遇到的问题与解决

1. **pytorch 官方源超时**：改用阿里云 pytorch-wheels 镜像下载 wheel，本地安装
2. **`curl: command not found`**：WSL 精简版没装 curl，改用 `wget`
3. **man 是桩脚本**：WSL 精简版移除了手册，用 `dpkg-divert` 恢复

## 四、下一步

- 学习 Linux 命令 / bash / Make / CMake
- 摄像头调用（usbipd 透传）
- 完成自我检验小任务
