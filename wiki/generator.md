# Generator Todo List

## 1. Generator具体做什么？
* 首先要完成caffe framework支持的所有的layer
* 那必然也要完成caffe支持的所有layer的dsp端对应的优化实现
* 最终要的是什么？随便拿一个caffe支持的网络，Generator一下，就可以在CEVA端跑起来。巨大的工作量，CDNN2.0到什么程度？
而具体的工作有以下几类
* 量化：参考Ristretto,可以量化,有保留精度与溢出的一个平衡。保留的精度越高，溢出的可能性就越大。
	* 另外需要确定，是否要做retraining
	* 16bit量化，是否要做8bit
	* 如何确定integer length, frational length（input data, output data, convolution layer, lrn layer ...）
* 重排序，针对于每种不同的kernel的尺寸（width height channel number）,重排的策略不同

## 2. 不同layer的generator要完成的工作

### 2.1 卷积的Generator

#### 2.1.1 如何评价卷积的计算是否够好
在具体实现卷积的计算的时候，如何判断其实现已经是最优？
一个ceva core每个cycles可以计算64macc。只要将其用满，并没有额外的冗余计算，那么优化就是最优。有以下两点要考虑：
* 首先是kernel的排列顺序引起的计算量的效率的损失，例如3x3的卷积效率是9/12.不可避免。是否有办法进一步优化？
* coding过程中，汇编代码中，block repeat语句，是否每条指令都有VPU0与VPU1的并行操作？例如一个block总共issue4条指令，那是否有4条` VPU0.vsspmac||VPU1.vsspmac||xxxxx `的操作
	如果以上都满足，那么该代码以及对应的权重排列顺序就是最优的。   
 
#### 2.1.2 不同的卷积核，需要完成的事项    

##### 2.1.2.1 Kennel级别的计算
* 11x11的卷积，能运行，不多见，现有实现效率低，是否改进
* 7x7没有实现对应的代码。
* 5x5的卷积，其kernel的计算已经证明是不行的，需要重新实现。基本确定如何写，不是一个很大的问题。
* 3x3似乎感觉其实现已经是最优
* 1x1现在并没有利用好64macc/cycles的资源，需要generator与dsp实现均进行相应的改动
* FC层的计算与1x1的计算一致，问题也一致，需要进一步优化，fc层计算的时候会压缩数据，此处是否要改动？具体压缩之后的带宽多少？

##### 2.1.2.2 权重数据的排列以及计算方向
* 如何判断计算的方向？channel方向还是width和height方向。现在来看channal大于96 ，此时一般width与height都比较小，应该选择channel方向计算了。尤其是对于DTCM小的情况，避免多次enqueue的操作。
* 权重数据的排列，原先的CDNN1.0排列是有问题的，会导致多次enqueueu的操作，占用cpu时间。需要改变成另一种排列顺序，不是很麻烦。

##### 2.1.2.3 卷积计算在DSP端的实现
* 针对于不同的卷积核与channel，确定DTCM到底多少用来分配inputdata，output data,以及weights。ping-pong buffer。
* 根据卷积的channel，width， height。 计算方向的确定。实际上在generator端就要确定，此处需要与generator端保持一致

### 2.2 caffe一些特殊层的Generator
这些层，并不一定需要在generator端有具体的计算，应该是在dsp端的具体实现
* slice：在某一个维度，按照给定的下标，blob拆分成几块。比如要拆分channel，总数50，下标为10,20,30,40，那就是分成5份，每份10个channel，输出5个layer。
* concat：在某个维度，将输入的layer组合起来，是slice的逆过程。
* split：将blob复制几份，分别给不同的layer，这些上层layer共享这个blob。
* tile：将blob的某个维度，扩大n倍。比如原来是1234，扩大两倍变成11223344。
* reduction：将某个维度缩减至1维，方法可以是sum、mean、asum、sumsq。
* reshape：这个很简单，就是matlab里的reshape。
* eltwise：将几个同样大小的layer，合并为1个，合并方法可以是相加、相乘、取最大。
* flatten：将中间某几维合并，其实可以用reshape代替。
* deconvolution，反卷积

### 2.3 caffe一些常见层的进一步补充
#### 2.3.1 ActivityLayer
现在有RELU,tanh,Sigmoid,Leaky.并且计算是和卷积的计算合并。如果在dsp端实现，if 判断吗？
> 似乎在caffe里面只有Relu系列（ReLU, Leaky-ReLU）, Sigmod, Tanh, Absolute Value, Power,BNLL
    reference:[caffe github](https://github.com/BVLC/caffe/blob/80f44100e19fd371ff55beb3ec2ad5919fb6ac43/docs/tutorial/layers.md)

#### 2.3.2 PoolLayer
* Max 
* Average
均有dsp端的具体实现，需要确定下Stride 与Size可以支持哪些。generator并不需要做啥工作

#### 2.3.3 NormLayer
* BatchNorm (计算与ConvLayer，ScaleLayer，Bias的计算进行了合并。是否if判断选择)
* LRN(支持。查表计算)

#### 2.3.4 ProbLayer
* Softmax   
需要注意的是，不同的网络结构，softmax计算的layer并不一定一样，alexnet很简单，1000个数计算softmax。yolo最后有5个channel，class,width,height,x,y。分别计算softmax，并且计算的具体方式不太一样，本质还是softmax。
Softmax计算的时候，Alexnet版本是查表进行的计算，在Tiny-yolo版本中，寻找了一种e^x计算的快速计算方式，但是精度较差。
现在有一种e^x计算的快速方式，计算速度较快，并且精度评测过，比较高。以后可能优化该计算方法，或者沿用查表的计算方式。

### 3. Memory 分配
在128KB的版本，现在是没有分4个block的！！并且其是自己写的malloc方式，在4个block分别malloc。此处感觉可能得进一步优化或者重写下。
不同的kernel尺寸(width height channel number),如何划分DTCM使得其完全被使用。现在的程序，有的层的memory划分，导致DTCM并没有完全利用。

### 4. SRAM如何利用
> 是否ping-pong buffer，如果是，则每次从ddr搬运到sram的数据较少，会多次访问ddr，但是应该能隐藏住dma搬运时间，不用ping-pong buffer，可以一次搬运较多数据，减少对ddr的访问，但是每次ceva core需要等数据搬运完成，core会wait住

* EXT_DMA 将连续地址的weights 搬运到SRAM，由于kernel尺寸变化，每次搬运到sram的kernel数目不定，但是应当是16的整数倍，每个core同时计算4个kernel，总计4个core
* 每个core同时计算4个kernel，每个core访问sram对应的地址，将4个kernel的weights搬运到DTCM（可能放不下，因为channel太大，多次搬运）
* 每个core都计算自己的4个kernel，产生4个channel的output。
* 通过DMA,将每个core独自产生的output，搬运到sram，假设sram放得下，不出ddr？但是会导致sram有效的空间被output占据一部分，用来倒腾weights的空间就比较有限，还要ping-pong buffer，那么每一笔从ddr搬运到sram的数据将会比较小,或者DTCM产生的output先放在sram，再从sram搬运到ddr，或者DTCM产生的output直接搬运到ddr，最终将会合并为16个channel的输出（单核将会有4个channel的输出）。
* 这一个layer产生的output将会作为下一个layer的输入，原则是不出sram，乃至不出DTCM，放不下的时候如何权衡？
* 这种多核运行cnn的方式，搬运的数据会比较连续，数据可以连续的搬运到sram来给4个core使用，而不用4个core再去访问ddr。但是必须是16个kernel放得下
* 相对于pipeline的多核调度方式（见5），该方式取weights数据，取的数据一般连续

> 16个卷积核目前见到的比较大的： 3(width)x3(height)x1024(channel)x2(short)x16(number) = 294912
> 实际上3x3会重排序的时候补零变成12， 294912/9*12 = 393216
> 如果是ping-pong buffer，393216*2 = 768432

与直接从DDR搬运数据到DTCM相比较：
* DTCM 128KB，将会划分为ping-pong的input，output，weights 以及bias与Stack section都需要占据空间。
* weights 可能占据的空间大约为40-50KB,每笔搬运可能也就是20 -25KB.
* 假设搬运2MB的权重数据，需要访问ddr 100次。
* 可以把2MB的数据直接从ddr搬运到sram。减少了dma的启动时间，带宽的占用也会高。
* core0 再去访问sram 100次，完成这些权重的计算。

### 5. 多核如何跑CDNN
* 一个layer的多个kernel均分到四个core上运行（如何减少DDR访问，SRAM放的都是共享数据，如何ping-pong）
* Pipeline(数据如何共享？)
	* core0处理frame0的layer4
	* core1处理frame1的layer3
	* core2处理frame2的layer2
	* core3处理frame3的layer1

### 6. 如何调度CDNN程序
* 裸版
* ARM直接调用

### 7. 需要跑的网络
* Classification： `Alexnet` ,GoogleNet, VGG-NET,NIN, Res-NET， Inception ，Xception 
* Detection: `Tiny-Yolo` , Yolo, SSD, Mask-RCNN, Faster-RCNN
* Segmentation: FCN, Mask-RCNN, SegNet
* Stereo: some use cnn to get depth information
* Compress: MobileNet, 
* Face: detection,[Alignment](https://github.com/qfdong/ncnn-vs2013), Recognition.
* Image Understanding(The network can generate a description based on a given image)
* Speech recognition?

### 8.待划分的任务

#### 8.1 Layer level
* ConvLayer:
	* Generator端
		* [x] 11x11卷积的weights重新排序(之前的排序不是最优，会有多次enqueue操作，然而channel=3，此处可做可不做，影响不大)
		* [x] 7x7  卷积的weights重新排序(之前没有7x7的卷积generate)
		* [x] 5x5  卷积的weights重新排序(之前的卷积排序方式，macc浪费严重，更新为新的pattern方式，需要重新排列权重)
		* [x] 3x3  确定是否有优化的空间
		* [x] 1x1  之前的优化效率较低，需要进一步优化，需要确定如何优化，进一步确定如何重排权重
		* [x] FC   之前的优化效率较低
		* [x] 确定channel方向计算或者width&height方向计算的策略，什么时候选择channel方向，什么时候选择width&height计算，根据计算方向的不同，会有不同的generator策略
		* [ ] 。。。
	* DSP端
		* [x] 11x11卷积由于改变weights，需要在dsp端对应的实现相应的计算
		* [x] 7x7  卷积的对应优化实现
		* [x] 5x5  卷积的对应优化实现
		* [x] 1x1  卷积的对应优化实现
		* [x] FC   的对应优化实现，零值元素的squeeze。搞清楚具体计算方式，并推广到是否其他层也可以做类似的操作。什么时候选择squeeze？
		* [x] 与Generator端实行同样的策略来决定计算的方向
* ActivityLayer
	* Generator端
		* [x] Relu没有参数，Leaky有一个参数以及其他激活函数
		* [x] 主流的激活函数的generator端的实现，将激活函数的对应参数保存	
	* DSP端
		* [x] Relu的计算和ConvLayer合并，Leaky的计算和ConvLayer的计算合并
		* [x] 对应激活函数的dsp端实现，应该必然和Convlayer的计算合并，应该加if判断选择哪个激活函数
	
	* Activation Function (in-place computation)
		* [x] ReLU : max(x, 0)
		* [x] Leaky-ReLU :max(x,0) + α * min(x,0); (equal to PReLU)
		* [x] Sigmod :![image](/uploads/b3e89d809a38059063ccecfe740dcd25/image.png)
		* [x] TanH :![image](/uploads/31f7934c99a28d2dd7c07a22057a9feb/image.png)
		* [ ] ELU  :![image](/uploads/cca3f35571613aa91e7c8155ce4ce124/image.png)
		* [ ] Absolute Value: abs(x)
		* [ ] Power: (shift + scale * x) ^ power
		* [ ] BNLL : log(1 + exp(x))
* NormLayer
	* Generator端
		* [x] LRN layer的参数保存，Batchnorm的layer保存
		* [x] 主流的归一化函数的generator端的实现，将对应参数保存	
	* DSP端
		* [x] Bacthnorm的计算和ConvLayer合并，并且现在是和Bias计算，Scale计算，完全合并
		* [x] LRN的计算没有和ConvLayer合并，是通过查表计算
		* [x] 对应归一化函数的dsp端实现，应针对不同的归一化函数，选择是否合并
	* Normalization Function
		* [x] LRN: ![image](/uploads/d584a2d21e30f80306047c6bada1c1e3/image.png)
		* [x] BatchNorm: ![image](/uploads/738bbf6495ec1dd618e271c8a9d4e794/image.png)
* PoolLayer
	* Generator端
		* [x] PoolLayer的参数stride, size保存
	* DSP端
		* [x] PoolLayer不同组合的stride与size的完全实现
	* Pool Function
		* [x] Max Pooling
		* [x] Average Pooling
* RegionLayer
	* Generator端
		* [x] RegionLayer的参数保存，更加通用
	* DSP端
		* [x] RegionLayer的计算更加通用
* ProbLayer
	* Generator端
		* [x] 没有参数保存
	* DSP端
		* [x] SoftmaxLayer的计算更加通用,精度计算现在有查表，速度快但是精度低的快速计算方法，需要换成精度高的快速计算或者查表，但是要够通用
	* Prob Function
		* [x] Softmax
		* [ ] Sum-of-Squares/ Euclidean
		* [ ] Hinge/Margin
		* [ ] Sigmoid Cross-Entropy
		* [ ] ...
* 其他特殊的CaffeLayer （Deconvolution, Concatenation, Upsample, Argmax）
	* Generator端
		* [ ] 似乎并没有额外的参数保存
	* DSP端
		* [ ] AbsValLayer 的对应优化实现
		* [ ] `ArgMaxLayer` 的对应优化实现
		* [x] `ConcatenationLayer` 的对应优化实现
		* [ ] CropLayer   的对应优化实现
		* [ ] DeConvLayer 的对应优化实现
		* [x] `ElementWiseLayer`的对应优化实现
		* [ ] ExpLayer    的对应优化实现
		* [ ] `FlattenLayer`的对应优化实现
		* [ ] ReductionLayer的对应优化实现
		* [ ] ReshapeLayer的对应优化实现
		* [ ] `SliceLayer`  的对应优化实现
		* [x] `SplitLayer`  的对应优化实现
		* [ ] ThresholdLayer的对应优化实现
		* [ ] TileLayer   的对应优化实现
		* [ ] [Reference：](http://caffe.berkeleyvision.org/doxygen/annotated.html)
* 以上layer，尤其是ConvLayer,以及framework上的东西，都会要求进一步的速度提升
* caffe所有的[layer](https://github.com/BVLC/caffe/tree/master/src/caffe/layers),[layers.md](https://github.com/BVLC/caffe/blob/80f44100e19fd371ff55beb3ec2ad5919fb6ac43/docs/tutorial/layers.md)
![image](/uploads/823367501d0a902ab7824da359cba225/image.png)

#### 8.2 Network level
* 线性连接，应该没问题
* Layer 连接 1->n 的实现
* Layer 链接 n->1 的实现
* Multiple layers per level
* Multiple input Multiple output

#### 8.3 Framework level
* 根据不同kernel size，如何划分DTCM使其利用率最高。（ping-pong buffer input output weights） channel方向计算与width&height方向计算
* DTCM malloc 方法，一是重写下，效率更高，而是现有版本没有分4个block。
* Generator 面向对象编程，class如何定义，生成文件的对应格式要求（与cdnn2.0兼容）
* CDNN的framework需要能分析一个网络，并给出profile信息（带宽，计算量，网络参数，Memory分配，对标CDNN2.0）
* BandWidth Reduction
* Single layer forward processing
* NoDMA support

#### 8.4 Algorithm Level
* Embedded Algorithm
	* 剪枝
	* 模型压缩的方法（SqueezeNet, MobileNet, ShuffleNet ...）
	* CDNN2.0反向
	* 达到CDNN2.0的速度,完整版yolo多核跑起来（benchmark）
	* quantization
		* 量化的精度如何确定，既能保持高精度，又不会溢出，不会是很大的工作量
		* 8-bit 如何量化
* CNN Algorithm 
	* 各种网络的形式收集
	* 算法级别的优化，一个具体的应用，如何训练这个网络，如何评估，准确率高的同时macc少
	* 如何训练一个较优网络，网络尽量简单，效果好

#### 8.5 公司芯片出货支持
* 会有一些应用，需要有人来优化
* 针对于具体的需求，可能算法一直到优化都需要人来做
* 项目可能打断计划，会分一部分出去（有公司有具体的应用需求，或者原来的岗位有需要人再回去）

#### 8.6 优先级！！！


### 9. 计划表
![粘贴图片](/uploads/015aeecf922e15f051c60b72b0433920/粘贴图片.png)

### 10.Kernel level optimization
#### 3x3 kernel optimization

![image](/uploads/cbec6b5e5fa5f835d69b01f62efc8914/image.png)

#### 1x1 kernel optimization

![image](/uploads/734d3d9a7954ac593c3777a6b7b448a3/image.png)
