# Goal
* [Sirius](Sirius)芯片三季度tape-out，年底有样片，能demo。
* 完成配套的初步中间件支持和简单的demo， 能定位算法的性能瓶颈并优化， 在 [Sirius](Sirius) 中能实时运行。

# Action Items
- [x] CEVA Validation
    - [x] Floating point 
    - [x] Sliding Window related instruction
    - [x] Communication and Synchronization related
    - [x] DMA 
- [ ] CNN running on CEVA
    - [x] CDNN framework lib
    - [ ] CDNN Generator  90%
    - [ ] CNN 量化与优化  50%
    - [ ] CDNN 在多核上的运行 
- [x] AlexNet/Yolo 的CEVA移植 
    - [x] 卷积向量化产生器 
    - [x] 编写Yolo bounding box向量化
    - [x] 编写region Layer向量化
    - [x] 编写NMS向量化
    - [x] 整体的性能优化 30%
- [ ] SLAM
    - [x] ORB SLAM 的依赖性分离 
    - [x] ORB SLAM profile
    - [x] g2o 单精度数值精度分析
    - [ ] VINS mono 的依赖性分离 
    - [ ] VINS mono profile
    - [ ] 分离出ARM/CEVA运行的部分 50%
    - [ ] 数学库的移植与优化
    - [ ] CEVA部分的移植与优化
- [ ] 全景RGBD
    - [x] 算法的确定和评估
    - [ ] 双目深度算法的CEVA移植
    - [ ] stiching算法的CEVA移植
- [ ] CEVA run-time
    - [x] free RTOS 移植到CEVA
    - [x] ARM，DSP多核编程与同步机制 80%
    - [ ] CEVA-VX
- [ ] CEVA benchmark with other chip
    - [x] 研究其他芯片开发环境
    - [ ] per-library call performance data
    - [ ] 反汇编性能差距较大函数，看汇编级差别
- [ ] 其他CV算法CEVA移植
    - [x] 算法的确定和评估
    - [ ] 畸变矫正
    - [ ] BM3D
- [ ] 编译与优化技术
    - [ ] LLVM/Clang研究
    - [ ] NEON 等CPU向量化研究
    - [ ] ARM Compute Library、
    - [ ] OpenCL Compiler和代码产生
    - [ ] 其他编译优化技术

# Weekly Status
<table>
<tbody>
<tr class="odd">
<td align="left"><p>Week</p></td>
<td align="left"><p>进度</p></td>
</tr>
<tr class="even">
<td align="left"><p>1</p></td>
<td align="left"><ul>
<li>开发完成了适用于各种情况的内存动态分配方式, 优化了dma中间层代码 (刘剑）</li>
<li>CDNN 1.0 的 128KB DTCM版本的程序已经可以正常运行 （董启凡，朱文静）</li>
<li>evaluate ISP bi-linear 程序原始的bilinear程序处理的图像长度宽度都不能超过2048，最后把图像切成tile，分块处理，已经完成DMA的设计。（董启凡）</li>
<li>看Yolo以及概念相似的SSD这些物体检测的net （朱文静）</li>
<li>通过比对LocalBundleAdjustment函数各段运行时间，定位了导致串行ORB-SLAM2运行时间增加的程序段，没有中断变量，执行了多次优化，导致运行时间增加，串行情况下可能暂时无法解决这一问题。（常皓）</li>
<li>cevaxm4 subsystem的仿真环境初步成型，替换memory 处理pin之后core的synthesis。（刘聪）</li>
</ul></td>
</tr>
<tr class="odd">
<td align="left"><p>2</p></td>
<td align="left"><ul>
<li>ceva的DebugAPI中的多核软件仿真结果正确（董启凡）</li>
<li>简单的量化发现与CEVA CDNN 1.0比较符合，继续研究（董启凡）</li>
<li>image scale up 重新研究，大致可以一个Core完成（董启凡）</li>
<li>获取了3个网上的免费网络定点优化程序，需要后续研究。（郑金山）</li>
<li>研究R-CNN SPPnet Fast R-CNN Faster R-CNN Yolo SSD 这一系列演化的物体检测算法 (朱文静）</li>
<li>优化了allocate的代码,修改了里面对于freelist的元素的查找方式，改善了之前的方式会造成allocate使用越用越慢的情况.(刘剑）</li>
<li>完成了ORB-SLAM2自身第三方依赖库DBow2的精简。 （常皓）</li>
<li>Cevaxm4的synthesis, formality和SOC仿真环境的调试。（刘聪）</li>
</ul></td>
</tr>
<tr class="even">
<td align="left"><p>3/4  outing</p></td>
<td align="left"><ul>
<li>完全理解CEVA generator 卷积层和全连接层的数据行为（董启凡）</li>
<li>移植双目测深度和张氏标定法的畸变矫正程序到CEVA（董启凡）</li>
<li>pdma在veloce能够正确地运行而SDK model有问题，尝试ceva中barrier功能.(刘剑）</li>
<li>已经将ORB-SLAM2自身的第三方库DBoW2和g2o精简完毕。尚未简化的外部依赖库还有EIGEN3、suitespare和CV的一些文件（常皓）</li>
<li>CEVA synthesis and delivery, debug formality问题。semaphore的集成也许有问题，需要仿真确认。</li>
<li>CV Libray 中  Canny Fast ORB GFTT CCL这些feature的文档整理 (朱文静）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>5</p></td>
<td align="left"><ul>
<li>春节</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>6</p></td>
<td align="left"><ul>
<li>找到跟generator精度差异1的根源，理论依据还需要摸索。Norm层有些数据还提取不对 （董启凡）</li>
<li>查找了linux内核的同步机制及实现机制, 阅读并测试了一下exclusive access的用法(刘剑)</li>
<li>整理移交feature相关工作 (朱文静）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>7</p></td>
<td align="left"><ul>
<li>研究linux中RCU的原理和实现, 规划设计多核互斥锁的实现(刘剑)</li>
<li>Generator现在已经完成，获取的数据，完全和ceva的Generator一致（董启凡）</li>
<li>CDNN进行硬件仿真, 图像数据略有误差，可能与CDNN自带的decoder不一致（董启凡）</li>
<li>CEVA formality pass, Subsystem with DDR/A7/NOC can run on veloce。（刘聪）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>8</p></td>
<td align="left"><ul>
<li>调试Veloce上跑cdnn数据装载和运行卡住问题（董启凡）</li>
<li>移植Yolo，转weights。还需要自己编写batchnorm层（董启凡）</li>
<li>CEVA harden的综合和formal过，验证timer与相关中断（刘聪）</li>
<li>研究锁与无锁的实现 (刘剑)</li>
<li>已经基本实现了将ORB-SLAM2中Tracking线程生成的关键帧数据以二进制数据进行存取的程序，SLAM 培训和协作（常皓）</li>
<li>上大学生实习安排</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>9</p></td>
<td align="left"><ul>
<li>Veloce仿真问题定位到指令SDK的结果与RTL不匹配，提交CEVA debug（董启凡）</li>
<li>对之前的同步问题的总结, 开始写具体的线程同步时方式的代码实现 (刘剑)</li>
<li>移除suitesparse库相关依赖项，ORBSLAM2正常运行，位姿估计结果正常。.测试了KITTI01和03的路测数据集合（常皓）</li>
<li>CEVA subsystem中添加debug用UART，单核的harden已经提交（刘聪）</li>
<li>上大学生第一周到公司IT相关事项，任务初步安排。</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>10</p></td>
<td align="left"><ul>
<li>Yolo继续移植，量化为16b, 尝试后面量化到8b。（董启凡）</li>
<li>准备无锁的原子操作实现 (刘剑)</li>
<li>多核通信的调试，中断有问题（刘剑，刘聪 ，董启凡）</li>
<li>CEVA的DCG综合（刘聪）</li>
<li>ORB SLAM中的矩阵运算研究，linux编译环境的研究（董启凡）</li>
<li>双目算法完成，准备报告。</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>11</p></td>
<td align="left"><ul>
<li>Alexnet Emulation 结果与simulation不一致，cycle数也不一致，需要debug（董启凡）</li>
<li>Yolo2继续量化，分析精度（董启凡）</li>
<li>atomic操作的实现，整理代码，等待veloce环境（刘剑）</li>
<li>利用树莓派建立验证系统，测试算法的运行速度，profile代码执行。1fps （常皓）</li>
<li>总结双目（郁怀波）ORB（王涛），其他研究继续</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>12</p></td>
<td align="left"><ul>
<li>继续修正Yolo卷积接近原始版本（董启凡）</li>
<li>整理DSP代码提交到gitlab，多核数据通信和任务调度整体架构的设计，等待SOC仿真环境（刘剑）</li>
<li>完成树莓派上系统配置，编译了eigen3, opencv和ORB SLAM，可以使用gprof分析，尝试用DS5-community做交叉编译（常皓）</li>
<li>CDNN RTL 与csim不匹配提交CEVA，等待中</li>
<li>上大工作计划安排（燕明），双目总结 code check-in（郁怀波）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>13</p></td>
<td align="left"><ul>
<li>验证卷积层已经可以跟原始算法接近，region layer还是浮点。有DMA设计的基本思路（董启凡）</li>
<li>完成了核间数据传输的底层与os之间的连接代码在veloce环境开始调试 （刘剑）</li>
<li>DS-5社区版交叉编译动态调试完成，可以远程观察动态运行，需专业版看到独立CPU（常皓）</li>
<li>双目算法code整理和相关tool准备。</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>14(清明节)</p></td>
<td align="left"><ul>
<li>DS-5 stream line观察ORB SLAM2的运行。（常皓）</li>
<li>初步测试浮点单元在仿真中结果scalar/vector相同，功能基本是正确的。但是toolbox的model并不完全相同（董启凡）</li>
<li>Yolo继续实现，浮点精度与VS版本不一样（CPU）（董启凡）</li>
<li>veloce基本多核程序跑通， 在veloce上初步验证了之前的自旋锁 ，增加了多核打印的同步机制（刘剑）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>15</p></td>
<td align="left"><ul>
<li>CEVA确认vsspmac的后续NOP问题导致RTL结果出错。AlexNet仿真结果通过（董启凡）</li>
<li>YOLO大kernel的分拆代码编写（董启凡）</li>
<li>帮助评估畸变矫正程序初版（董启凡）</li>
<li>初步实现了在不带RTOS的环境中双核之间的互相扔任务（刘剑）</li>
<li>上大：路径规划基本完成（王权），IMU算法基本了解，数据采集和简单显示（曹旭东）双目算法继续优化（郁怀波+孙大鹏）双目接入SLAM，目前发现feature点太少（王涛）畸变矫正算法初版交付优化（王杰超）图像拼接算法理解，优化中（徐杰）</li>
<li>DS5专业版profile ORB SLAM2，用PCL实时显示点云图（常皓）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>16</p></td>
<td align="left"><ul>
<li>继续YOLO卷积拆分使得可以放在DTCM内， AlexNet速度的优化。（董启凡）</li>
<li>继续畸变矫正程序 （王杰超，董启凡）</li>
<li>双核打印问题找到原因，验证ARM DSP写DDR同步（刘剑）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>17/18 五一节</p></td>
<td align="left"><ul>
<li>通过DS-5自带的streamline工具，完成了对orb_slam2中Tracking线程和LocalMapping线程的分析（常皓）</li>
<li>ROS下双目深度信息的发布（常皓，王涛）</li>
<li>调试解决读延迟不够问题，完成allocate代码和测试，以及对应的内存布局设计。开始写具有多核调度的api,完成初始化过程中各个核之间的同步功能，且测试通过 （刘剑）</li>
<li>优化YOLO CONV的速度 （董启凡）</li>
<li>stich算法后优化（王杰超，徐杰）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>19</p></td>
<td align="left"><ul>
<li>针对CONV中channel主导方向优化减少DMA的无谓消耗，有明显效果（董启凡）</li>
<li>简单的不包含os的多核任务交互的流程的设计，基本实现单核实现双任务的上下文切换（刘剑）</li>
<li>完成了ORB_SLAM2中LoopClosing线程的性能分析和特征提取程序的分离（常皓）</li>
<li>双目SSE优化基本完成（徐杰）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>20</p></td>
<td align="left"><ul>
<li>Generator的编写，目前对AlexNet和YOLO分别编写，CONV cycle数超过理论peak的一半。（董启凡）</li>
<li>多任务分配这一块已经打通了master core到slave core之间的任务分配。查出exclusive的size不同导致失败（刘剑）</li>
<li>stitching修改后code上传（王杰超）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>21</p></td>
<td align="left"><ul>
<li>卷积产生器合并, CONV cycle数基本上是理论peak的一半。, AlexNet 41ms, Yolo Tiny ~160ms. （董启凡）</li>
<li>核间通信中数据和任务分别处理的方式合并成了一套方式，并对mcci中的中断处理以及后续处理流程进行了进一步梳理. 固定核间通信传输数据结构（刘剑）</li>
<li>ORB SLAM降低特征提取金字塔数目尝试, 基本可在kitti有同样效果, 时间由1.2 降到0.5s （常皓）</li>
<li>尝试研究通过vanishing point来求解室内几何形状. （常皓）</li>
<li>上大考试</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>22(端午节)</p></td>
<td align="left"><ul>
<li>继续Alexnet优化, DMA由于环境带宽导致还是比较慢. FC Layer和Tile划分的优化（董启凡）</li>
<li>帮助调试新环境DDR driver导致的问题, 配合验证SMMU（刘剑）</li>
<li>上大考试</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>23</p></td>
<td align="left"><ul>
<li>e^x的定点化，BatchNormal Layer的CEVA实现（董启凡）</li>
<li>ORB-SLAM中双精度转单进度的尝试，由于H矩阵非正定导致闭环优化失败，需要进一步研究解决方案。（常皓）</li>
<li>Single View Metrology方面，已经完成了vanishing point的提取，可以绘制出水平方向的vanishing line。（常皓）</li>
<li>ARM与DSP交换的测试和API研究（刘剑）</li>
<li>上大考试</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>24</p></td>
<td align="left"><ul>
<li>完善batch normal层的程序，尝试在veloce新build中跑CNN，目前有问题，调试中。（董启凡）</li>
<li>DSP与ARM中断验证，函数传递实现中。DSP互访TCM验证（刘剑）</li>
<li>特征提取部分双精度转单精度。完成除了闭环和优化部分之外的双精度转换。（常皓）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>25</p></td>
<td align="left"><ul>
<li>完成了CDNN的batchnorm layer，Scale Layer的添加, Tiny Yolo所有的网络都在ceva上实现 （董启凡）</li>
<li>Debug veloce平台的最新版Sirius仿真程序 （董启凡 刘聪）</li>
<li>以曲线拟合函数参数估计问题为例找到单精度版g2o非正定原因，修正后可以运行但是精度有明显下降。（常皓）</li>
<li>多核相互访问各自DTCM测试，DSP重启测试，新版veloce环境中pdma测试 （刘剑）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>26</p></td>
<td align="left"><ul>
<li>多核的4K图像的高斯滤波算法的实现，用于测试ceva功耗（董启凡）</li>
<li>调试DMA性能达到9.1GB/s,解决配置问题和Queue Descriptor没有对齐问题问题（董启凡）</li>
<li>调试CDNN在新平台的运行问题（董启凡）</li>
<li>ceva内部和外部data dma测试（刘剑） </li>
<li>arm和dsp之间任务交互的代码实现。已经可以实现arm指派的特定任务（在dsp端实现）在dsp中运行起来</li>
<li>实现了g2o单精度化, 在KITTI和优化球形轨迹中能做到无太大的精度差异 （常皓）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>27</p></td>
<td align="left"><ul>
<li>继续Debug CDNN on Veloce，还是很难定位出错点（董启凡）</li>
<li>移植Ristretto，未来与Generator定点化结合（董启凡）</li>
<li>初步完成arm给DSP的任务传输，和DSP任务切换（刘剑）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>28</p></td>
<td align="left"><ul>
<li>CEVA 带宽测试，内部DDR没有问题，外部DMA较低 （董启凡）</li>
<li>exp近似算法的比较，选择更精确但是慢一些的算法 （董启凡）</li>
<li>增加了单精度ORB-SLAM2与原版同GroundTruth数据对比, 目前单精度基本可用（常皓）</li>
<li>在ceva平台下实现了DBoW2，成功读取Vocabulary。编译通过fBoW库。（常皓）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>29 24-July</p></td>
<td align="left"><ul>
<li>老版本Eigen部分可编译，追踪ORB-SLAM中对eigen的使用，评估移植困难度（常皓）</li>
<li>generator的完善，以及CDNN框架对应的修改。（董启凡）</li>
<li>sunrpc移植：将glibc中的sunrpc自动生成stub代码的机制移植过来，自动生成arm和dsp端参数打包和函数封装的代码（刘剑）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>30 31-July</p></td>
<td align="left"><ul>
<li>ORB-SLAM中DBoW替换为fbow，还有bug，调试中。（常皓）</li>
<li>g2o的eigen寻找与替换工作，同时参照matlab简易版本。（常皓）</li>
<li>能够实现裸机arm调用dsp函数的基本过程的呈现（刘剑）</li>
<li>完善了generator，使得产生的qcnet数据符合CDNN的规范，继续研究整型宽度和溢出检查。（董启凡）</li>
<li>熟悉CEVA编程环境与CVlib，与Ti开发环境对比（张枫）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>31 07-Aug</p></td>
<td align="left"><ul>
<li>研究不同精度CNN在CEVA中相对浮点的精度影响（董启凡）</li>
<li>Sirius环境下AlexNet仿真可以跑过，卷积用38.6ms，整个50.5ms，继续优化性能。（董启凡）</li>
<li>rpc gen通过的测试包括：arm调用dsp中任意一个算法函数，arm调用算法程序运行在dsp的core0和core1，dsp高负载的模拟测试，复杂参数（结构体）传递测试（刘剑）</li>
<li>实现基于fbow的ORB_SLAM2，ceva仿真平台下，实现了矩阵的基本运算，LU分解与矩阵求逆。（常皓）</li>
<li>C66x硬件仿真平台编译流程通过，测试sobel ，corr，median等基础函数的cycles。编写xm4测试用例，修改支持128k data memory（张枫）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>32 14-Aug</p></td>
<td align="left"><ul>
<li>Sirius下AlexNet仿真优化，发现DDR自动power-off问题，DMA抢占LSU/QMgr问题（董启凡）</li>
<li>rpc调用DSP完整过程实现通过，40k-cycle（刘剑）</li>
<li>初步看CEVA IDE对比TI filter/scale/corr在CEVA上有10x的性能提升（张枫）</li>
<li>ceva的IDE中实现了四元数与其基本的运算，去共轭，以及旋转矩阵R和四元数的相互转换，继续移植fbow（常皓）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>33 21-Aug</p></td>
<td align="left"><ul>
<li>继续优化AlexNet, 在Sirius veloce中整个网络计算耗时为41.8ms, 软件仿真耗时为35.4ms.(512KB版本软件耗时为32ms) （董启凡）</li>
<li>初步完成CV lib基本函数的的veloce仿真，可以跟TI的开发平台的数据开始对比。数据比IDE高最多一倍，继续debug（张枫） </li>
<li>将ceva 工具链部署到230服务器上，方便最后A7，CEVA,M7统一编译。 考虑arm dsp交互这一块arm的linux dirver的写法（刘剑）</li>
<li>参考matlab版g2o实现2d的图优化，fbow移除CPUID依赖。（常皓）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>34 28-Aug</p></td>
<td align="left"><ul>
<li>CNN VPU利用率实测（董启凡）</li>
<li>准备培训资料（董启凡）</li>
<li>找到test性能不合理的原因，IDE仿真和Veloce结果符合，13同样功能test （张枫）</li>
<li>自己实现矩阵运算，简易g2o的实现目前还有问题，对比fbow与DBoW2在树莓派上的性能（常皓）</li>
<li>检查ARM-DSP的通信开销，发现DSP开销大的原因由20Kcycle -> 7k cycle. 通信机制linux driver 的基本思路与软件这边进行了讨论，定下了基本框架 （刘剑）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>35 04-Sep</p></td>
<td align="left"><ul>
<li>准备CEVA培训资料和练习（董启凡）</li>
<li>总结Conv层的优化Tile划分策略（董启凡）</li>
<li>FAST 算法与ORB算法的支持128K DTCM的工作. 软仿测试大图640*480的时间测试，时间上升大约1.6倍（张枫）</li>
<li>优化DSP端通信开销到2K+, ARM端性能分析定位在SRAM代码读取上需要继续分析。（刘剑）</li>
<li>NOVAteck SDK研究（刘剑）</li>
<li>安装机器学习机: 基本开发环境， Movidius NCS可运行并初步获得性能参数。</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>36 11-Sep</p></td>
<td align="left"><ul>
<li>训练用darknet识别拖鞋（董启凡）</li>
<li>CNN Kernel的调优，增加unroll，5x5卷积优化（董启凡）</li>
<li>准备培训CEVA编程，第一次讲座（董启凡）</li>
<li>重新分割tile到96x92是Fast9的性能差距降到1.14倍（张枫）</li>
<li>NVT板子关闭debug寄存器后屏蔽掉出错警告，可以运行CEVA程序，linux与DSP可通信。（刘剑）</li>
<li>安装机器学习机：所有常用的framework，imagenet data set, models</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>37 18-Sep</p></td>
<td align="left"><ul>
<li>Tiny Yolo Training study试图减少参数，使用VOC数据集试图得到与作者训练结果一致，目前还不能从头开始训练（董启凡，刘聪）</li>
<li>Kernel 5x5 基本上做好（董启凡）</li>
<li>优化ORB的性能，block大小，内存的分配重新优化（张枫）</li>
<li>Novatech的开发板可以从ultron分配大空间到CEVA，可以接JBOX调试(无rtos)和下载程序（刘剑）</li>
<li>BLAS库的研究，也许CEVA会提供</li>
<li>Generator production计划中</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>38 25-Sep</p></td>
<td align="left"><ul>
<li>CDNN计划和action item listing，人力安排（ </li>
<li>1x1 7x7 kernel实现优化，channel wise conv优化，CDNN1.0 for novatech （董启凡）</li>
<li>caffe编译for generator，收集caffe model，分析（董启凡，张枫）</li>
<li>ncnn, mobile DL研究（张枫）</li>
<li>orb提前收尾，性能数据比较（张枫，刘权）</li>
<li>llvm compile eigen, collect g2o call to eigen, AVX2 on CEVA （常皓）</li>
<li>novatech开发版打通uItron到CEVA通路，CEVA JBOX debug通路（刘剑，刘聪）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>39</p></td>
<td align="left"><ul>
<li>国庆中秋休假</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>40 09-Oct</p></td>
<td align="left"><ul>
<li>完成1x1, 7x7 filter。(董启凡)</li>
<li>完成generator端split/concat和新的连接方式，DSP端解析（张枫）</li>
<li>googlenet generator端可跑（董启凡，张枫）</li>
<li>novatech开发板打通ISP->DSP->Display通路，简单filter可以运行，帧率控制和计时摸索中（刘剑，董启凡)</li>
<li>VINS漂移问题研究，添加reset条件，研究滑动窗口法相关内容，确定之前修改位姿为当前帧对应位姿（常皓）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>41 Oct-16</p></td>
<td align="left"><ul>
<li>CDNN generator DSP端concat/split层的实现，解决分配错误，添加debug代码，目前conv比对通过，pooling层错误找到（董启凡，张枫）</li>
<li>novatech CDNN1.0代码移植错误定位到是硬件没有配置none-linear单元的原因，修改代码已经可以避免存储访问越界死机错误（刘剑，董启凡)</li>
<li>尝试编译顶视解决方案，调整代码，添加线特征的ORB-SLAM代码（常皓）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>42 Oct-23</p></td>
<td align="left"><ul>
<li>CDNN generator pooling layer完成，修正norm layer为动态fraction，1x1结果不对，调试中 （董启凡，张枫）</li>
<li>ALexnet 512k版在novatech板上运行起来，128k版发现DMA配置错误调试中 （董启凡，刘剑）</li>
<li>传统CV demo 添加canny检测，角点检测 （张枫）</li>
<li>线特征ORB-SLAM2完成，调试中：特征太少问题，垂直相交线的问题 （常皓）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>43 Oct-30</p></td>
<td align="left"><ul>
<li>CDNN Generator: 1x1完成，split/concat layer调试中，修改memory分配计算问题（董启凡，张枫）</li>
<li>传统CV demo 添加fast9, gfft. orb有问题反馈到novatech （张枫）</li>
<li>Tiny Yolo单帧可以运行，DMA带宽测试达到novatech测试的84% （4.7GB/s or 5.7GB/s) （董启凡，刘剑）</li>
<li>VINS改为顶视线特征版，研究相关论文（常皓）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>44 Nov-6</p></td>
<td align="left"><ul>
<li>CDNN generator：Concat/Split layer跑通，google inception部分基本可以对上， eltwise Layer实现中（董启凡，张枫）</li>
<li>DEMO：Canny边缘检测库没有去除非线性指令导致错误，需要novatech修正，提交CV lib中需要修改的部分。 （张枫）</li>
<li>DEMO: AlexNet DMA配置不同导致结果不对调试中</li>
<li>DEMO：确认novatech 4SPU带浮点 （董启凡）</li>
<li>DEMO：ORB角点检测通过，Affine Transformation App代码测试通过 （张枫）</li>
<li>VINS调试，丢失特征问题，加入ODOM，初步完成相机imu与码盘融合，有漂移定位到坐标系不同导致加速度错误累计误差 （常皓，张龙）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>45 Nov-13</p></td>
<td align="left"><ul>
<li>CDNN Generator：调试ConcatLayer 25of googlenet, 修正tile划分的一个bug （董启凡）</li>
<li>DEMO：查找到canny算法中存在有一个内存未释放导致连续帧操作失败。修复后，测试成功。ORB增加描点功能（张枫）</li>
<li>DEMO：DMA queue coherent问题导致结果不对，Tiny YOLO测试通过。DMA queue在片外性能不够好，需要上片内（董启凡）</li>
<li>DEMO：Toolbox版本不同编译出错问题，跟novatech必须保持一致版本才工作 </li>
<li>翌信evaluation：确认DSP不能做到需要的帧率，转交ISP team follow up （张枫）</li>
<li>ODOM频率不同插值处理，相机IMU不在质心的问题，odom为主，特征点多时VINS融合的框架代码编写 （常皓，张龙）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>46 Nov-20</p></td>
<td align="left"><ul>
<li>CDNN generator: 完成eltwiselayer, mobilenet 测试成功，在generator生成时发现有两处不支持的问题，正在修复当中。（张枫） </li>
<li>DEMO: Yolo调优，调整LSU取数时间点避免被DMA堵住，chunck size太小导致性能下降，增大会导致随机hang，在veloce上也测试了，问CEVA和novatech问题。</li>
<li>DEMO：解决Alexnet 芯片与软仿不一致的问题。（董启凡）</li>
<li>SLAM：继续调试VINS与ODOM的融合，测试偏差，方案改变为EKF，准备中。（常皓，张龙）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>47 Nov-27</p></td>
<td align="left"><ul>
<li>CDNN generator: 继续修改/debug, googlenet进步到 91 of 93, 修正了alexnet定点化的问题 （董启凡， 张枫）</li>
<li>DEMO：优化tiny yolo到3.7fps，修正了一些bug，测试了精度 （董启凡）</li>
<li>DEMO：算法部分完成，协助开发板运行/debug，DMA queue问题基本上解决 （董启凡，刘剑）</li>
<li>SLAM: 研究MSKF，调试代码，相机与底盘标定 （常皓，张龙）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>48 Dec-4</p></td>
<td align="left"><ul>
<li>CDNN generator: 完成了7x7 pool, 修正了一些bug，可以跑通googlenet，正在做resnet。重新整理框架。（董启凡， 张枫）</li>
<li>AR9101: debug死机问题，目前可以稳定跑 （刘剑）</li>
<li>AR9101: debug tiny yolo 跳框问题，修改了精度防止溢出。 （董启凡，刘剑）</li>
<li>扫地机：移植三分类yolo，修改了darknet2caffe的顺序bug。（董启凡）</li>
<li>扫地机：msckf实现移植，odom与camera同步问题 （常皓，张龙）</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>49 Dec-11</p></td>
<td align="left"><ul>
<li>OUR CDNN: 新框架googlenet通过，开始debug resnet18，选取segmetation样本作为测试。generator添加了region layer。（董启凡， 张枫）</li>
<li>CDNN 溢出问题研究：scale层，vsspmac溢出检测，修改qbit产生方式 （张枫）</li>
<li>OUR CDNN 优化：channel方向为主方式 （董启凡）</li>
<li>CDNN 2.0测试，generator在Alexnet/Yolo上还有问题，初步运行了googlenet得到C model的利用率（董启凡）</li>
<li>扫地机：三分类tiny yolo可以移植基本完成，数值稳定性更高（董启凡）</li>
<li>扫地机：数据集问题分析和算法改进研究，training （王斌）</li>
<li>扫地机：pc通讯完成，调试改善底层绕障功能 （常皓，张龙）</li>
</ul></td>
</tr>

<tr class="odd">
<td align="left"><p>50 Dec-18</p></td>
<td align="left"><ul>
<li>item1</li>
<li>item2</li>
</ul></td>
</tr>

<tr class="even">
<td align="left"><p>51 Dec-25</p></td>
<td align="left"><ul>
<li>item1</li>
<li>item2</li>
</ul></td>
</tr>

</tbody>
</table>

