# 2026-11-26 Davinci 芯片架构知识源材料

来源 1（PPTX）: D:\O1培训材料\ForA5Skill\Davinci基本架构讲解.pptx（31 页，文本+备注全量提取，见下文）
来源 2（WIKI 页面）: 《芯片架构》 https://wiki.huawei.com/domains/195528/wiki/415892/WIKI2026090712737976
  - 位置: 集合通信知识库 / HCCL / 通信模式详解 / 芯片架构；创建 2026-09-07 蔡鑫 00664093
  - 正文要点: DDie = David Die = 计算 Die；UDie = Union Die = IO Die；STARS = System Task and Resource Scheduler（HCCL 称 TS，如 CPU_TS、AICPU_TS），负责任务/资源调度；资源分两类——计算资源（AIC、AIV、AICPU）与数据搬运资源（SDMA、PCIEDMA、UBDMA、CCU）
  - 参考链接: https://w3.huawei.com/ipd/hisupport/big/siteHisi/page/chipData.html
  - 全页截图: raw/docs/davinci-chip-arch-wiki-fullpage.png（页面为图主导，5 张架构图：DavidV100 芯片架构、DavidV120 芯片架构、David Die 架构示意、Davinci AI Core 架构示意、Union Die 架构示意）

===== PPTX 全量文本提取 =====
===== Slide 1 =====
Davinci基本架构讲解
--
===== Slide 2 =====
华为，全栈式AI在路上。。。
--
[NOTES]  这是2018年HC大会小徐总主题演讲中的一张胶片（W3上可以下载）， 小徐总在HC大会上宣布了华为的全栈式AI解决方案；华为将构建起从芯片到上层业务软件、从IoT物联网、消费终端到云计算这样完整的解决方案；而这一切的基础，就是我们的昇腾系列芯片；
===== Slide 3 =====
[NOTES] 小徐总在HC大会上发布了昇腾310和昇腾910两款芯片，分别对应于平安城市等边缘场景和云场景，未来我们还会有更多的芯片来覆盖更多的应用场景。而华为所有的AI芯片， 都将基于一个统一的架构来构建， 这就是我们这节课要讲的Davinci架构。
===== Slide 4 =====
      关于本课程
--
本课程是基于：
前面一节课：《并行编程思想》　
 计算机基本架构，包括冯诺依曼体系结构、CPU、存储系统等
 并行编程，包括并行计算基础、SIMD、DSA等基本介绍
 神经网络和深度学习的基础概念，包括卷积、全连接、Batchnorm等基本计算过程
对于计算机体系结构的扩展学习
《计算机体系结构-量化研究方法》(第六版)
《计算机组成与体系结构》等
对于深度学习的扩展学习
 深度学习大讲堂
 网上更多学习资源。。。





--
[NOTES] 深度学习大讲堂 
https://study.163.com/provider/400000000374020/index.htm
前面一节课：《并行编程思想》　
 计算机基本架构，包括冯诺依曼体系结构、CPU、存储系统等
 并行编程，包括并行计算基础、SIMD、DSA等基本介绍
 神经网络和深度学习的基础概念，包括卷积、全连接、Batchnorm等基本计算过程

===== Slide 5 =====
      关于本课程
--
本课程是基于：
对于计算机体系结构等基础原理有一定了解
对于深度学习基本概念和原理有一定的了解
前面一节课：《并行编程思想》　
 计算机基本架构， 并行编程，深度学习的基础概念等有一个详细的介绍

对于计算机体系结构的扩展学习
《计算机体系结构-量化研究方法》(第六版)
《计算机组成与体系结构》等
对于深度学习的扩展学习
 深度学习大讲堂
 网上更多学习资源。。。
 


--
[NOTES] 深度学习大讲堂 
https://study.163.com/provider/400000000374020/index.htm
神经网络入门、深度学习入门：
https://zhuanlan.zhihu.com/p/22464594
https://www.zybuluo.com/hanbingtao/note/433855
卷积直观图：
https://github.com/vdumoulin/conv_arithmetic
把卷积转成矩阵乘法：
https://blog.csdn.net/zhaishengfu/article/details/51699337
https://blog.csdn.net/anan1205/article/details/12313593
一个简单的卷积网络：
https://blog.csdn.net/u010540396/article/details/52895074
Caffe源码解读系列：
https://blog.csdn.net/langb2014/article/details/51558515

前面一节课内容简介：《并行编程思想》　
 计算机基本架构，包括冯诺依曼体系结构、CPU、存储系统等
 并行编程，包括并行计算基础、SIMD、DSA等基本介绍
 神经网络和深度学习的基础概念，包括卷积、全连接、Batchnorm等基本计算过程

===== Slide 6 =====
      培训目标
--
学完本课程后，您应该能：
对Davinci的基本架构有清晰的了解
设计理念是什么
都有哪些基本部件、各完成什么功能
基本的数据通路是怎样的
不同部件之间的同步机制是什么
建立起后续指令集、CCE-C程序与硬件的基本对应关系
--
===== Slide 7 =====
      目录
--
Davinci架构设计考虑 
1.1 深度学习踟蹰不前的几十年
1.2 从一个矩阵乘说起
1.3 Davinci的架构考虑
DavinciCore基本结构.Part1 – 计算模块
DavinciCore基本结构.Part2 – 存储和控制模块
DavinciCore基本数据通路
DavinciCore的并行和同步机制
总结
--
===== Slide 8 =====
深度学习踟蹰不前的几十年
--
本图来自于“深度学习大讲堂”微信公众号
--
Yann LeCun
--
Geoffrey Hinton
--
为什么深度学习在基础理论早就准备好的情况下，踟蹰不前了几十年，直到2012年之后才迎来一波爆发式的迅猛发展？
--
===== Slide 9 =====
===== Slide 10 =====
从一个矩阵乘说起
--
算力密度高
--
灵活
--
从计算量角度，99%以上计算都是矩阵乘
--
CNN经典模型的内存，计算量和参数数量对比 |  |  | 
　 | AlexNet | VGG16 | Inception-v3
模型内存(MB) | ＞200 | ＞500 | 90-100
参数（百万） | 60 | 138 | 23.2
计算量（百万） | 720 | 15300 | 5000 
===== Slide 11 =====
Davinci的架构设计考虑
--
 通过Cube 来提供矩阵乘的核心算力(卷积、全连接)
 通过Vector 计算单元来覆盖剩下的大多数向量运算操作(Pooling，Relu，Batchnorm，Softmax，RPN等 )
 通过一个Scalar 计算单元（小CPU）来完成控制和基础的标量运算（更复杂的标量运算通过集成专门的AICPU来完成）
 丰富的片上存储单元 + 大数据通路来保证CUBE/Vector 数据供应

 进一步优化考虑:
 通过CUBE/Vector/数据搬运的高效并行来提高效率
 算法和软件的协同优化：硬化的img2col, 传输过程中随路计算的Padding 和 Relu等。。。。
--
===== Slide 12 =====
      目录
--
Davinci架构设计考虑 
DavinciCore基本结构.Part1 – 计算模块
2.1 总体结构图
2.2 Cube（矩阵乘）
2.3 Vector（向量运算）
2.4 Scalar Unit （标量运算）
DavinciCore基本结构.Part2 – 存储和控制模块
DavinciCore基本数据通路
DavinciCore的并行和同步机制
总结
--
===== Slide 13 =====
昇腾系列芯片&Davinci基本架构
--
昇腾310/910 芯片结构示意图
--
AICPU
--
AICore
--
L2 Buffer/Cache
--
BUS
--
L2 Buffer vs L2 Cache
同一个介质，两种使用模式
Buffer：程序员可见并可以直接读写（地址空间和DDR/HBM不重合）
Cache: 作为DDR/HBM高速缓存，程序员不可见

DDR/HBM
DDR:  普通内存，带宽低/价格低
HBM： High Bandwidth Memory, 带宽高/成本高
--
Davinci架构指的是AICore！
--
[NOTES] Davinci架构主要指的是AICore
===== Slide 14 =====
昇腾系列芯片&Davinci基本架构（续）
--
根据不同的芯片版本，Davinci Core里的计算、存储和带宽资源有不同的规格，在本课程中，我们主要是按照昇腾310/910 来介绍
--
[NOTES] 补充计算
===== Slide 15 =====
Cube （矩阵乘， 算力担当）
--
Cube： 矩阵乘运算单元，一拍完成一个fp16的 16x16与16x16矩阵乘； C = A * B; 如果是int8输入,则一拍完成 16*32 与 32*16 矩阵乘

accumulator:累加器， 把当前矩阵乘的结果与前次计算的中间结果相加， 可以用于完成卷积中加bias操作;
 	C = A * B + C

L0A/L0B/L0C Buffer:  L0A 存储矩阵乘的左矩阵数据，L0B 存储矩阵乘的右矩阵数据， L0C 存储矩阵乘的结果和中间结果

A/B DFF：数据寄存器，缓存当前计算的16*16 左/右子矩阵

Accum DFF：数据寄存器，缓存当前计算的16*16结果矩阵

--
L0A_TYPE | L0B_TYPE | L0C_TYPE | L0A_TYPE | L0B_TYPE | L0C_TYPE
fp16 | fp16 | fp16 | int8/uint8 | int8 | int32
fp16 | fp16 | fp32 | int8/uint8 | u2 | int32
uint8 | uint8 | uint32 | fp16 | u2 | fp16
Cube支持的数据类型：
--
[NOTES] When CCU (Central Control Unit) sends matrix instruction to Cube, it will kickstart the decode and FSM logic. the instruction will be analyzed and split into multiple unit matrix micro-operations (uop is 16x16 * 16x16 matrix multiplication). After computes the unit uops, Cube will store its result into L0 C RAM, and wait to be used inside Vector unit.    
Cube is divided into two main submodule: Decode & Cube Arithmetic Unit

===== Slide 16 =====
Vector （向量运算，多面手）
--
Vector Unit： 向量运算单元，覆盖各种基本的计算类型和许多定制的计算类型，主要包括FP16/FP32/int32/Int8等数据类型的计算(具体指令支持的数据类型请参考指令集文档)； 

一拍可以完成两个128长度fp16类型的向量相加/乘， 或者64个fp32/int32类型的向量相加/乘

Vector Unit(续)：支持连续或者固定间隔寻址；或者VA寄存器寻址（不规则向量运算）

Unified Buffer(UB)： 保存Vector运算的源操作数和目的操作数； 一般要求32Byte对齐；

数据从L0C->UB，需要以Vector Unit作为中转，并可以随数据搬运完成一些RELU/数据格式转换等操作
--
常用的Vector指令：VADD, VSUB, VMUL, VDIV, VREC, VMAX, VMIN, VEXP, VLN, VDIV, VSQRT, VABS, VCADD, VRELU, VMADD, VMADDRELU, VMLA, VMULS, VCGMAX, VTranspose等
RPN类专用指令：VIOU, VAADD, VRPAC, RPN_COR, VBS16,  VMS4, VCONCAT, VMERGECH等
--
===== Slide 17 =====
Scalar Unit （标量运算，司令部）
--
Scalar Unit： 负责完成AICore中的标量运算，功能上可以看做一个小CPU；完成整个程序的循环控制、分支判断、CUBE/Vector等指令的地址和参数计算以及基本的算术运算等。(具体支持的运算类型根据不同的芯片版本有不同，具体请参考相应的芯片使用手册）

Unified Buffer or  Scalar Buffer:晟腾310/910 Scalar Unit不能直接访问外面的DDR/HBM, 需要预留UB的一部分(310)或者使用专门的Scalar Buffer(910)用作Scalar Unit的堆栈空间;

GPR：通用寄存器，目前包含32个通用寄存器

SPR:  专用寄存器，为了支持指令集一些指令的特殊需要，Davinci设计了许多专用寄存器，比如，CoreID，BLOCKID，VA， STATUS, CTRL等寄存器。具体专用寄存器的类型和功能请参考指令集文档；
--
===== Slide 18 =====
      目录
--
Davinci架构设计考虑 
DavinciCore基本结构.Part1 – 计算模块
DavinciCore基本结构.Part2 – 存储和控制模块
3.1 MTE/BIU和片上高速存储(Buffer)
3.2 指令和控制系统
DavinciCore基本数据通路
DavinciCore的并行和同步机制
总结
--
===== Slide 19 =====
MTE/BIU和片上高速存储(Buffer)
--
BIU (Bus Interface Unit): AICore 的“大门”，与总线交互的接口。AICore从外部（L2/DDR/HBM）读取数据的入口以及往外写数据的出口。负责把AICore的读写请求转换为总线上的请求并完成协议交互等工作；

MTE(Memory Transfer Unit, 也被称作 LSU (Load Store Unit)), 负责AICore内部数据在不同Buffer之间的读写管理，以及完成一些格式转换的操作，比如padding, 转置， Img2Col，解压等；

L1 Buffer： AICore内比较大的一块数据中转区(1MB)，可以用来暂存AICore需要反复使用的一些数据从而减少从总线读写；某些MTE的数据格式转换功能，比如Img2col操作，要求源数据必须位于L1 Buffer； 

L0A/L0B/L0C/UB/Scalar Buffer: 前面已介绍
--
 |  | 
Buffer Name | Size | 最小访问粒度
L1 Buffer | 1MB | 32B
L0A/B Buffer | 64KB | 512B/128B
L0C Buffer | 256KB | 512B/1024B
Unified Buffer(UB) | 256KB | 32B/2B
Scalar Buffer(SB) | 16KB | 2B
===== Slide 20 =====
指令和控制系统
--
I Cache:  AICore内部的指令Cache， 具有指令预取功能；

Scalar PSQ：Scalar 指令处理队列；

Instr Dispatch: 指令分发模块；CUBE/Vector/MTE指令经过Scalar PSQ处理之后，地址、参数等要素都已经配置好，之后Instr Dispatch单元根据指令的类型，将CUBE/Vector/MTE指令分别分发到对应的指令队列等待相应的执行单元调度执行；

Cube/Vector/MTE1/MTE2/MTE3 Queue： Cube/Vector/MTE1/MTE2/MTE3指令队列；同一个队列里的指令顺序执行；不同队列之间，可以并行执行；
--
===== Slide 21 =====
指令和控制系统(续)
--
Event Sync：用于控制不同队列指令(也叫做不同指令流水)之间的依赖和同步的模块；
  barrier()
  set_flag.PIPE_dst.PIPE_src
  wait_flag.PIPE_dst.PIPE_src



System Control: 系统控制单元，外部的Task Scheduler 控制和初始化AICore的配置接口， 配置比如PC，Para_base,  BlockID等信息；具体功能包括：Block执行控制，Block执行完之后中断和状态申报；执行错误状态申报等；
--
===== Slide 22 =====
      目录
--
Davinci架构设计考虑 
DavinciCore基本结构.Part1 – 计算模块
DavinciCore基本结构.Part2 – 存储和控制模块
DavinciCore基本数据通路
4.1 基本数据通路介绍
4.2 一个卷积的典型数据流
DavinciCore的并行和同步机制
总结
--
===== Slide 23 =====
Davinci Core基本数据通路
--
===== Slide 24 =====
一个卷积的典型数据流
--
卷积的计算过程

--
===== Slide 25 =====
一个卷积的典型数据流（续）
--
===== Slide 26 =====
      目录
--
Davinci架构设计考虑 
DavinciCore基本结构.Part1 – 计算模块
DavinciCore基本结构.Part2 – 存储和控制模块
DavinciCore基本数据通路
DavinciCore的并行和同步机制
总结
--
===== Slide 27 =====
各就各位 -  多运算单元的并行、同步和等待
--
PIPE类型 | 含义 | 作用
PIPE_S | 标量流水线 | Scalar Pipe execution
PIPE_V | 向量量流水线 | Vector Pipe execution, including writes issued by VectorOP to UBUF, and memory operations between
 L0C and UBUF
PIPE_M | 矩阵流水线 | Matrix Pipe execution
PIPE_MTE1 | DMA流水线 | L1 ->{L0A/L0B, UBUF}
PIPE_MTE2 | DMA流水线 | {DDR/HBM, L2} ->{L1, L0A/B, UBUF}
PIPE_MTE3 | DMA流水线 | UBUF -> {DDR/HBM, L2, L1}
流水线内部的数据同步
同一流水线内部， 队列内顺序执行
通过barrier指令来防止同一流水线内的数据踩踏(使用最频繁的是PIPE_V)
各流水之间的数据同步，需要软件通过set_flag和wait_flag来设置
每一组流水线之间都有4个EVENT_ID，比如(PIPE_MTE1, PIPE_M) 
--
举例：计算三个矢量的和a+b+c。
vadd(中间缓存地址, a的地址,  b的地址,  config参数);
pipe_barrier(PIPE_V);
vadd(目的缓存地址, 中间缓存地址,  c的地址,  config参数);
--
===== Slide 28 =====
各就各位 -  多运算单元的并行、同步和等待(续)
--
PIPE类型 | 含义 | 作用
PIPE_S | 标量流水线 | Scalar Pipe execution
PIPE_V | 向量量流水线 | Vector Pipe execution, including writes issued by VectorOP to UBUF, and memory operations between
 L0C and UBUF
PIPE_M | 矩阵流水线 | Matrix Pipe execution
PIPE_MTE1 | DMA流水线 | L1 ->{L0A/L0B, UBUF}
PIPE_MTE2 | DMA流水线 | {GM, L2} ->{L1, L0A/B, UBUF}
PIPE_MTE3 | DMA流水线 | UBUF -> {GM, L2, L1}
===== Slide 29 =====
      总结
--
介绍了Davinci架构设计的一些基本背景和考量因素
介绍了Davinci基本架构
Cube、Vector、Scalar、MTE、Buffer、控制流、Event Sync
Davinci Core基本数据通路和多部件并行及同步机制
基本数据通路和一个典型卷积的数据流
多部件并行和set_flag/wait_flag/barrier 同步机制

 
--
[NOTES] Davinci 的缺陷：对编程人员要求比较高，　编程易用性有待提升；　（理论上Davinci 算力）
软件生态才开始， 相关配套工具、包括Debug手段、PMU等都还不够丰富
===== Slide 30 =====
      总结（续）
--
Davinci架构相对于竞品(Nvidia / TPU等)的优势：
 CUBE极致算力高 —— 同等功耗和面积下，Davinci Core比Nvidia V100/TPU 极致算力都高；功耗面积相似的情况下，昇腾910算力是Nvidia V100 2.1倍
 单DavinciCore内 CUBE/VECTOR/MTE 有效并行+丰富的片上Buffer和带宽， 让Davinci 能够高效的发挥极致算力，且有效控制功耗
 提供了硬件支持的Img2Col/格式转换等随路计算指令，方便了程序设计
More… 等着大家去发现~~

 Davinci架构不足：
对编程人员要求比较高(事件同步、Buffer使用)，　编程易用性有待提升
大Cube在处理小网络或者小Channel时候效率受影响
软件生态才开始， 相关配套工具、包括Debug手段、PMU等都还不够丰富
More… 等着大家去发现和改进~~


--
[NOTES] Davinci 的缺陷：对编程人员要求比较高，　编程易用性有待提升；　（理论上Davinci 算力）
软件生态才开始， 相关配套工具、包括Debug手段、PMU等都还不够丰富
===== Slide 31 =====

===== 完 =====