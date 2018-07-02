# 目录结构
* /mnt/datasets 放数据集，这是SSD盘容量有限。
* /opt/dl_models 放模型和训练好的参数文件
  * tf_slim:
     * models: check out from https://github.com/tensorflow/models
     * data: 转换好的简单数据集
     * checkpoints: 预先训练好的一些网络
  * caffe_models:
     * PoseNet 需要修改的caffe : https://github.com/alexgkendall/caffe-posenet
     * SE-Net: https://github.com/hujie-frank/SENet
  * caffe2_models:
  * object_detection_models： for tensorflow
  * mobilenet_models: for tensorflow
  * Yolo_weights
* /opt 安装目录，通常用manager账号安装。 
* /opt/modulefiles module的描述文件

# 安装次序
## Nvidia相关开发工具
* Nvidia驱动，通过主控制台更新即可
  * (或者用 $ sudo apt-get install nvidia-current nvidia-settings **NO! 驱动版本不同可能导致cuda无法使用！**）
* https://developer.nvidia.com/computeworks
* https://developer.nvidia.com/deep-learning
  * cudnn 5 : tar ball， copy to cuda8
  * cudnn 6/7 : dpkg 安装
  * tensorRT
  * StreamSDK [TODO Oct EA]
* https://developer.nvidia.com/rdp/digits-download
  * https://github.com/NVIDIA/DIGITS
  * https://github.com/NVIDIA/DIGITS/blob/digits-5.0/docs/UbuntuInstall.md

```
  # For Ubuntu 16.04
  CUDA_REPO_PKG=http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_8.0.61-1_amd64.deb
  ML_REPO_PKG=http://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu1604/x86_64/nvidia-machine-learning-repo-ubuntu1604_1.0.0-1_amd64.deb

  # Install repo packages
  wget "$CUDA_REPO_PKG" -O /tmp/cuda-repo.deb && sudo dpkg -i /tmp/cuda-repo.deb && rm -f /tmp/cuda-repo.deb
  wget "$ML_REPO_PKG" -O /tmp/ml-repo.deb && sudo dpkg -i /tmp/ml-repo.deb && rm -f /tmp/ml-repo.deb

  # Download new list of packages
  sudo apt-get update

  sudo apt-get install digits

  sudo systemctl stop digits
  sudo nginx -s quit 
  # (install driver)
  sudo systemctl start digits

  sudo systemctl restart digits

  # 注意多个cudnn共存编译，缺省是7
  /usr/lib/x86_64-linux-gnu$ ll libcudnn*
  lrwxrwxrwx 1 root    root           29 9月  12 13:03 libcudnn.so -> /etc/alternatives/libcudnn_so
  lrwxrwxrwx 1 root    root           18 11月  7  2016 libcudnn.so.5 -> libcudnn.so.5.1.10*
  -rwxr-xr-x 1 alphago alphago  84163560 11月  7  2016 libcudnn.so.5.1.10*
  lrwxrwxrwx 1 root    root           18 4月  13 05:06 libcudnn.so.6 -> libcudnn.so.6.0.21
  -rw-r--r-- 1 root    root    154322864 4月  13 05:06 libcudnn.so.6.0.21
  lrwxrwxrwx 1 root    root           17 8月  26 06:43 libcudnn.so.7 -> libcudnn.so.7.0.2
  -rw-r--r-- 1 root    root    216729520 8月  26 06:43 libcudnn.so.7.0.2
  lrwxrwxrwx 1 root    root           32 9月  12 13:03 libcudnn_static.a -> /etc/alternatives/libcudnn_stlib
  -rw-r--r-- 1 alphago alphago  70364814 11月  7  2016 libcudnn_static_v5.a
  -rw-r--r-- 1 root    root    143843808 4月  13 05:06 libcudnn_static_v6.a
  -rw-r--r-- 1 root    root    210518252 8月  26 06:43 libcudnn_static_v7.a

  /usr/include$ ll *cudnn*
  lrwxrwxrwx 1 root root 26 9月  12 13:03 cudnn.h -> /etc/alternatives/libcudnn

  /usr/include/x86_64-linux-gnu$ ll *cudnn*
  -r--r--r-- 1 alphago alphago  99658 11月  7  2016 cudnn_v5.h
  -rw-r--r-- 1 root    root     98782 4月  13 05:06 cudnn_v6.h
  -rw-r--r-- 1 root    root    107150 8月  26 06:43 cudnn_v7.h
```


## Intel 相关开发工具
* MKL https://software.intel.com/zh-cn/mkl 【TODO】
* MKL-dnn https://github.com/01org/mkl-dnn 【TODO】

## 基础linux开发工具
* module

```
  % sudo apt install environment-modules
  # 修改自己home下的.bashrc
  . /usr/share/modules/init/bash
  export MODULEPATH=/opt/modulefiles
```

* copy manager下的.bash_alias
* 基本工具

```
  sudo apt-get install openssh
  sudo apt-get install openssh-server
  sudo apt-get update
  sudo apt-get install xterm
  sudo apt-get install moba
  sudo apt-get install gvim
  sudo apt-get install vim-gtk
  sudo apt install cmake-gui doxygen
  sudo apt install libopenblas-dev
  sudo apt install libeigen2-dev libeigen3-dev
```

* qtcreator跟driver有冲突

```
Could not initialize GLX
Aborted (core dumped)
修改bash添加下面两行可以解决
nvidia_driver=`dpkg --get-selections | awk '/nvidia-[0-9]+\t+install/ { print $1}'`
export LD_LIBRARY_PATH="/usr/lib/${nvidia_driver}/"
```

* OpenCV
  * cmake下载ipp有困难，通过翻墙下载。（路径从3rdparty/ippicv/ippicv.cmake获取）
    https://raw.githubusercontent.com/opencv/opencv_3rdparty/dfe3162c237af211e98b8960018b564bc209261d/ippicv
  * 最小3.3.0编译版已经安装在/usr/local中可以使用了。
  * depot直接编译版在/opt/opencv. 带有几乎所有的优化，用module load opencv/latest装入使用，如果要使用python，请使用py2或py3的版本添加了PYTHONPATH。

* python
  * ubuntu 16的pip是修改过的版本，任何人都可以安装但是放在了用户自己空间 (.local)，这会导致重复安装和磁盘空间浪费
  * pip本身升级在local，但是强制用apt-get版所以总是报warning。
  * 解决这个问题必须用源码安装pip，而且先要用pip3安装后再用pip安装，否则2.7的版本也指向了python3.5的路径
  * IPython 6已经不再支持3.3以下版本的python了，建议尽量使用python3.
  * 目前python2.7安装的是5.4版： sudo pip install ipython==5.4
  * 安装jupyter 
  * 使用国内镜像

```
alphago@alphago-dell:~/.config/pip$ cat pip.conf
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
# 或者在pip命令行指定url
$ pip -i https://pypi.tuna.tsinghua.edu.cn/simple ...
```
  * Cuda with Python: conda install accelerate
# 安装深度学习框架
根据 https://developer.nvidia.com/deep-learning-frameworks 安装。

* caffe： NV DIGITS 内置版本

```
ii  caffe-nv                                              0.15.13-1ubuntu16.04+cuda8.0                        amd64        Fast open framework for Deep Learning
ii  caffe-nv-tools                                        0.15.13-1ubuntu16.04+cuda8.0                        amd64        Fast open framework for Deep Learning (Tools)
ii  libcaffe-nv0                                          0.15.13-1ubuntu16.04+cuda8.0                        amd64        Fast open framework for Deep Learning (Libs)
ii  python-caffe-nv                                       0.15.13-1ubuntu16.04+cuda8.0                        amd64        Fast open framework for Deep Learning (Python)
```

* Tensorflow

```
sudo su
pip  install tensorflow      # Python 2.7; CPU support (no GPU support)
pip3 install tensorflow      # Python 3.n; CPU support (no GPU support)
pip  install tensorflow-gpu  # Python 2.7; GPU support
pip3 install tensorflow-gpu  # Python 3.n; GPU support 
module load anacond3
conda install tensorflow # 官方1.3，这里是1.2，注意更新。
exit
```

* caffe2
Python version 3+ is not yet supported, 使用系统的2.7版

```
module load caffe2
```

* CNTK

官方推荐使用anaconda3

https://docs.microsoft.com/en-us/cognitive-toolkit/setup-linux-python?tabs=cntkpy21

```
% module load anaconda3
% pip install https://cntk.ai/PythonWheel/GPU/cntk-2.1-cp36-cp36m-linux_x86_64.whl
```

* darknet

```
#Enter /home/manager/build directory
git clone https://github.com/pjreddie/darknet.git
cd darknet 
# do some changes in Makefile to enable cuda, cudnn, opencv
GPU=1
CUDNN=1
OPENCV=1
#just make or create a directory to make
make
#load darknet to use
module load darknet
```

* Torch 7

安装DIGIT已经自带了 https://www.nvidia.com/en-us/data-center/gpu-accelerated-applications/torch/

torch7-nv/unknown,unknown,now 0.10.7-1ubuntu16.04+cuda8.0 amd64 [installed,automatic]
  NVidia Torch Bundle (with CUDA). Made for DIGITS.

* Pytorch

```
# python2.7
sudo pip install http://download.pytorch.org/whl/cu80/torch-0.2.0.post3-cp27-cp27mu-manylinux1_x86_64.whl 
sudo pip install torchvision
# python3.5
sudo pip3 install http://download.pytorch.org/whl/cu80/torch-0.2.0.post3-cp35-cp35m-manylinux1_x86_64.whl 
sudo pip3 install torchvision
# anaconda (use manager account)
conda install pytorch torchvision cuda80 -c soumith
```

# MXNet

```
sudo pip install mxnet-cu80==0.11.0
sudo pip3 install mxnet-cu80==0.11.0
```

# Ristretto

```
cd /home/manager/build/
git clone https://github.com/pmgysel/caffe.git //the author's github depot
#copy the Makefile.config.example into Makefile.config and edit it
#edit Makefile.config to specify hdf5 path and use OpenCV3, not use cudnn
OPENCV_VERSION :=3
#add include path /usr/include/hdf5/serial  # for in ubuntu 16.0.4 the hdf5 path has been changed
INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include /usr/include/hdf5/serial/
#edit Makefile to add hdf5 lib
LIBRARIES += glog gflags protobuf boost_system boost_filesystem m hdf5_serial_hl hdf5_serial
#just make
make -j8
make test -j8
#to have all runtest pass you should change as https://groups.google.com/forum/#!topic/ristretto-users/iPFJmt2ufB0
make runtest -j8

```

# 其他

```
sudo pip install keras
sudo pip install theano
sudo pip install Lasagne
sudo pip install chainer
sudo pip install git+https://github.com/zsdonghao/tensorlayer.git

sudo pip3 install keras
sudo pip3 install theano
sudo pip3 install Lasagne
sudo pip3 install chainer
sudo pip3 install git+https://github.com/zsdonghao/tensorlayer.git

conda install keras
conda install theano
conda install Lasagne
conda install chainer
```

# CUDA 编程
* 使用eclipse

```
module load cuda/8.0
nsight &
cd <work_dir>
copy -r $CUDA_ROOT/samples .
# 用nsight打开任何一个项目中的 NsightEclipse.xml， 只需要选择sm6.0
```

