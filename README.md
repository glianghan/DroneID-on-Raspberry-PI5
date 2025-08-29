# 树莓派上构建DroneID解调项目完整指南

## 项目概述
本文档详细描述了在树莓派平台上构建和配置DJI DroneID解调项目的完整过程。该项目用于解码和分析无人机识别信号。

## 环境准备

### 1. 获取项目源码
```bash
git clone https://githubfast.com/proto17/dji_droneid.git
cd dji_droneid
```

### 2. 系统环境更新
```bash
sudo apt update
sudo apt upgrade -y
```

### 3. 安装Octave
```bash
sudo apt install octave
```

## 依赖库安装

### Turbofec库安装
Turbofec是Turbo码编解码的核心库，必须完全构建和安装。

**安装步骤：**
```bash
# 安装必要的构建工具
sudo apt install -y autoconf automake libtool build-essential

# 克隆ARM架构适配版本!!(注意，安装的是arm架构的版本，不是x86架构的版本)
git clone https://github.com/udevlog/turbofec-arm.git
cd turbofec-arm

# 配置和编译
autoreconf -i
export am_cv_ar_interface=BSD
./configure am_cv_ar_interface=BSD
make
sudo make install
```

### CRCpp库安装
CRCpp库用于CRC校验计算，仅需要头文件。

**安装步骤：**
```bash
git clone https://github.com/d-bahr/CRCpp.git
cd CRCpp
mkdir -p build
cd build
cmake ..
make
sudo make install
```

## 项目编译

### C++程序编译
进入项目目录，编译C++程序：

```bash
cd ~/dji_droneid/cpp

# 编译add_turbo程序
g++ add_turbo.cc -o add_turbo -std=c++11 \
    -I/usr/local/include/turbofec_arm \
    -L/usr/local/lib \
    -lturbofec

# 编译remove_turbo程序
g++ remove_turbo.cc -o remove_turbo -std=c++11 \
    -I/usr/local/include/turbofec_arm \
    -L/usr/local/lib \
    -lturbofec
```

## Octave扩展包安装

### 安装Control和Singal包
```bash
# 下载Control包
wget https://downloads.sourceforge.net/project/octave/Octave%20Forge%20Packages/Individual%20Package%20Releases/control-3.4.0.tar.gz

# 安装依赖库
sudo apt install liboctave-dev build-essential gfortran pkg-config
sudo apt install libblas-dev liblapack-dev libreadline-dev libfftw3-dev

# 启动Octave并安装singal包
octave
pkg install control-3.4.0.tar.gz
pkg install -forge signal
```

## 项目运行

### 执行解调分析
```bash
cd ~/dji_droneid/matlab/updated_scripts
octave
process_file
```

### 预期输出
成功运行后，程序将输出解码后的帧数据和解调结果：

![输出帧示例](输出帧.png)
![输出结果示例](输出结果.png)

## 故障排除

### 常见问题解决

#### 1. 树莓派远程连接问题
如果遇到树莓派无法正常远程连接的情况，请参考以下解决方案：
- [树莓派远程连接问题解决指南](https://blog.csdn.net/C_V_C/article/details/121009893)

#### 2. 编译错误排查
- 确保所有依赖库已正确安装
- 检查头文件路径是否正确
- 验证库文件链接是否正确

#### 3. Octave包安装问题
- 确保网络连接正常
- 检查依赖库是否完整安装
- 必须使用管理员权限安装

## 注意事项

1. **系统兼容性**：本指南适用于基于ARM架构的树莓派系统
2. **权限要求**：部分安装步骤需要管理员权限
3. **网络环境**：确保网络连接稳定，能够访问GitHub等代码仓库
4. **存储空间**：确保有足够的磁盘空间用于编译和安装

## 技术支持

如果在构建过程中遇到问题，请：
1. 检查错误日志信息
2. 验证依赖库版本兼容性
3. 参考相关项目的官方文档
4. 在项目Issues页面寻求帮助

---

*本文档基于实际构建经验编写，如有更新请及时同步。*
