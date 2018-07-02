## ToDoList
- CEVA-XM4 DSP端代码实现
    - [x]  16bit_stride1_width&height_3x3
    - [x]  16bit_stride1_channel_3x3
    - [x] 8bit_stride1_width&height_3x3
    - [x] 8bit_stride1_channel_3x3
    - [x] 16bit_stride1_channel_1x1
    - [ ]  1x1的memory调度方式,需要全部改动
    - [ ]  16bit_stride1_width&height_1x1
    - [ ]  8bit_stride1_channel_1x1
    - [ ]  8bit_stride1_width&height_1x1
    - [ ] 11x11系列
    - [ ] 7x7系列
    - [ ] 5x5系列
    - [ ] 上述代码实现为stride1,需要扩展为stride2,stride4,并且保证代码在硬件上跑起来    
    - [ ] Concatlayer改为memcpy的方式,为了适应新的conv1x1卷积的计算.不得不改
    - [ ] 这么多的分支,如果判断哪个分支最优,需要实验并确定最优的策略
- Generator与CDNN功能的验证与性能分析以及进一步的优化
    - [ ] 浮点与定点差异的研究,并解决这个问题
    - [ ] 8bit计算的调优,提升速度从1.5倍到1.8倍
    - [ ] AlexNet 512KB与128KB跑通,性能分析与精度分析以及芯片实测
    - [ ] GoogleNet 512KB与128KB跑通,性能分析与精度分析以及芯片实测
    - [ ] ResNet18 512KB与128KB跑通,性能分析与精度分析以及芯片实测
    - [ ] MobileNet 512KB与128KB跑通,性能分析与精度分析以及芯片实测
    - [ ] Tiny-Yolo 512KB与128KB跑通,性能分析与精度分析以及芯片实测
    - [ ] YoloV2 512KB与128KB跑通,性能分析与精度分析以及芯片实测
    - [ ] MobileNet-SSD 512KB与128KB跑通,性能分析与精度分析以及芯片实测
    - [ ] 性能达不到要求的时候,需要dump波形进一步查看瓶颈并优化.
- 需要对其他部门的support
    - [ ] ceva_cv移植的support
    - [ ] OpenCV移植的support
    - [ ] 关于CEVA文档整理的support
- 下一代芯片sirius的支持
    - [ ] Sirius任意核运行cnn的framework
    - [ ] Sirius使用任意大小的sram跑cnn的framework
    - [ ] Sirius运行CNN的Demo
- 初步版本的generator与cdnn的release
    - [ ] ArCDNN接口封装,参考CDNN2.0,能够将任意一层的结果返回出来,添加自定义层并后续处理
    - [ ] 现有所有generator与cdnn分支的合并,并验证功能没有问题
- 现有客户网络的支持
    - [ ] OpenPose网络的实现以及与现有框架的合并
    - [ ] MTCNN网络的实现以及与现有框架的合并

## 优先级与时间节点

1.CEVA-XM4端代码实现

| 任务描述 | 人员分配 | 截止日期 | 优先级(0-10)|
|--------|--------|--------|--------|
| 1x1的memory调度方式,需要全部改动       |  董启凡      |一周,如果有别的task,需要delay|1|
| 16bit_stride1_width&height_1x1      |董启凡/刘思齐 |一天|1
| 8bit_stride1_channel_1x1  |董启凡/刘思齐|一天|1
| 8bit_stride1_width&height_1x1 |董启凡/刘思齐|一天|1
|11x11系列 |todo|一周|4
|7x7系列 |todo|一周|3
|5x5系列 |todo|一周|4
|以上为stride1,需要扩展为stride2,stride4,并且保证代码在硬件上跑起来    |todo|一周|3
|Concatlayer改为memcpy的方式,为了适应新的conv1x1卷积的计算.不得不改|todo|三天|1
|这么多的分支,如果判断哪个分支最优,需要实验并确定最优的策略|todo|三天|1

2.Generator与CDNN功能的验证与性能分析以及进一步的优化

| 任务描述 | 人员分配 | 截止日期 |  优先级(0-10)|
|--------|--------|--------|--------|
|浮点与定点差异的研究,并解决这个问题|todo|三天|0
|8bit计算的调优,提升速度从1.5倍到1.8倍|todo|三天|3
|AlexNet 16bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|0
|GoogleNet 16bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|0
|ResNet18 16bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|0
|MobileNet 16bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|0
|Tiny-Yolo 16bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡/杨文慧|一天|-1
|YoloV2 16bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|0
|MobileNet-SSD 16bit 128KB跑通,性能分析与精度分析以及芯片实测|沈静|一天|0
|AlexNet 8bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|1
|GoogleNet 8bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|1
|ResNet18 8bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|1
|MobileNet 8bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|1
|Tiny-Yolo 8bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡/杨文慧|一天|-1
|YoloV2 8bit 128KB跑通,性能分析与精度分析以及芯片实测|董启凡|一天|1
|MobileNet-SSD 8bit 128KB跑通,性能分析与精度分析以及芯片实测|沈静|一天|0
|AlexNet 16bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|2
|GoogleNet 16bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|2
|ResNet18 16bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|2
|MobileNet 16bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|2
|Tiny-Yolo 16bit 512KB跑通,性能分析与精度分析以及芯片实测|董启凡/杨文慧|一天|-1
|YoloV2 16bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|0
|MobileNet-SSD 16bit 512KB跑通,性能分析与精度分析以及芯片实测|沈静|一天|1
|AlexNet 8bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|1
|GoogleNet 8bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|1
|ResNet18 8bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|1
|MobileNet 8bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|1
|Tiny-Yolo 8bit 512KB跑通,性能分析与精度分析以及芯片实测|董启凡/杨文慧|一天|-1
|YoloV2 8bit 512KB跑通,性能分析与精度分析以及芯片实测|todo|一天|1
|MobileNet-SSD 8bit 512KB跑通,性能分析与精度分析以及芯片实测|沈静|一天|0
|性能达不到要求的时候,需要dump波形进一步查看瓶颈并优化|todo|二天|2

3.其他

| 任务描述 | 人员分配 | 截止日期 |  优先级(0-10)|
|--------|--------|--------|--------|
|ceva_cv移植的support|todo|时不时的会有|0
|OpenCV移植的support|董启凡|0.5天|0
|关于CEVA文档整理的support|董启凡|0.5天|0
|Sirius任意核运行cnn的framework|todo|两周|4
|Sirius使用任意大小的sram跑cnn的framework|todo|两周|4
|Sirius运行CNN的Demo|董启凡|1周|0
|ArCDNN接口封装,参考CDNN2.0,自定义层|todo|一周|4
|现有所有generator与cdnn分支的合并,并验证功能没有问题|todo|一周|1
|OpenPose网络的实现以及与现有框架的合并|todo|一周|3
|MTCNN网络的实现以及与现有框架的合并|todo|一周|3

#### 需要确定的问题
- 什么时候需要release给客户generator与cdnn,例如
    - 什么时候发布SDK1.0,SDK2.0...,每个版本的SDK需要支持的feature以及将会支持哪些feature
- release给客户的generator与cdnn需要必须实现哪些功能.例如
	- 需要支持的网络
        - AlexNet
        - GoogleNet
        - ResNet18
        - Yolo
        - Tiny-Yolo
        - MobileNet v1
        - MobileNet-SSD
        - OpenPose(7x7 issue)
        - MTCNN
    - 需要支持的Layer
    	- 出现在上述网络的layer组成的网络,绝大部分是可以支持
    	- 一旦网络的layer不在上述网络用到的layer中,肯定不支持
    	- 封装接口,使客户自行实现不支持的layer
	- 客户要跑的网络计算力有多大
	- 多核是否需要,以及如何支持

- generator与cdnn在dsp上需要达到什么样的性能,例如
	-  benchmark数据
	-  macc利用率数据
	-  评估客户跑的网络帧率

- 客户的网络完全没办法支持,需要动generator与CDNN,例如
 	- Shuffle-Net
 	- FaceNet

#### CDNN与Generator
- 现在的函数计算分支主要有以下几个分支:

    - 按照权重量化bit数分配:
        - 16bit
        - 8bit

    - 按照卷积stride大小分配
        - stride = 1
        - stride = 2
        - stride = 4

    - 按照tile划分方向分配
        - width&channel方向划分
        - channel方向划分

    - 按照卷积尺寸划分
        - 11x11
        - 7x7
        - 5x5
        - 3x3
        - 1x1
    
- 总计大约需要5x2x3x2 = 60种可能的组合,需要一是能够实现对应的函数,并测试功能没有问题,而是速度要达到一个最优,能够充分发挥DSP的硬件性能.需要迁移到faster版本上去.并且最终需要在512Kb ,以及何种选择是最优的计算方式.以及以上卷积的计算都是指的faster版本的计算.非faster版本的计算都已经实现,但是会导致芯片运行的性能很低.


- 8bit权重计算调优
现在8bit权重的计算仅能提供1.5倍的速度提升,与预估(1.8~1.9)差距较远,需要调优,或者分析出来不能进一步优化的可能性
   
- 需要首先在vs上实现软件仿真功能正确的版本,首先通过generator生成单张图像的golden data,用此单张图像测试vs软件仿真结果正确,再次需要在toolbox软件仿真正确.最后需要在ar9101的芯片上测试通过.

    - 熟悉vsspmac的指令,以及对应的卷积如何用该条指令实现.
    - 熟悉dma搬运.
    - 明白convLayer是如何实现的,能讲清楚.
    - 明白现在的函数分支选取的依据.
    - 能够独立的测试一个网络

- 按照Layer划分需要有这些工作要做:

	- 现有的conv1x1效率太低,是因为DMA搬运的方式有问题,需要更改memory存储方式
	- 受限于conv1x1的memory存储方式,ConcatLayer需要按照memcpy的方式更改,否则concat会出错
	- 复杂的concat与split连接的自动话的支持.可能需要大改,需要花较多时间
	- mobilenet-ssd的实现.MobieleNet性能评估以及优化,否则使用MobileNet没有必要
- Sirius工作

	- 多核的ceva运行cnn的框架实现,使用的核数不固定,需要动态的调整.
	- sram的合理的使用在cnn框架中,sram大小不固定.需要动态的调整.
	- Sirius的demo,需要soc组与软件组配合

- 封装接口并可以拿某一层的layer的结果
	- 参考现有的cdnn版本的api,能够将某一层的结果拿出来做后续处理
	- 可以添加自定义的layer

- 一个初步版本的generator与cdnn的release

    - 需要实现上述的各个卷积核计算以及layer.(其中11x11,7x7,5x5效率很低,benchmark会很差,两个核当一个核用)
    - 需要将现在所有的分支进行merge,并测试结果没有问题
    - 需要在merge之后的版本上测试所有的benchmark网络,保证结果正确与速度最优


#### 浮点与定点的精度分析
- tiny-yolo voc版本的精度分析以及问题解决
- 其他网络,alexnet,googlenet,resnet,mobilenet的精度分析并解决

#### OpenCV移植
- 协助出一个flow能够把OpenCV移植到ceva上

#### CEVA_CV移植
需要support去debug,并指导实习生把ceva_cv的函数扣取出来应用到具体的application并在硬件上跑起来