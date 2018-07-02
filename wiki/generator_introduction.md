# Generator介绍

## 1. Generator端
### 1.1 Generator Input Files:
- *.prototxt:  Caffe进行网络的训练，会需要一个该文件，定义网络的结构

```python
....
layer {
  name: "conv1"
  type: "Convolution"
  bottom: "data"
  top: "conv1"
  param {
    lr_mult: 1
    decay_mult: 1
  }
  param {
    lr_mult: 2
    decay_mult: 0
  }
  convolution_param {
    num_output: 96
    kernel_size: 11
    stride: 4
  }
}
...
```

- *.caffemodel： 训练之后会产生该文件，保存了网络的权重
- *.binaryptoto： 对于有的网络训练，会先对数据集做一个平均，得到该均值文件
- *.txt: 该文件定义了分类的名称。

```python
tench, Tinca tinca
goldfish, Carassius auratus
great white shark, white shark, man-eater, man-eating shark, Carcharodon carcharias
tiger shark, Galeocerdo cuvieri
hammerhead, hammerhead shark
electric ray, crampfish, numbfish, torpedo
stingray
cock
hen
...
```

### 1.2 Generator Output Files:
- *.qcnet: 该文件保存了网络的结构参数，同时会保存Generator产生的额外信息用来指导DSP端CDNN的运行，具体格式详见另外说明
- *.qcdata: 该文件保存了三个部分，网络输出的label,数据集的meandata以及量化重排序的weights。

### 1.3 Generator的做了什么

#### 1.3.1 qcnet参数的计算与保存
针对于不同的layer，保存的数据与格式不同
##### 0.Network顺序
|Parameter   | Number | DataType |Description|
|------------|--------|----------|-----------|
| ByteCount |1       |uint      | The qcnet file size|
| NetworkNameSize |1       |uint      | Network name size|
| NetworkName |NetworkNameSize      |uchar      | Netwoek name|
| LayerNumber |1       |uint      | Total layer number, excluding dropout and ReLU|
| WindowSize |1       |uint      | Window size,don't know the meaning, no used|
| QuantEnable |1       |uchar      | Quantization flags|
| NetworkInDim |4       |uint      | Network input dimension,NCWH|
| NetworkOutDim |4       |uint      |Network output dimension,1,1,1,1|
| LabelNameLength |122       |uchar      | The size of each label name,should taken the longest label as the length|
| LabelNamesSize |1       |uint      | LabelNamesLength* Label number(1000 in Alexnet)|
| LabelDim |4       |uint      | Label dimension(number,channel,1,1)|
| DataOrder |1       |uint      | Label data order|
| DataType |1       |uint      | Label data type: char, short, int|
| LabelNamesSize |1       |uint      | LabelNamesLength* Label number(1000 in Alexnet)|

##### 1.InputLayer顺序:
|Parameter   | Number | DataType |Description|
|------------|--------|----------|-----------|
| u32LayerID |1       |uint      | the i-th layer
| u32LayerType |1       |uint      | ConvLayer or other layer
| u32PreviousLayerType |1       |uint      | previous layer is ConvLayer or other type
| u32LayerNameSize |1       |uint      | sizeof(LayerName)
| u32LayerName |1       |uint      |a string about name of the layer
| bEnableQunt |1       |bool      | quantization is enabled ot using float
| u8TotalBits |1       |uchar      |  total bits: 8, 16 or 32
| u8FractionBits |1       |uchar      | frational bits of weights
| bIsMeanChanneled |1       |bool      | if there is a mean data of whole dataset
| u32WindowInputSize |1       |uint      |  Input windows size
| u8InputMode |1       |char      | single image or sliding ROI
| bDoFlip |1       |bool      |  if flip the input image
| u8InputDataType |1       |char      |  input image is in 16-bit or 8-bit
| u32DataMeanSize |1       |uint      |  Mean data size
| u32Dim |4       |uint      |  Mean data DImensions
| u32DataMeanOrder |1      |uint      |  NCHW...
| u32DataMeanType |1       |uint      |  Mean data type : 16-bit or 8-bit
| u32MeanFractionBits |1      |uint      |  Mean data frafctional length
##### 2.ConvLayer顺序:
|Parameter   | Number | DataType |Description|
|------------|--------|----------|-----------|
| u32LayerID |1       |uint      | the i-th layer
| u32LayerType |1       |uint      | ConvLayer or other layer
| u32PreviousLayerType |1       |uint      | previous layer is ConvLayer or other type
| u32LayerNameSize |1       |uint      | sizeof(LayerName)
| u32LayerName |1       |uint      |a string about name of the layer
| bEnableQunt |1       |bool      | quantization is enabled ot using float
| u8TotalBits |1       |uchar      |  total bits: 8, 16 or 32
| u8FractionBits |1       |uchar      | frational bits of weights
| u32Group |1       |uint      | Convlayer if is computed in groups
| u32NumOutput |1       |uint      |  number of output maps
| u32KernelSize[0] |1       |uint      | weights kernel size: width
| u32KernelSize[1] |1       |uint      | weights kernel size: height
| u32Pad |1       |uint      | pad size
| u32Stride |1       |uint      | stride size
| bClipResultMode |1       |bool      |  if clip result
| u32WeightSize |1       |uint | total weights size:number * channel * kernelRndsize*sizeof(short)
| u32WeightDim |4        |uint      |  weight dimension: number, channel, width, height
| u32WeightsOrder |1       |uint      | weight order: NCHW,...
| u32WeightsDataType |1       |uint      | weight data type: short or char
| u32WeightFractionBits | 1| uint | Fractional length used in quantization process
| u32BiasSize |1       |uint      |   biasRndNumber*sizeof(int)
| u32BiasDim |4       |uint      | number,1,1,1 or 2 (for different weights kernel size)
| u32BiasOrder |1       |uint      |  order of bias NCHW...
| u32BiasDataType |1       |uint      | int
| u32BiasFractionBits |1       |uint      | fractional length of bias
##### 3.FullConnectedLayer顺序：
|Parameter   | Number | DataType |Description|
|------------|--------|----------|-----------|
| u32LayerID |1       |uint      | the i-th layer
| u32LayerType |1       |uint      | ConvLayer or other layer
| u32PreviousLayerType |1       |uint      | previous layer is ConvLayer or other type
| u32LayerNameSize |1       |uint      | sizeof(LayerName)
| u32LayerName |1       |uint      |a string about name of the layer
| bEnableQunt |1       |bool      | quantization is enabled ot using float
| u8TotalBits |1       |uchar      |  total bits: 8, 16 or 32
| u8FractionBits |1       |uchar      | frational bits of weights
| bBWReductionPossible |1       |uint      | Bandwidth reduction enable flag
| u32NumOutput |1       |uint      |  number of output maps
| u32WeightSize |1       |uint      | total weights size:number * channel *sizeof(char)
| u32WeightDim |4        |uint      |  weight dimension: number, channel, width, height
| u32WeightsOrder |1       |uint      | weight order: NCHW,...
| u32WeightsDataType |1       |uint      | weight data type: short or char
| u32WeightFractionBits |1       |uint      | weight data type: short or char
| u32BiasSize |1       |uint      |   biasRndNumber*sizeof(int)
| u32BiasDim |4       |uint      | number,1,1,1 or 2 (for different weights kernel size)
| u32BiasOrder |1       |uint      |  order of bias NCHW...
| u32BiasDataType |1       |uint      | int
| u32BiasFractionBits |1       |uint      | fractional length of bias
##### 4.LRNLayer顺序：
|Parameter   | Number | DataType |Description|
|------------|--------|----------|-----------|
| u32LayerID |1       |uint      | the i-th layer
| u32LayerType |1       |uint      | ConvLayer or other layer
| u32PreviousLayerType |1       |uint      | previous layer is ConvLayer or other type
| u32LayerNameSize |1       |uint      | sizeof(LayerName)
| u32LayerName |1       |uint      |a string about name of the layer
| bEnableQunt |1       |bool      | quantization is enabled ot using float
| u8TotalBits |1       |uchar      |  total bits: 8, 16 or 32
| u8FractionBits |1       |uchar      | frational bits of weights
| u32LocalSize |1       |uint      | Parameters of LRN: local size =5
| f32alpha |1       |float      |  nParameters of LRN: 10^-4
| f32beta |1       |float      |  nParameters of LRN: 0.75
| f32k |1        |float      |   nParameters of LRN: 1
| u16PowTableSize |1       |uint      |The pow LUT size：64
| u16ShiftTableSize |1       |uint      | The shift LUT size：64
| u16PowSlopQ |1       |uint      | quantization fratctional length： 22
| u16PowBiasQ |1       |uint      | quantization fratctional length： 18
##### 5.PoolLayer顺序：
|Parameter   | Number | DataType |Description|
|------------|--------|----------|-----------|
| u32LayerID |1       |uint      | the i-th layer
| u32LayerType |1       |uint      | ConvLayer or other layer
| u32PreviousLayerType |1       |uint      | previous layer is ConvLayer or other type
| u32LayerNameSize |1       |uint      | sizeof(LayerName)
| u32LayerName |1       |uint      |a string about name of the layer
| bEnableQunt |1       |bool      | quantization is enabled ot using float
| u8TotalBits |1       |uchar      |  total bits: 8, 16 or 32
| u8FractionBits |1       |uchar      | frational bits of weights
| u8PoolType |1       |char      | MaxPooling:0  AveragePooling:1
| u32KernelSize |1       |uint      |  Pooling kernel size
| u32Stride |1       |uint      |  Pooling stride
| u32Pad |1        |uint      |   Pooling pad size
##### 6.ReluLayer顺序：
|Parameter   | Number | DataType |Description|
|------------|--------|----------|-----------|
| u32LayerID |1       |uint      | the i-th layer
| u32LayerType |1       |uint      | ConvLayer or other layer
| u32PreviousLayerType |1       |uint      | previous layer is ConvLayer or other type
| u32LayerNameSize |1       |uint      | sizeof(LayerName)
| u32LayerName |1       |uint      |a string about name of the layer
| bEnableQunt |1       |bool      | quantization is enabled ot using float
| u8TotalBits |1       |uchar      |  total bits: 8, 16 or 32
| u8FractionBits |1       |uchar      | frational bits of weights
| u32ActivationMode |1       |uint      | ReLU:0, Sigmod:1, Tanh:2
| u32ActivationTableSize |1       |uint      |  The LUT table size
##### 7.SoftmaxLayer顺序：
|Parameter   | Number | DataType |Description|
|------------|--------|----------|-----------|
| u32LayerID |1       |uint      | the i-th layer
| u32LayerType |1       |uint      | ConvLayer or other layer
| u32PreviousLayerType |1       |uint      | previous layer is ConvLayer or other type
| u32LayerNameSize |1       |uint      | sizeof(LayerName)
| u32LayerName |1       |uint      |a string about name of the layer
| bEnableQunt |1       |bool      | quantization is enabled ot using float
| u8TotalBits |1       |uchar      |  total bits: 8, 16 or 32
| u8FractionBits |1       |uchar      | frational bits of weights
##### 8.ScaleLayer顺序：
Nothing net parameters need to save, only the bias data is saved in *.qcdata file
##### 9.BatchNormLayer
Nothing, because the computation in this layer is fused with ScaleLayer and parameters in this layer will be processed in ScaleLayer
##### 10.DropOutLayer
Nothing to be done both in Generator and DSP CDNN1.0 framework

#### 1.3.2 qcdata参数的计算与保存

##### 1.参数量化方法
- 卷积权重（weights）的量化
    - Weights fractional length
        - 计算该层layer的input, output, weights的最大值MaxVal.
        - 计算对应的integer_length：` il= ceil(log2(MaxVal)+1)`
        - weight: ` fl_params = bw(8 or 16) - il_params`
        - input : ` fl_in = bw(16)  - il_in`
        - output: ` fl_out = bw(16) - il_out`
    - weight_quantization
        - `weight_quant[i] = weight_float[i] * (1 << fl_params) + 0.5`
- 卷积偏置(bias)的量化
    - Bias fractional length
        - `fl_params_bias = fl_in + fl_params`
    - Bias general quantization:
        - `bias_quant[2\*i] = bias_float[i] *(1<<fl_params_bias) + 0.5`
        - `bias_quant[2\*i+1] = bias_quant[2\*i]`
    - Bias special quantization:
        - `bias_quant[i] = bias_float[i] *(1<<fl_params_bias) + 0.5`

##### 2.参数重排序方法
卷积的权重有4个维度： number, channel, width, height，在进行卷积的计算的时候，是4个卷积核一起计算,4个卷积核的权重要保证内存位置的连续，这样可以通过DMA一笔搬运到片上的DTCM。减少DMA搬运的次数。在权重重排序的时候，有以下两个选择：
- number direction first

```python
for c in range(0,channel):
    for num in range(0,number,4):
        for pixel in range(0, width*height):
            func_reorder()
```

- channel direction first

```python
for num in range(0,number,4):
    for c in range(0,channel):
        for pixel in range(0, width*height):
            func_reorder()
```

由于每次都是4个kernel的并行计算，也只需要4个kernel的权重搬运到DTCM,因此generator需要选择channel direction first的排序。如果是number direction first的排序方式，4个kernel的权重，在内存中不连续，需要多次enqueue的操作，才能将权重数据搬运到片内。增加了额外的cpu负担，并且由于每次搬运的数据很少，降低了DMA搬运的效率。

##### 3.不同layer之间的合并计算
层合并我现在的理解是有两种合并的策略，一种是数据的合并(In-place),在上一层计算的结果的基础上，下一层的计算结果覆盖掉上一层的计算结果，节省了数据搬运与搬出的开销以及内存的占用。例如ReLU与Conv计算的合并,卷积计算的结果在DTCM先进行ReLU的操作，再把计算结果搬运到片外。一种是计算的合并，有些计算，可以对计算的式子进行化简，并将化简之后的式子的参数在Generator端进行保存，从而在计算的层面上进行合并，原先可能需要倒数、开方的计算，现在仅额外需要一次乘的运算。例如Batchnorm计算与Conv的计算。

###### 3.1 数据的合并

- ReLULayer/pReLULayer & ConvLayer的融合
原位操作,仅需额外多一条max的vector指令。

```math 
y = max(Convolution(x),0) 
```

###### 3.2 计算的合并

###### 3.2.1 没有BatchnormLayer,仅卷积层的计算

```math
y=Convolution(x)+bias
```

###### 3.2.2 ScaleLayer & BatchNormLayer & ConvLayer合并

- caffe版本的计算

```math 
y=\frac{bias+(Convolution(x)-mean)}{\sqrt{vairance + eps}}*{scale} 
```

```math 
eps = 0.000001f 
```

- fusion版本的计算

```math
bias' = \frac{{bias*\sqrt{variance+eps}} - mean* scale}{scale} 
```

```math
scale' = \frac{scale}{\sqrt{variance+eps}} 
```

```math 
y = (bias' + (Convolution(x))*scale' 
```

```math 
eps = 0.000001f 
```

计算的形式都是bias+ Convolution(x)的形式,仅需额外有一次乘法的运算。新的bias与scale将会在Generator端进行重新计算并进行参数的保存。mean=0,scale=1,variance=1时等价于原来的计算。
