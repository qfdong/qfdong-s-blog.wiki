This is where we keep all documents for vision algorithm team's. Since it is in public domain, it is not used for real project code. For confidential code, please check in to linux network https://git.artosyn.com

# Projects
* [Sirius](./wiki/Sirius)
* [2017 Weekly Status](./wiki/WeeklyStatus2017)
* [2017 Technical Forum](./wiki/TechForum2017)

# Topics
* [Hardware](./wiki/Hardware)
* [Program](./wiki/Program)
* [OS and Driver](./wiki/OsDriver)
* [Math Library](./wiki/MathLib)
* [CNN](./wiki/CNN)
* [SLAM](./wiki/SLAM)
* [Stereo](./wiki/Stereo)
* [Stitching](./wiki/Stitching)
* [Benchmark and Competitor Analysis](./wiki/Benchmark)
* [Algorithm](./wiki/algorithm)

# Data Sets
* [KITTI Vision Benchmark Suite](http://www.cvlibs.net/datasets/kitti)
* [Middlebury](http://vision.middlebury.edu/)
* [MPI Sintel Flow Dataset](http://sintel.is.tue.mpg.de/)
* [The PASCAL Visual Object Classes](http://host.robots.ox.ac.uk/pascal/VOC/)
* [PASCAL 2](http://www.pascal-network.org/?q=node/15)
* [ImageNet](http://www.image-net.org/)
* [Place2](http://places2.csail.mit.edu/)
* [MIT Scene Parsing Benchmark](http://sceneparsing.csail.mit.edu/)
* [Common Object in Context](http://mscoco.org/) from Microsoft
* [Oxford VGG datasets](http://www.robots.ox.ac.uk/~vgg/data/)
* [Microsoft Air Sim for Drone](https://github.com/Microsoft/AirSim)
* [UKBench](http://www.vis.uky.edu/~stewe/ukbench/)
* [NYU Depth Dataset V2](http://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html)
* [SUN3D A Database of Big Spaces Reconstructed using SfM and Object Labels](http://sun3d.cs.princeton.edu/)
* [VideoNet Team](http://videonet.team/)
    * [Visual Object Tracking Challenge](http://votchallenge.net)
    * [Multiple Object Tracking Benchmark](https://motchallenge.net/)
    * [DAVIS: Densely Annotated VIdeo Segmentation](http://davischallenge.org/index.html)
* [ChaLearn Looking at People](http://chalearnlap.cvc.uab.es/)
* [VisualData](http://www.visualdata.io/)

# Company
* [DJI](www.dji.com)
  * [Inspire-2](http://www.dji.com/cn/inspire-2)
* [StradVision](http://www.stradvision.com/)
* [Inuitive](http://inuitive-tech.com/)
* [深鉴科技](http://www.deephi.com/)
* [寒武纪科技](http://www.cambricon.com/)
* [Willow Garage](http://www.willowgarage.com/)
* 3D  Camera
  * [Softkinetic](https://www.softkinetic.com/)
  * [Htptagon](http://hptg.com/)
  * [Corephotonics](http://corephotonics.com/)
  * [PMD](http://www.pmdtec.com/)
  * [Zed from Stereolabs](https://www.stereolabs.com/zed/specs/)
  * [DUO](https://duo3d.com/) from [code laboratories](https://codelaboratories.com/)
  * [FLIR Machine Vision](https://www.ptgrey.com/)
  * [图漾科技](http://www.percipio.xyz/)
  * [弼智仿生](http://corephotonics.com/)
  * [奥比中光](http://www.orbbec.com.cn/)
  * [肇观电子](http://www.nextvpu.com/)
  * [盈芯信息科技](http://www.rgbdsense.com)
  * [触景无限科技(北京)有限公司](http://www.senscape.com.cn/)
  * [北京伟景智能科技有限公司](http://www.vizumtech.com/)
* [思岚科技](http://www.slamtec.com/)
* [速感科技](http://www.qfeeltech.com/)
* [纵目科技](http://www.zongmutech.com/)
* [中科慧眼](http://www.smartereye.com/)
* [远形时空](http://www.visensing.com/)
* [中科视拓](http://www.seetatech.com/)


# IT
## 开发服务器
* artosyn-vision: 
  * 192.168.199.186 
  * ubuntu 14
  * 用于vision linux，RTOS开发
* alphago: 
  * 192.168.199.168
  * ubuntu 16， 16 core server， 1080Ti
  * 用于机器学习
  * [安装记录](./wiki/alphago_install_notes)
* 使用
  * 找人开账号
  * 拷贝~manager下的 .bashrc .bash_alias
  * module avail 看可以用的工具

## 共享盘
建议将 \\\\viewss\\import 映射为Z盘，便于大家共享比较大的不适合用gitlab管理的资源

##  git 版本管理
常用的工具有
* [官方windows版](https://git-for-windows.github.io/)
* [集成到explorer](https://tortoisegit.org/) , 有可能带来explorer不稳定，系统开销大。
* [sourcetree](https://www.sourcetreeapp.com/)
* [git 中文帮助](https://git-scm.com/book/zh/v2)
* 每一个clone含有完整的depot信息，可以完全离线操作版本管理。可以push到任何其他地方，也可以pull任意其他人的checkin。

Windows开放网络的账号自由注册，请填写真实信息便于沟通。请使用puttygen产生RSA key才能check-in.

Linux内网中的gitlab地址是 git.artosyn.com. 请使用linux账号登陆，第一次会报登陆错误并锁定，随后管理员会审查并打开。如果还不能登录请找管理员。
* 虚拟机的IE版本太低，无法正确显示网页，请安装chrome (\\file\import\jszheng\ChromeStandaloneSetup.exe 32b版，如果你的虚拟机是64b选择ChromeStandaloneSetup64.exe ) 或使用linux系统的firfox.
* Linux的git客户端
```
module load giteye
GitEye &
由于它是基于eclipse的，会在当前工作目录创建一个.project文件，你需要在全局的.ignore中添加一行'/.project'。
git config --global core.excludesfile '~/.gitignore'
```
* Ubuntu下可以自己安装[GitKraken](https://www.gitkraken.com)
* [Linux 产生SSH key的帮助](http://192.168.199.250/help/ssh/README.md)

## Markdown
The best ways to manage document is with code. Markdown is good enough and in fact this wiki is build upon it.
* [Haroopad](http://pad.haroopress.com/) is the best free markdown editor on windows. 
* [gitlab支持的markdown帮助](http://192.168.199.250/help/user/markdown)

## module：环境管理工具
Linux下各种工具和不同版本需要设置的环境变量冲突时会带来很多意想不到的问题，请尽量减少登陆设置的环境变量，在自己的.cshrc中设置
```
% source /eda/hdk/tcshrc
或是.bashrc中
% . /eda/hdk/bashrc
然后用
% module avail # 查看可用module
% module load <tool> # 装载tool环境，最新版本
% module load <tool>/<version> # 装载tool特定版本环境
% module unload <tool> # 卸载tool环境
% module list # 查看当前装载环境

试图加载同一个工具的不同版本会报冲突，需要先unload。

帮助文档
  man module
  man modulefile
```
## LSF
要想充分利用computer farm，需要用LSF来提交job。
* 当你用MobaXterm连接到一个server时候注意开始的提示，Moba其实开了一个X Server在你的windows虚拟机上。并且提示IP值，你需要设置DISPLAY变量到该IP。
```
setenv DISPLAY ###.###.###.###:0.0
```
* 打开gvim确定该xwin程序可以显示
* 测试bsub可用
```
bsub gvim
```
* 实际应用中只需要对资源要求高的程序用bsub
* 一些常用的命令
```
bjobs # 查看已经提交的命令，特别需要查看是否有挂起的job占用大量资源
bhist # 查看作业历史
bpeek #监视作业输出
bkill  #kill一个作业
bhosts #LSF计算节点列表
bqueues  #查看LSF队列
lsload  #查看计算节点负载
bsub -n Z -q QUEUENAME -i INPUTFILE -o OUTPUTFILE COMMAND  #其中：
        # Z提交作业需要的线程数
        # -q指定作业提交的队列。如果不添加 -q选项，系统将把作业提交到默认的作业队列
        # INPUTFILE表示程序需 要读入的文件
        # OUTPUTFILE表示输出文件名，作业提交后的输出到标准输出信息将会保存在这个文件中
```

## JIRA
项目管理工具
* http://192.168.205.218:8081