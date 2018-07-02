# Calibration
标定的目的是获取相机的内参（焦距，图像中心，畸变系数等）和外参（R（旋转）矩阵T（平移）矩阵，用于对其两个相机）。目前比较常用的方法为张正友的棋盘格标定方法，Opencv和Matlab上均有实现。但是一般为了获取更高的标定精度，采用工业级的（60*60格子）玻璃面板效果会更好。并且有人也建议使用Matlab，因为精度包括可视化效果会更好一些，并且Matlab的结果保存为xml，Opencv也可以直接读入，但是步骤相对于Opencv的麻烦了一些。这是[Matlab标定工具箱](http://www.vision.caltech.edu/bouguetj/calib_doc/)的连接
* [Multi-Camera Self-Calibration](http://cmp.felk.cvut.cz/~svoboda/SelfCal/index.html), [source code on github](https://github.com/strawlab/MultiCamSelfCal/)
# Rectification

# Stereo Correspondence
## MBM (Multi-Block Stereo)
* [paper](http://192.168.199.250/Vision/Stereo/blob/master/doc/MBM_einecke2015.pdf)
* [Source Code](http://192.168.199.250/Vision/Stereo/tree/master/MBM)

## MPV  (Multi-Path Viterbi)
* [paper](http://192.168.199.250/Vision/Stereo/blob/master/doc/MPV_paper126.pdf)
* [Source Code](http://192.168.199.250/Vision/Stereo/tree/master/MPV)

# Triangulation


# Link
* [Introduction](http://www.vision.deis.unibo.it/smatt/Seminars/StereoVision.pdf) from [Stereo Vision and Applications](http://vision.deis.unibo.it/~smatt/stereo.htm)
* [Middlebury Stereo Evaluation](http://vision.middlebury.edu/stereo/eval3/)
 