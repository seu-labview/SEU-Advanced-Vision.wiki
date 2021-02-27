## 安装教程

- OS：Ubuntu 18.04

### Python 依赖

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install python3-pip python3 git pyqt5-dev -y
mkdir ~/.pip && touch ~/.pip/pip.conf && echo -e "[global]\nindex-url = https://pypi.tuna.tsinghua.edu.cn/simple" >> ~/.pip/pip.conf
pip3 install --upgrade pip # your pip version must be >= 19.3.
git clone https://github.com/seu-labview/SEU-Advanced-Vision
cd SEU-Advanced-Vision
pip3 install -r requirements.txt
```

### RealSense

[官方教程](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md)

重新连接相机并运行 `realsense-viewer` 来测试

