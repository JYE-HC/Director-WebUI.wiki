# WSL 环境准备
## Step 1.

#### 更新英伟达显卡驱动！

## Step 2.

#### 安装 wsl2 ubuntu
```
echo "[wsl2]" > $env:USERPROFILE\.wslconfig
echo "networkingMode=mirrored" >> $env:USERPROFILE\.wslconfig
wsl --shutdown
wsl --install -d Ubuntu-24.04 --location D:\WSL\Ubuntu-24.04  --web-download
```
下载完成后，终端会卡住，让你输入用户名和密码。连续两次输入密码，输入密码的时候看不见字符的，没关系不要慌。

#### 在 wsl-ubuntu 中下载安装 cuda

```
cd ~/
mkdir downloads
cd downloads
wget https://developer.download.nvidia.com/compute/cuda/13.0.0/local_installers/cuda_13.0.0_580.65.06_linux.run
sudo sh cuda_13.0.0_580.65.06_linux.run --override
```

等待加载好后，先输入 accept，回车，然后按下方向键到 install，回车，等待安装完毕即可。
```
cat >> ~/.bashrc << 'EOF'

# CUDA 13.0 environment variables
export PATH=/usr/local/cuda-13.0/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-13.0/lib64:$LD_LIBRARY_PATH
EOF
```

## Step 3.
#### 下载 director-webui 代码

```
mkdir ~/softwares && cd ~/softwares
git clone https://github.com/JYE-HC/Director-WebUI.git
```
或者我也备份在了国内代码平台 gitee 的仓库，但这个仓库要手动更新同步，所以必须 github 为准。
```
mkdir ~/softwares && cd ~/softwares
git clone https://gitee.com/JYE-HC/Director-WebUI.git
```


# 安装

进入代码仓库，并执行安装脚本
```
cd Director-WebUI

# 运行脚本
./bootstrap.sh
```
除了配置 comfyui 目录选择1或2，以及 wsl 下可选用已经在 windows 下载好的大量模型文件的目录外，一律选择 y。

# 使用
## WSL 环境下使用
Director目录就在 \\\wsl.localhost\Ubuntu-24.04\home\你的wsl用户名\softwares\Director-WebUI，涉及到文件操作就去这个目录下。

日常启动就在 windows 下打开终端，然后输入 
```
wsl -e bash -c "~/softwares/Director-WebUI/bootstrap.sh restart"
``` 
就启动了。如果关闭就把启动命令的 restart 改成 stop，
```
wsl -e bash -c "~/softwares/Director-WebUI/bootstrap.sh stop"
```
即可。

## WSL 和 Linux 访问地址
comfyui 默认地址是 `http://127.0.0.1:28188`，浏览器输入访问即可。

director webui 默认地址是 `http://localhost:4173`，浏览器输入访问即可。