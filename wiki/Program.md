This page contains general knowledge of programming.

# Profile
* Visual Studio
* gprofile
* Valgrind
* Intel VTune

# ARM Program
* https://developer.arm.com/
* [OpenCV migrate to TI OMAP](http://processors.wiki.ti.com/index.php/Building_OpenCV_for_ARM_Cortex-A8), **http://blog.csdn.net/yangxueble/article/details/9268719 , **http://blog.csdn.net/yr119111/article/details/7732336
* [The ARM Computer Vision and Machine Learning library](https://github.com/ARM-software/ComputeLibrary) is a set of functions optimised for both ARM CPUs and GPUs using SIMD technologies

# IDE
* windows下visual studio community版本就够好了。
* linux下通常开源用的eclipse，netbeans都很好，由于使用JAVA，通常占用了太多的内存空间，推荐使用QtCreator
```
% module load qtcreator
% module load gcc (最新版GCC）
% qtcreator&
```

# Python
* Python相关资源 file://viewss/import/jszheng/Python/
  * 入门选择性看《学习手册》
  * 使用翻阅《标准库》和《Cookbook》
  * 建议使用IDE：pycharm， linux下用 
```
% module load anaconda3 pycharm
```
*  windows install anaconda from https://www.continuum.io/downloads/
  * [package documents](https://docs.continuum.io/anaconda/pkg-docs)
  * use `conda update --all` to latest version. now 2.7x and 3.5x
  * [scripts to switch python2/3 on windows](http://192.168.199.250/Vision/vision_docs/tree/master/programming)
  * `pip list --outdated`
  * `pip install --upgrade tensorflow`
* Python Computing
  * [scipy reference](https://docs.scipy.org/doc/scipy/reference/)
* [OpenCV extension for python](https://github.com/renatoGarcia/opencv-swig)