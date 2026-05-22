---
name: cann-kit
description: CANN Kit提供面向华为Kirin芯片的AI异构计算架构，支持模型推理与优化、基于AscendC的自定义算子开发，以及从训练到端侧推理的端到端部署。
---

## 功能说明

CANN Kit（异构计算架构服务）是华为面向AI推出的端云一致异构计算架构，面向Kirin芯片平台为AI模型和算法提供统一的接入和运行环境。CANN Kit通过协同调度NPU（神经网络处理单元）和CPU硬件资源，实现高效的设备端智能计算，同时与云侧昇腾芯片统一支持AscendC编程语言和工具链，确保一次开发多端运行。

CANN Kit提供完整的AI模型全生命周期支持：模型优化（Model Zoo模型库、模型轻量化、无训练量化、LLM大模型一站式量化、网络结构搜索等）、模型转换（OMG离线模型转换、AIPP预处理、ONNX框架适配）、端侧部署（模型推理、AIPP部署、异构调度、单算子调用、图编译执行）。开发者可以将训练好的模型转换为适合CANN Kit的格式集成到应用中，也可以基于其他开源框架开发模型后借助工具链适配。

自定义算子开发是CANN Kit的核心能力之一。通过AscendC编程语言，开发者可以进行矢量编程、矩阵编程，使用丰富的基础API和高阶API开发自定义算子。AscendC提供完整的编程范式支持，包括核函数开发、数据搬运、同步控制、Tiling机制、内存管理等。此外还提供GE图操作API用于算子入图、Shape推导、算子原型定义等工程化开发。

## 使用场景

当你需要在HarmonyOS设备上进行AI模型推理、优化或部署时，可以使用CANN Kit提供的模型转换、模型推理、模型优化等能力。特别是需要将训练好的模型部署到端侧设备进行图像分割、语音识别、自然语言处理等智能推理场景。

当你需要开发自定义NPU算子（AscendC编程）或进行算子工程化开发（算子原型定义、注册、编译、调试）时，可以使用CANN Kit提供的完整AscendC工具链和GE图操作API。

## 典型场景

- 如何将训练好的模型转换为CANN Kit支持的离线模型格式
- 如何在端侧设备上进行模型推理和AIPP预处理部署
- 如何使用AscendC开发自定义算子（矢量编程和矩阵编程）
- 如何进行模型优化（量化、轻量化、网络结构搜索）
- 如何实现NPU/CPU异构调度
- 如何使用OMG工具进行模型转换和AIPP配置
- 如何进行算子原型定义、注册和工程化开发
- 如何使用Tiling机制优化算子性能
- 如何调试和调测AscendC自定义算子
- 如何将ONNX框架模型适配到CANN Kit

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档（724个文件）。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 服务概述

- [CANN Kit简介](references/CANN Kit简介.md) - 异构计算架构服务总览、场景介绍与核心能力说明
- [基本架构](references/基本架构.md) - CANN Kit基本架构说明
- [概述](references/概述.md) - 服务总体概述
- [概述-1](references/概述-1.md) - 服务补充概述
- [概述-2](references/概述-2.md) - 服务补充概述
- [开发流程](references/开发流程.md) - 开发总体流程说明
- [开发准备](references/开发准备.md) - 开发环境准备指导
- [环境准备](references/环境准备.md) - 运行环境配置说明
- [快速入门](references/快速入门.md) - 快速入门指南
- [基础知识](references/基础知识.md) - AI与异构计算基础知识
- [接口概述](references/接口概述.md) - 接口总览说明
- [总体说明](references/总体说明.md) - 总体说明
- [兼容性说明](references/兼容性说明.md) - 版本兼容性说明
- [版本获取方法](references/版本获取方法.md) - 版本获取方法说明
- [系统变量](references/系统变量.md) - 系统环境变量说明
- [基础数据结构和接口列表](references/基础数据结构和接口列表.md) - 数据结构与接口列表
- [创建项目](references/创建项目.md) - 项目创建指导
- [常见问题](references/常见问题.md) - 常见问题汇总

### AscendC编程

- [AscendC简介](references/AscendC简介.md) - AscendC编程语言介绍
- [AscendC API列表](references/AscendC API列表.md) - AscendC API列表总览
- [编程范式](references/编程范式.md) - AscendC编程范式说明
- [基础API](references/基础API.md) - 基础API使用说明
- [高阶API](references/高阶API.md) - 高阶API使用说明
- [高阶API迁移指导](references/高阶API迁移指导.md) - 高阶API迁移指南
- [核函数](references/核函数.md) - 核函数开发说明
- [矢量编程](references/矢量编程.md) - 矢量编程模式说明
- [矩阵编程算子实现](references/矩阵编程算子实现.md) - 矩阵编程模式说明
- [矩阵计算](references/矩阵计算.md) - 矩阵计算操作说明
- [数据搬运](references/数据搬运.md) - 数据搬运操作说明
- [普通数据搬运](references/普通数据搬运.md) - 基础数据搬运说明
- [数据填充](references/数据填充.md) - 数据填充操作说明
- [数据分散_数据收集](references/数据分散_数据收集.md) - 数据分散与收集操作说明
- [内存零拷贝](references/内存零拷贝.md) - 内存零拷贝机制说明
- [随路格式转换](references/随路格式转换.md) - 随路格式转换说明
- [同步控制](references/同步控制.md) - 同步控制机制说明
- [原子操作](references/原子操作.md) - 原子操作说明
- [深度融合](references/深度融合.md) - 深度融合优化说明
- [通用约束](references/通用约束.md) - AscendC通用约束说明
- [计算单元](references/计算单元.md) - 计算单元说明
- [存储单元](references/存储单元.md) - 存储单元说明
- [控制单元](references/控制单元.md) - 控制单元说明
- [硬件架构抽象](references/硬件架构抽象.md) - 硬件架构抽象层说明
- [数据类型](references/数据类型.md) - 数据类型定义说明
- [数据排布格式](references/数据排布格式.md) - 数据排布格式说明
- [精度转换指令](references/精度转换指令.md) - 精度转换指令说明
- [Tensor基本概念](references/Tensor基本概念.md) - Tensor基础概念说明
- [资源管理](references/资源管理.md) - 资源管理说明
- [简介](references/简介.md) - AscendC模块简介
- [简介-1](references/简介-1.md) - 模块补充简介
- [简介-2](references/简介-2.md) - 模块补充简介
- [简介-3](references/简介-3.md) - 模块补充简介
- [简介-4](references/简介-4.md) - 模块补充简介
- [简介-5](references/简介-5.md) - 模块补充简介
- [简介-6](references/简介-6.md) - 模块补充简介
- [简介-7](references/简介-7.md) - 模块补充简介
- [简介-8](references/简介-8.md) - 模块补充简介
- [简介-9](references/简介-9.md) - 模块补充简介
- [简介-10](references/简介-10.md) - 模块补充简介
- [简介-11](references/简介-11.md) - 模块补充简介
- [简介-12](references/简介-12.md) - 模块补充简介
- [简介-13](references/简介-13.md) - 模块补充简介
- [使用说明](references/使用说明.md) - 使用说明
- [使用说明-1](references/使用说明-1.md) - 补充使用说明
- [更多样例](references/更多样例.md) - 更多代码样例
- [更多样例-1](references/更多样例-1.md) - 更多代码样例
- [更多样例-2](references/更多样例-2.md) - 更多代码样例
- [更多样例-3](references/更多样例-3.md) - 更多代码样例
- [内部关联接口](references/内部关联接口.md) - 内部关联接口说明
- [内部关联接口-1](references/内部关联接口-1.md) - 补充内部关联接口说明

### AscendC算子API（数学运算）

- [Abs](references/Abs.md) - 绝对值运算
- [Add](references/Add.md) - 加法运算
- [Add-1](references/Add-1.md) - 加法运算（重载）
- [Adds](references/Adds.md) - 标量加法运算
- [And](references/And.md) - 按位与运算
- [Axpy](references/Axpy.md) - AXPY运算
- [Div](references/Div.md) - 除法运算
- [Duplicate](references/Duplicate.md) - 数据复制运算
- [Exp](references/Exp.md) - 指数运算
- [LeakyRelu](references/LeakyRelu.md) - LeakyReLU激活函数
- [Ln](references/Ln.md) - 自然对数运算
- [Max](references/Max.md) - 最大值运算
- [Maxs](references/Maxs.md) - 标量最大值运算
- [Min](references/Min.md) - 最小值运算
- [Mins](references/Mins.md) - 标量最小值运算
- [Mul](references/Mul.md) - 乘法运算
- [Muls](references/Muls.md) - 标量乘法运算
- [Not](references/Not.md) - 按位取反运算
- [Or](references/Or.md) - 按位或运算
- [Promote](references/Promote.md) - 数据类型提升
- [Reciprocal](references/Reciprocal.md) - 倒数运算
- [Relu](references/Relu.md) - ReLU激活函数
- [Rsqrt](references/Rsqrt.md) - 平方根倒数运算
- [Sigmoid](references/Sigmoid.md) - Sigmoid激活函数
- [SoftmaxFlashV2](references/SoftmaxFlashV2.md) - Softmax Flash V2运算
- [Sqrt](references/Sqrt.md) - 平方根运算
- [Sub](references/Sub.md) - 减法运算
- [SubCount](references/SubCount.md) - 减法计数运算
- [Tanh](references/Tanh.md) - Tanh激活函数

### AscendC算子API（标量与数据搬运）

- [ScalarCast](references/ScalarCast.md) - 标量类型转换
- [ScalarCountLeadingZero](references/ScalarCountLeadingZero.md) - 标量前导零计数
- [ScalarGetCountOfValue](references/ScalarGetCountOfValue.md) - 获取指定值出现次数
- [ScalarGetSFFValue](references/ScalarGetSFFValue.md) - 获取SFF值
- [DataCopyPad](references/DataCopyPad.md) - 数据搬运带Padding
- [Append](references/Append.md) - 追加数据操作
- [AppendDim](references/AppendDim.md) - 追加维度操作
- [Expand(更改原shape)](references/Expand(更改原shape).md) - 更改原shape的扩展操作
- [Expand（输出新shape）](references/Expand（输出新shape）.md) - 输出新shape的扩展操作
- [Transpose](references/Transpose.md) - 矩阵转置操作
- [TransDataTo5HD](references/TransDataTo5HD.md) - 数据转换为5HD格式
- [BinaryRepeatParams](references/BinaryRepeatParams.md) - 二元重复参数
- [UnaryRepeatParams](references/UnaryRepeatParams.md) - 一元重复参数
- [CountBitsCntSameAsSignBit](references/CountBitsCntSameAsSignBit.md) - 符号位相同计数

### AscendC算子API（矩阵与高级功能）

- [MatmulConfig](references/MatmulConfig.md) - 矩阵乘法配置
- [Matmul模板参数](references/Matmul模板参数.md) - 矩阵乘法模板参数
- [SuperKernel](references/SuperKernel.md) - 超级内核
- [SPMD模型](references/SPMD模型.md) - SPMD编程模型
- [LocalTensor](references/LocalTensor.md) - 本地Tensor说明
- [GlobalTensor](references/GlobalTensor.md) - 全局Tensor说明
- [TPosition](references/TPosition.md) - Tensor位置类型

### AscendC算子API（队列与事件管理）

- [AllocTensor](references/AllocTensor.md) - 分配Tensor
- [AllocTensor-1](references/AllocTensor-1.md) - 分配Tensor（重载）
- [FreeTensor](references/FreeTensor.md) - 释放Tensor
- [FreeTensor-1](references/FreeTensor-1.md) - 释放Tensor（重载）
- [EnQue](references/EnQue.md) - 入队操作
- [EnQue-1](references/EnQue-1.md) - 入队操作（重载）
- [DeQue](references/DeQue.md) - 出队操作
- [DeQue-1](references/DeQue-1.md) - 出队操作（重载）
- [HasIdleBuffer](references/HasIdleBuffer.md) - 判断空闲Buffer
- [HasIdleBuffer-1](references/HasIdleBuffer-1.md) - 判断空闲Buffer（重载）
- [HasTensorInQue](references/HasTensorInQue.md) - 判断队列中有Tensor
- [HasTensorInQue-1](references/HasTensorInQue-1.md) - 判断队列中有Tensor（重载）
- [GetTensorCountInQue](references/GetTensorCountInQue.md) - 获取队列Tensor数量
- [GetTensorCountInQue-1](references/GetTensorCountInQue-1.md) - 获取队列Tensor数量（重载）
- [VacantInQue](references/VacantInQue.md) - 队列空闲位置
- [VacantInQue-1](references/VacantInQue-1.md) - 队列空闲位置（重载）
- [InitBuffer](references/InitBuffer.md) - 初始化Buffer
- [InitBuffer-1](references/InitBuffer-1.md) - 初始化Buffer（重载）
- [InitBufPool](references/InitBufPool.md) - 初始化Buffer池
- [InitBufPool-1](references/InitBufPool-1.md) - 初始化Buffer池（重载）
- [AllocEventID](references/AllocEventID.md) - 分配事件ID
- [ReleaseEventID](references/ReleaseEventID.md) - 释放事件ID
- [FetchEventID](references/FetchEventID.md) - 获取事件ID
- [FreeAllEvent](references/FreeAllEvent.md) - 释放所有事件
- [FreeAllEvent-1](references/FreeAllEvent-1.md) - 释放所有事件（重载）
- [Destroy](references/Destroy.md) - 销毁资源
- [GetTPipePtr](references/GetTPipePtr.md) - 获取Pipe指针
- [PipeBarrier(ISASI)](references/PipeBarrier(ISASI).md) - Pipe屏障操作
- [printf](references/printf.md) - printf调试输出
- [printf_PRINTF功能](references/printf_PRINTF功能.md) - printf功能说明
- [Trap](references/Trap.md) - Trap中断
- [DumpTensor](references/DumpTensor.md) - Dump Tensor数据
- [DumpAccChkPoint](references/DumpAccChkPoint.md) - Dump累加检查点
- [assert](references/assert.md) - 断言操作

### AscendC算子API（内存管理）

- [Create](references/Create.md) - 创建资源
- [Create-1](references/Create-1.md) - 创建资源（重载）
- [CreateCap](references/CreateCap.md) - 创建容量
- [CreateFollowing](references/CreateFollowing.md) - 创建跟随资源
- [CreateFrom](references/CreateFrom.md) - 从已有资源创建
- [CalcSize](references/CalcSize.md) - 计算大小
- [CalcTotalSize](references/CalcTotalSize.md) - 计算总大小
- [GmAlloc](references/GmAlloc.md) - 全局内存分配
- [GmFree](references/GmFree.md) - 全局内存释放
- [Malloc](references/Malloc.md) - 内存分配
- [MallocAdvise](references/MallocAdvise.md) - 内存分配建议
- [Free](references/Free.md) - 释放内存
- [Free-1](references/Free-1.md) - 释放内存（重载）
- [Free-2](references/Free-2.md) - 释放内存（重载）
- [Clone](references/Clone.md) - 克隆资源
- [Find](references/Find.md) - 查找资源
- [Follow](references/Follow.md) - 跟随资源
- [ShareFrom](references/ShareFrom.md) - 共享来源
- [GetAddr](references/GetAddr.md) - 获取地址
- [GetAddr-1](references/GetAddr-1.md) - 获取地址（重载）
- [GetAddr-2](references/GetAddr-2.md) - 获取地址（重载）
- [GetBaseAddr](references/GetBaseAddr.md) - 获取基地址
- [GetCapacity](references/GetCapacity.md) - 获取容量
- [GetCapacity-1](references/GetCapacity-1.md) - 获取容量（重载）
- [GetCount](references/GetCount.md) - 获取计数
- [GetFullSize](references/GetFullSize.md) - 获取完整大小
- [GetSize](references/GetSize.md) - 获取大小
- [GetSize-1](references/GetSize-1.md) - 获取大小（重载）
- [GetSize-2](references/GetSize-2.md) - 获取大小（重载）
- [GetSize-3](references/GetSize-3.md) - 获取大小（重载）
- [GetSize-4](references/GetSize-4.md) - 获取大小（重载）
- [GetSize-5](references/GetSize-5.md) - 获取大小（重载）
- [GetSize-6](references/GetSize-6.md) - 获取大小（重载）
- [GetSizeByDataType](references/GetSizeByDataType.md) - 按数据类型获取大小
- [GetSizeInBytes](references/GetSizeInBytes.md) - 获取字节大小
- [GetData](references/GetData.md) - 获取数据
- [GetData-1](references/GetData-1.md) - 获取数据（重载）
- [GetData-2](references/GetData-2.md) - 获取数据（重载）
- [GetData-3](references/GetData-3.md) - 获取数据（重载）
- [GetData-4](references/GetData-4.md) - 获取数据（重载）
- [GetDataSize](references/GetDataSize.md) - 获取数据大小
- [AddCount](references/AddCount.md) - 增加计数
- [Hash](references/Hash.md) - 哈希运算
- [GenSimplifiedKey](references/GenSimplifiedKey.md) - 生成简化Key
- [Init](references/Init.md) - 初始化
- [Init-1](references/Init-1.md) - 初始化（重载）
- [Init-2](references/Init-2.md) - 初始化（重载）
- [Init-3](references/Init-3.md) - 初始化（重载）
- [Init-4](references/Init-4.md) - 初始化（重载）
- [Init-5](references/Init-5.md) - 初始化（重载）
- [Reset](references/Reset.md) - 重置
- [Reset-1](references/Reset-1.md) - 重置（重载）
- [ResetData](references/ResetData.md) - 重置数据
- [Update](references/Update.md) - 更新操作
- [IsEmpty](references/IsEmpty.md) - 判断是否为空
- [IsValid](references/IsValid.md) - 判断是否有效
- [IsSharedWith](references/IsSharedWith.md) - 判断是否共享
- [IsScalar](references/IsScalar.md) - 判断是否为标量
- [ClearChangedResourceKeys](references/ClearChangedResourceKeys.md) - 清除变更资源Key
- [AddChangedResourceKey](references/AddChangedResourceKey.md) - 添加变更资源Key
- [GetChangedResourceKeys](references/GetChangedResourceKeys.md) - 获取变更资源Key
- [RegisterReliedOnResourceKey](references/RegisterReliedOnResourceKey.md) - 注册依赖资源Key
- [GetReliedOnResourceKeys](references/GetReliedOnResourceKeys.md) - 获取依赖资源Key
- [SetData](references/SetData.md) - 设置数据
- [SetData-1](references/SetData-1.md) - 设置数据（重载）
- [SetDataSize](references/SetDataSize.md) - 设置数据大小
- [GetOverHeadLength](references/GetOverHeadLength.md) - 获取开销长度
- [GetLength](references/GetLength.md) - 获取长度

### AscendC算子API（Tiling相关）

- [Tiling](references/Tiling.md) - Tiling操作
- [TilingParse](references/TilingParse.md) - Tiling解析
- [TilingData结构定义](references/TilingData结构定义.md) - TilingData结构体定义
- [TilingData结构注册](references/TilingData结构注册.md) - TilingData结构注册
- [TCubeTiling结构体](references/TCubeTiling结构体.md) - TCubeTiling结构体说明
- [TilingInputsDataDependency](references/TilingInputsDataDependency.md) - Tiling输入数据依赖
- [GET_TILING_DATA](references/GET_TILING_DATA.md) - 获取Tiling数据宏
- [GET_TILING_DATA_WITH_STRUCT](references/GET_TILING_DATA_WITH_STRUCT.md) - 通过结构体获取Tiling数据
- [TILING_KEY_IS](references/TILING_KEY_IS.md) - Tiling Key判断宏
- [GetTilingData](references/GetTilingData.md) - 获取Tiling数据
- [GetRawTilingData](references/GetRawTilingData.md) - 获取原始Tiling数据
- [GetTilingKey](references/GetTilingKey.md) - 获取Tiling Key
- [GetTilingCond](references/GetTilingCond.md) - 获取Tiling条件
- [SetTiling](references/SetTiling.md) - 设置Tiling
- [SetTilingKey](references/SetTilingKey.md) - 设置Tiling Key
- [SetTilingCond](references/SetTilingCond.md) - 设置Tiling条件
- [Kernel Tiling](references/Kernel Tiling.md) - Kernel侧Tiling
- [Host侧Tiling实现](references/Host侧Tiling实现.md) - Host侧Tiling实现
- [Tiling调测功能](references/Tiling调测功能.md) - Tiling调测功能说明
- [CalcTschBlockDim](references/CalcTschBlockDim.md) - 计算Block维度
- [AddConfig](references/AddConfig.md) - 添加配置
- [GetBlockDim](references/GetBlockDim.md) - 获取Block维度
- [GetBlockIdx](references/GetBlockIdx.md) - 获取Block索引
- [GetBlockNum](references/GetBlockNum.md) - 获取Block数量
- [InputReorderVector](references/InputReorderVector.md) - 输入重排序向量
- [InputsDataDependency](references/InputsDataDependency.md) - 输入数据依赖
- [ValueDepend](references/ValueDepend.md) - 值依赖
- [HostInputs](references/HostInputs.md) - Host输入
- [ICPU_RUN_KF](references/ICPU_RUN_KF.md) - CPU运行核函数宏
- [ICPU_SET_TILING_KEY](references/ICPU_SET_TILING_KEY.md) - CPU设置Tiling Key宏
- [SetInstantiationNum](references/SetInstantiationNum.md) - 设置实例化数量
- [GetInstanceNum](references/GetInstanceNum.md) - 获取实例化数量
- [GetInstanceStart](references/GetInstanceStart.md) - 获取实例起始
- [SetInstanceStart](references/SetInstanceStart.md) - 设置实例起始

### AscendC算子API（格式与数据类型）

- [Format](references/Format.md) - 格式操作
- [Format-1](references/Format-1.md) - 格式操作（重载）
- [DataType](references/DataType.md) - 数据类型操作
- [DataType-1](references/DataType-1.md) - 数据类型操作（重载）
- [FormatToAscendString](references/FormatToAscendString.md) - 格式转AscendString
- [FormatToSerialString](references/FormatToSerialString.md) - 格式转序列字符串
- [DataTypeToAscendString](references/DataTypeToAscendString.md) - 数据类型转AscendString
- [DataTypeToSerialString](references/DataTypeToSerialString.md) - 数据类型转序列字符串
- [DataFormatToFormat](references/DataFormatToFormat.md) - 数据格式转Format
- [AscendStringToFormat](references/AscendStringToFormat.md) - AscendString转格式
- [AscendStringToDataType](references/AscendStringToDataType.md) - AscendString转数据类型
- [SerialStringToDataType](references/SerialStringToDataType.md) - 序列字符串转数据类型
- [SerialStringToFormat](references/SerialStringToFormat.md) - 序列字符串转格式
- [ConvertToAscendString](references/ConvertToAscendString.md) - 转换为AscendString
- [ConvertToListAscendString](references/ConvertToListAscendString.md) - 转换为AscendString列表
- [GetC0Format](references/GetC0Format.md) - 获取C0格式
- [GetC0Value](references/GetC0Value.md) - 获取C0值
- [GetFormatName](references/GetFormatName.md) - 获取格式名
- [GetPrimaryFormat](references/GetPrimaryFormat.md) - 获取主格式
- [HasC0Format](references/HasC0Format.md) - 判断是否有C0格式
- [HasSubFormat](references/HasSubFormat.md) - 判断是否有子格式
- [GetSubFormat](references/GetSubFormat.md) - 获取子格式
- [GetFormatFromC0](references/GetFormatFromC0.md) - 从C0获取格式
- [GetFormatFromSub](references/GetFormatFromSub.md) - 从子格式获取格式
- [GetFormatFromSubAndC0](references/GetFormatFromSubAndC0.md) - 从子格式和C0获取格式
- [GetDataTypeLength](references/GetDataTypeLength.md) - 获取数据类型长度
- [CreateVecIndex](references/CreateVecIndex.md) - 创建向量索引

### AscendC算子API（平台与硬件信息）

- [AICore](references/AICore.md) - AI Core信息
- [GetSocVersion](references/GetSocVersion.md) - 获取SoC版本
- [GetPlatformInfo](references/GetPlatformInfo.md) - 获取平台信息
- [GetCoreNum](references/GetCoreNum.md) - 获取核心数量
- [GetCoreNumAic](references/GetCoreNumAic.md) - 获取AI Core数量
- [GetCoreNumAiv](references/GetCoreNumAiv.md) - 获取AI Vector数量
- [GetCoreMemBw](references/GetCoreMemBw.md) - 获取核心内存带宽
- [GetCoreMemSize](references/GetCoreMemSize.md) - 获取核心内存大小
- [L2 Cache](references/L2 Cache.md) - L2缓存使用
- [GetSysWorkSpacePtr](references/GetSysWorkSpacePtr.md) - 获取系统工作空间指针
- [SetSysWorkSpace](references/SetSysWorkSpace.md) - 设置系统工作空间
- [GetUserWorkspace](references/GetUserWorkspace.md) - 获取用户工作空间
- [GetLibApiWorkSpaceSize](references/GetLibApiWorkSpaceSize.md) - 获取库API工作空间大小
- [ShiftLeft](references/ShiftLeft.md) - 左移运算
- [ShiftRight](references/ShiftRight.md) - 右移运算

### AscendC算子API（调试功能）

- [DumpTensor功能](references/DumpTensor功能.md) - Dump Tensor功能说明
- [DumpAccChkPoint功能](references/DumpAccChkPoint功能.md) - Dump累加检查点功能说明
- [assert功能](references/assert功能.md) - 断言功能说明
- [CPU孪生调试功能](references/CPU孪生调试功能.md) - CPU孪生调试功能说明
- [gdb调试](references/gdb调试.md) - gdb调试指导
- [Simulator性能仿真功能](references/Simulator性能仿真功能.md) - 性能仿真器说明
- [ascendebug调测工具参数说明](references/ascendebug调测工具参数说明.md) - 调测工具参数说明

### AscendC算子API（Host侧操作）

- [AddControlInput](references/AddControlInput.md) - 添加控制输入
- [BreakConnect](references/BreakConnect.md) - 断开连接
- [CreateOperator](references/CreateOperator.md) - 创建算子
- [DynamicInputRegister](references/DynamicInputRegister.md) - 动态输入注册
- [DynamicInputRegisterByIndex](references/DynamicInputRegisterByIndex.md) - 按索引动态输入注册
- [DynamicOutputRegister](references/DynamicOutputRegister.md) - 动态输出注册
- [AddAutoMappingSubgraphIOIndexFunc](references/AddAutoMappingSubgraphIOIndexFunc.md) - 添加自动映射子图IO索引
- [AutoMappingSubgraphIOIndexFuncRegister](references/AutoMappingSubgraphIOIndexFuncRegister.md) - 自动映射子图IO索引注册
- [AutoMappingByOpFn](references/AutoMappingByOpFn.md) - 按算子自动映射
- [AutoMappingByOpFnDynamic](references/AutoMappingByOpFnDynamic.md) - 动态按算子自动映射
- [AutoMappingFn](references/AutoMappingFn.md) - 自动映射函数
- [AutoMappingFnDynamic](references/AutoMappingFnDynamic.md) - 动态自动映射函数
- [AutoMappingSubgraphIndex](references/AutoMappingSubgraphIndex.md) - 自动映射子图索引
- [IsExpandIndex](references/IsExpandIndex.md) - 判断是否为扩展索引
- [GetAutoMappingSubgraphIOIndexFunc](references/GetAutoMappingSubgraphIOIndexFunc.md) - 获取自动映射子图IO索引函数
- [DelInputWithCond](references/DelInputWithCond.md) - 条件删除输入
- [DelInputWithOriginalType](references/DelInputWithOriginalType.md) - 按原始类型删除输入
- [SetTensorA](references/SetTensorA.md) - 设置Tensor A
- [SetTensorB](references/SetTensorB.md) - 设置Tensor B
- [SetTensorDesc](references/SetTensorDesc.md) - 设置Tensor描述
- [IsExistOp](references/IsExistOp.md) - 判断算子是否存在
- [End](references/End.md) - End操作
- [Iterate](references/Iterate.md) - 迭代操作
- [IterateAll](references/IterateAll.md) - 全量迭代操作

### GE图操作API（Get系列）

- [Get](references/Get.md) - 获取属性值
- [Get-1](references/Get-1.md) - 获取属性值（重载）
- [GetAllAttrNamesAndTypes](references/GetAllAttrNamesAndTypes.md) - 获取所有属性名称和类型
- [GetAllIrAttrNamesAndTypes](references/GetAllIrAttrNamesAndTypes.md) - 获取所有IR属性名称和类型
- [GetAttr](references/GetAttr.md) - 获取属性
- [GetAttrNum](references/GetAttrNum.md) - 获取属性数量
- [GetAttrPointer](references/GetAttrPointer.md) - 获取属性指针
- [GetAttrs](references/GetAttrs.md) - 获取多个属性
- [GetAttrs-1](references/GetAttrs-1.md) - 获取多个属性（重载）
- [GetBool](references/GetBool.md) - 获取布尔属性
- [GetFloat](references/GetFloat.md) - 获取浮点属性
- [GetInt](references/GetInt.md) - 获取整数属性
- [GetStr](references/GetStr.md) - 获取字符串属性
- [GetString](references/GetString.md) - 获取字符串
- [GetListFloat](references/GetListFloat.md) - 获取浮点列表
- [GetListInt](references/GetListInt.md) - 获取整数列表
- [GetListListFloat](references/GetListListFloat.md) - 获取二维浮点列表
- [GetListListInt](references/GetListListInt.md) - 获取二维整数列表
- [GetMarks](references/GetMarks.md) - 获取标记
- [GetMax](references/GetMax.md) - 获取最大值
- [GetMin](references/GetMin.md) - 获取最小值
- [GetName](references/GetName.md) - 获取名称
- [GetName-1](references/GetName-1.md) - 获取名称（重载）
- [GetNodeName](references/GetNodeName.md) - 获取节点名称
- [GetNodeName-1](references/GetNodeName-1.md) - 获取节点名称（重载）
- [GetNodeType](references/GetNodeType.md) - 获取节点类型
- [GetNodeType-1](references/GetNodeType-1.md) - 获取节点类型（重载）
- [GetOpType](references/GetOpType.md) - 获取算子类型
- [GetOmOptype](references/GetOmOptype.md) - 获取OM算子类型
- [GetOpsTypeList](references/GetOpsTypeList.md) - 获取算子类型列表
- [GetDim](references/GetDim.md) - 获取维度
- [GetDim-1](references/GetDim-1.md) - 获取维度（重载）
- [GetDimNum](references/GetDimNum.md) - 获取维度数量
- [GetDimNum-1](references/GetDimNum-1.md) - 获取维度数量（重载）
- [GetDims](references/GetDims.md) - 获取所有维度
- [GetShape](references/GetShape.md) - 获取Shape
- [GetShape-1](references/GetShape-1.md) - 获取Shape（重载）
- [GetShape-2](references/GetShape-2.md) - 获取Shape（重载）
- [GetShapeDim](references/GetShapeDim.md) - 获取Shape维度
- [GetShapeDimNum](references/GetShapeDimNum.md) - 获取Shape维度数量
- [GetShapeRange](references/GetShapeRange.md) - 获取Shape范围
- [GetShapeSize](references/GetShapeSize.md) - 获取Shape大小
- [GetShapeSize-1](references/GetShapeSize-1.md) - 获取Shape大小（重载）
- [GetFormat](references/GetFormat.md) - 获取格式
- [GetFormat-1](references/GetFormat-1.md) - 获取格式（重载）
- [GetFormat-2](references/GetFormat-2.md) - 获取格式（重载）
- [GetFormat-3](references/GetFormat-3.md) - 获取格式（重载）
- [GetDataType](references/GetDataType.md) - 获取数据类型
- [GetDataType-1](references/GetDataType-1.md) - 获取数据类型（重载）
- [GetDataType-2](references/GetDataType-2.md) - 获取数据类型（重载）
- [GetDataType-3](references/GetDataType-3.md) - 获取数据类型（重载）
- [GetDataType-4](references/GetDataType-4.md) - 获取数据类型（重载）
- [GetOriginFormat](references/GetOriginFormat.md) - 获取原始格式
- [GetOriginFormat-1](references/GetOriginFormat-1.md) - 获取原始格式（重载）
- [GetOriginFormat-2](references/GetOriginFormat-2.md) - 获取原始格式（重载）
- [GetOriginFormat-3](references/GetOriginFormat-3.md) - 获取原始格式（重载）
- [GetOriginFormat-4](references/GetOriginFormat-4.md) - 获取原始格式（重载）
- [GetOriginShape](references/GetOriginShape.md) - 获取原始Shape
- [GetOriginShape-1](references/GetOriginShape-1.md) - 获取原始Shape（重载）
- [GetOriginShape-2](references/GetOriginShape-2.md) - 获取原始Shape（重载）
- [GetOriginShapeDim](references/GetOriginShapeDim.md) - 获取原始Shape维度
- [GetOriginShapeDimNum](references/GetOriginShapeDimNum.md) - 获取原始Shape维度数量
- [GetOriginOpTypeSet](references/GetOriginOpTypeSet.md) - 获取原始算子类型集合
- [GetStorageFormat](references/GetStorageFormat.md) - 获取存储格式
- [GetStorageFormat-1](references/GetStorageFormat-1.md) - 获取存储格式（重载）
- [GetStorageFormat-2](references/GetStorageFormat-2.md) - 获取存储格式（重载）
- [GetStorageShape](references/GetStorageShape.md) - 获取存储Shape
- [GetStorageShape-1](references/GetStorageShape-1.md) - 获取存储Shape（重载）
- [GetRealDimCnt](references/GetRealDimCnt.md) - 获取实际维度数
- [GetPlacement](references/GetPlacement.md) - 获取Placement
- [GetPlacement-1](references/GetPlacement-1.md) - 获取Placement（重载）
- [GetPlacement-2](references/GetPlacement-2.md) - 获取Placement（重载）
- [GetPlacement-3](references/GetPlacement-3.md) - 获取Placement（重载）
- [GetImplyType](references/GetImplyType.md) - 获取实现类型
- [GetFrameworkType](references/GetFrameworkType.md) - 获取框架类型
- [GetInferenceContext](references/GetInferenceContext.md) - 获取推理上下文
- [GetKernelName](references/GetKernelName.md) - 获取Kernel名称
- [GetKernelType](references/GetKernelType.md) - 获取Kernel类型
- [GetResourceContext](references/GetResourceContext.md) - 获取资源上下文
- [GetExpandDimsRule](references/GetExpandDimsRule.md) - 获取扩展维度规则
- [GetExpandDimsRule-1](references/GetExpandDimsRule-1.md) - 获取扩展维度规则（重载）
- [GetExpandDimsType](references/GetExpandDimsType.md) - 获取扩展维度类型
- [GetExpandDimsType-1](references/GetExpandDimsType-1.md) - 获取扩展维度类型（重载）
- [GetExpandDimsType-2](references/GetExpandDimsType-2.md) - 获取扩展维度类型（重载）
- [GetExtendInfo](references/GetExtendInfo.md) - 获取扩展信息
- [GetInputDesc](references/GetInputDesc.md) - 获取输入描述
- [GetInputDesc-1](references/GetInputDesc-1.md) - 获取输入描述（重载）
- [GetInputAttr](references/GetInputAttr.md) - 获取输入属性
- [GetInputConstData](references/GetInputConstData.md) - 获取输入常量数据
- [GetInputDataType](references/GetInputDataType.md) - 获取输入数据类型
- [GetInputShape](references/GetInputShape.md) - 获取输入Shape
- [GetInputShape-1](references/GetInputShape-1.md) - 获取输入Shape（重载）
- [GetInputShapeRange](references/GetInputShapeRange.md) - 获取输入Shape范围
- [GetInputHandleShapesAndTypes](references/GetInputHandleShapesAndTypes.md) - 获取输入Handle的Shape和类型
- [GetInputInstanceInfo](references/GetInputInstanceInfo.md) - 获取输入实例信息
- [GetInputTdInfo](references/GetInputTdInfo.md) - 获取输入TdInfo
- [GetInputTensor](references/GetInputTensor.md) - 获取输入Tensor
- [GetInputTensor-1](references/GetInputTensor-1.md) - 获取输入Tensor（重载）
- [GetInputTensorRange](references/GetInputTensorRange.md) - 获取输入Tensor范围
- [GetInputsNum](references/GetInputsNum.md) - 获取输入数量
- [GetInputsSize](references/GetInputsSize.md) - 获取输入大小
- [GetIrInputInstanceInfo](references/GetIrInputInstanceInfo.md) - 获取IR输入实例信息
- [GetIrInputsNum](references/GetIrInputsNum.md) - 获取IR输入数量
- [GetIrOutputInstanceInfo](references/GetIrOutputInstanceInfo.md) - 获取IR输出实例信息
- [GetIrOutputsNum](references/GetIrOutputsNum.md) - 获取IR输出数量
- [GetOptionalInputDataType](references/GetOptionalInputDataType.md) - 获取可选输入数据类型
- [GetOptionalInputDesc](references/GetOptionalInputDesc.md) - 获取可选输入描述
- [GetOptionalInputShape](references/GetOptionalInputShape.md) - 获取可选输入Shape
- [GetOptionalInputShape-1](references/GetOptionalInputShape-1.md) - 获取可选输入Shape（重载）
- [GetOptionalInputShapeRange](references/GetOptionalInputShapeRange.md) - 获取可选输入Shape范围
- [GetOptionalInputTensor](references/GetOptionalInputTensor.md) - 获取可选输入Tensor
- [GetOptionalInputTensorRange](references/GetOptionalInputTensorRange.md) - 获取可选输入Tensor范围
- [GetRequiredInputDataType](references/GetRequiredInputDataType.md) - 获取必选输入数据类型
- [GetRequiredInputDesc](references/GetRequiredInputDesc.md) - 获取必选输入描述
- [GetRequiredInputShape](references/GetRequiredInputShape.md) - 获取必选输入Shape
- [GetRequiredInputShape-1](references/GetRequiredInputShape-1.md) - 获取必选输入Shape（重载）
- [GetRequiredInputShapeRange](references/GetRequiredInputShapeRange.md) - 获取必选输入Shape范围
- [GetRequiredInputTensor](references/GetRequiredInputTensor.md) - 获取必选输入Tensor
- [GetRequiredInputTensor-1](references/GetRequiredInputTensor-1.md) - 获取必选输入Tensor（重载）
- [GetRequiredInputTensorRange](references/GetRequiredInputTensorRange.md) - 获取必选输入Tensor范围
- [GetDynamicInputDesc](references/GetDynamicInputDesc.md) - 获取动态输入描述
- [GetDynamicInputDesc-1](references/GetDynamicInputDesc-1.md) - 获取动态输入描述（重载）
- [GetDynamicInputNum](references/GetDynamicInputNum.md) - 获取动态输入数量
- [GetDynamicInputShapeRange](references/GetDynamicInputShapeRange.md) - 获取动态输入Shape范围
- [GetDynamicInputTensorRange](references/GetDynamicInputTensorRange.md) - 获取动态输入Tensor范围
- [GetDynamicOutputDesc](references/GetDynamicOutputDesc.md) - 获取动态输出描述
- [GetDynamicOutputNum](references/GetDynamicOutputNum.md) - 获取动态输出数量
- [GetDynamicSubgraph](references/GetDynamicSubgraph.md) - 获取动态子图
- [GetDynamicSubgraphBuilder](references/GetDynamicSubgraphBuilder.md) - 获取动态子图构建器
- [GetOutputDesc](references/GetOutputDesc.md) - 获取输出描述
- [GetOutputDesc-1](references/GetOutputDesc-1.md) - 获取输出描述（重载）
- [GetOutputAttr](references/GetOutputAttr.md) - 获取输出属性
- [GetOutputDataType](references/GetOutputDataType.md) - 获取输出数据类型
- [GetOutputHandleShapesAndTypes](references/GetOutputHandleShapesAndTypes.md) - 获取输出Handle的Shape和类型
- [GetOutputInstanceInfo](references/GetOutputInstanceInfo.md) - 获取输出实例信息
- [GetOutputShape](references/GetOutputShape.md) - 获取输出Shape
- [GetOutputShape-1](references/GetOutputShape-1.md) - 获取输出Shape（重载）
- [GetOutputShapeRange](references/GetOutputShapeRange.md) - 获取输出Shape范围
- [GetOutputTdInfo](references/GetOutputTdInfo.md) - 获取输出TdInfo
- [GetOutputsNum](references/GetOutputsNum.md) - 获取输出数量
- [GetOutputsSize](references/GetOutputsSize.md) - 获取输出大小
- [GetComputeNodeInfo](references/GetComputeNodeInfo.md) - 获取计算节点信息
- [GetComputeNodeInputNum](references/GetComputeNodeInputNum.md) - 获取计算节点输入数量
- [GetComputeNodeOutputNum](references/GetComputeNodeOutputNum.md) - 获取计算节点输出数量
- [GetConstData](references/GetConstData.md) - 获取常量数据
- [GetSubgraph](references/GetSubgraph.md) - 获取子图
- [GetSubgraphBuilder](references/GetSubgraphBuilder.md) - 获取子图构建器
- [GetSubgraphNames](references/GetSubgraphNames.md) - 获取子图名称
- [GetSubgraphNamesCount](references/GetSubgraphNamesCount.md) - 获取子图名称数量
- [GetTensor](references/GetTensor.md) - 获取Tensor
- [GetTensorC](references/GetTensorC.md) - 获取Tensor C
- [GetTensorData](references/GetTensorData.md) - 获取Tensor数据
- [GetTensorDesc](references/GetTensorDesc.md) - 获取Tensor描述
- [GetValue](references/GetValue.md) - 获取值
- [GetWithOffset](references/GetWithOffset.md) - 带偏移获取
- [GetWorkspaceNum](references/GetWorkspaceNum.md) - 获取工作空间数量
- [GetWorkspaceSizes](references/GetWorkspaceSizes.md) - 获取工作空间大小
- [GetFusionParseParamFn](references/GetFusionParseParamFn.md) - 获取融合解析参数函数
- [GetFusionParseParamByOpFn](references/GetFusionParseParamByOpFn.md) - 获取按算子融合解析参数函数
- [GetParseOpToGraphFn](references/GetParseOpToGraphFn.md) - 获取解析算子到图函数
- [GetParseParamFn](references/GetParseParamFn.md) - 获取解析参数函数
- [GetParseParamByOperatorFn](references/GetParseParamByOperatorFn.md) - 获取按算子解析参数函数
- [GetParseSubgraphPostFn](references/GetParseSubgraphPostFn.md) - 获取解析子图后处理函数

### GE图操作API（Set系列）

- [SetAddr](references/SetAddr.md) - 设置地址
- [SetAttr](references/SetAttr.md) - 设置属性
- [SetBlockDim](references/SetBlockDim.md) - 设置Block维度
- [SetConstData](references/SetConstData.md) - 设置常量数据
- [SetDataType](references/SetDataType.md) - 设置数据类型
- [SetDataType-1](references/SetDataType-1.md) - 设置数据类型（重载）
- [SetDataType-2](references/SetDataType-2.md) - 设置数据类型（重载）
- [SetDataType-3](references/SetDataType-3.md) - 设置数据类型（重载）
- [SetDim](references/SetDim.md) - 设置维度
- [SetDim-1](references/SetDim-1.md) - 设置维度（重载）
- [SetDimNum](references/SetDimNum.md) - 设置维度数量
- [SetExpandDimsRule](references/SetExpandDimsRule.md) - 设置扩展维度规则
- [SetExpandDimsRule-1](references/SetExpandDimsRule-1.md) - 设置扩展维度规则（重载）
- [SetExpandDimsType](references/SetExpandDimsType.md) - 设置扩展维度类型
- [SetExpandDimsType-1](references/SetExpandDimsType-1.md) - 设置扩展维度类型（重载）
- [SetExpandDimsType-2](references/SetExpandDimsType-2.md) - 设置扩展维度类型（重载）
- [SetExpandIndex](references/SetExpandIndex.md) - 设置扩展索引
- [SetFormat](references/SetFormat.md) - 设置格式
- [SetFormat-1](references/SetFormat-1.md) - 设置格式（重载）
- [SetInferDataType](references/SetInferDataType.md) - 设置推理数据类型
- [SetInferenceContext](references/SetInferenceContext.md) - 设置推理上下文
- [SetInferShape](references/SetInferShape.md) - 设置推理Shape
- [SetInput](references/SetInput.md) - 设置输入
- [SetInputAttr](references/SetInputAttr.md) - 设置输入属性
- [SetInputHandleShapesAndTypes](references/SetInputHandleShapesAndTypes.md) - 设置输入Handle的Shape和类型
- [SetMarks](references/SetMarks.md) - 设置标记
- [SetMax](references/SetMax.md) - 设置最大值
- [SetMin](references/SetMin.md) - 设置最小值
- [SetName](references/SetName.md) - 设置名称
- [SetNodeName](references/SetNodeName.md) - 设置节点名称
- [SetNodeType](references/SetNodeType.md) - 设置节点类型
- [SetOriginFormat](references/SetOriginFormat.md) - 设置原始格式
- [SetOriginFormat-1](references/SetOriginFormat-1.md) - 设置原始格式（重载）
- [SetOriginFormat-2](references/SetOriginFormat-2.md) - 设置原始格式（重载）
- [SetOriginFormat-3](references/SetOriginFormat-3.md) - 设置原始格式（重载）
- [SetOriginFormat-4](references/SetOriginFormat-4.md) - 设置原始格式（重载）
- [SetOriginShape](references/SetOriginShape.md) - 设置原始Shape
- [SetOriginShapeDim](references/SetOriginShapeDim.md) - 设置原始Shape维度
- [SetOriginShapeDimNum](references/SetOriginShapeDimNum.md) - 设置原始Shape维度数量
- [SetOutputAttr](references/SetOutputAttr.md) - 设置输出属性
- [SetOutputDataType](references/SetOutputDataType.md) - 设置输出数据类型
- [SetOutputHandleShapesAndTypes](references/SetOutputHandleShapesAndTypes.md) - 设置输出Handle的Shape和类型
- [SetPlacement](references/SetPlacement.md) - 设置Placement
- [SetPlacement-1](references/SetPlacement-1.md) - 设置Placement（重载）
- [SetPlacement-2](references/SetPlacement-2.md) - 设置Placement（重载）
- [SetPlacement-3](references/SetPlacement-3.md) - 设置Placement（重载）
- [SetRealDimCnt](references/SetRealDimCnt.md) - 设置实际维度数
- [SetResourceContext](references/SetResourceContext.md) - 设置资源上下文
- [SetScalar](references/SetScalar.md) - 设置标量
- [SetShape](references/SetShape.md) - 设置Shape
- [SetShape-1](references/SetShape-1.md) - 设置Shape（重载）
- [SetShapeDim](references/SetShapeDim.md) - 设置Shape维度
- [SetShapeDimNum](references/SetShapeDimNum.md) - 设置Shape维度数量
- [SetShapeRange](references/SetShapeRange.md) - 设置Shape范围
- [SetSize](references/SetSize.md) - 设置大小
- [SetSize-1](references/SetSize-1.md) - 设置大小（重载）
- [SetSize-2](references/SetSize-2.md) - 设置大小（重载）
- [SetSize-3](references/SetSize-3.md) - 设置大小（重载）
- [SetSize-4](references/SetSize-4.md) - 设置大小（重载）
- [SetStorageFormat](references/SetStorageFormat.md) - 设置存储格式
- [SetStorageFormat-1](references/SetStorageFormat-1.md) - 设置存储格式（重载）
- [SetStorageFormat-2](references/SetStorageFormat-2.md) - 设置存储格式（重载）
- [SetSubgraphBuilder](references/SetSubgraphBuilder.md) - 设置子图构建器
- [SetType](references/SetType.md) - 设置类型
- [SetUnknownDimNumShape](references/SetUnknownDimNumShape.md) - 设置未知维度数Shape
- [UpdateInputDesc](references/UpdateInputDesc.md) - 更新输入描述
- [UpdateOutputDesc](references/UpdateOutputDesc.md) - 更新输出描述
- [UpdateDynamicInputDesc](references/UpdateDynamicInputDesc.md) - 更新动态输入描述
- [UpdateDynamicOutputDesc](references/UpdateDynamicOutputDesc.md) - 更新动态输出描述
- [MutableAttrs](references/MutableAttrs.md) - 可变属性
- [MutableData](references/MutableData.md) - 可变数据
- [MutableData-1](references/MutableData-1.md) - 可变数据（重载）
- [MutableExpandDimsType](references/MutableExpandDimsType.md) - 可变扩展维度类型
- [MutableFormat](references/MutableFormat.md) - 可变格式
- [MutableInputInstanceInfo](references/MutableInputInstanceInfo.md) - 可变输入实例信息
- [MutableInputTdInfo](references/MutableInputTdInfo.md) - 可变输入TdInfo
- [MutableOriginShape](references/MutableOriginShape.md) - 可变原始Shape
- [MutableOriginShape-1](references/MutableOriginShape-1.md) - 可变原始Shape（重载）
- [MutableOutputInstanceInfo](references/MutableOutputInstanceInfo.md) - 可变输出实例信息
- [MutableOutputTdInfo](references/MutableOutputTdInfo.md) - 可变输出TdInfo
- [MutableStorageShape](references/MutableStorageShape.md) - 可变存储Shape
- [MutableStorageShape-1](references/MutableStorageShape-1.md) - 可变存储Shape（重载）
- [MutableTensorData](references/MutableTensorData.md) - 可变Tensor数据

### 算子开发

- [算子实现概述](references/算子实现概述.md) - 算子实现方式总览
- [算子原型定义实现](references/算子原型定义实现.md) - 算子原型定义说明
- [工程化算子开发概述](references/工程化算子开发概述.md) - 工程化算子开发流程
- [原型定义接口（REG_OP）](references/原型定义接口（REG_OP）.md) - REG_OP算子注册接口
- [原型定义衍生接口说明](references/原型定义衍生接口说明.md) - 原型定义衍生接口
- [原型注册接口(OP_ADD)](references/原型注册接口(OP_ADD).md) - OP_ADD注册接口
- [算子入图概述](references/算子入图概述.md) - 算子入图说明
- [算子编译迁移指导](references/算子编译迁移指导.md) - 算子编译迁移指导
- [算子调试概述](references/算子调试概述.md) - 算子调试方法说明
- [算子开发常见问题](references/算子开发常见问题.md) - 算子开发FAQ
- [算子工程编译](references/算子工程编译.md) - 算子工程编译指导
- [算子工程创建工具参数说明](references/算子工程创建工具参数说明.md) - 算子工程创建工具
- [算子json配置模板获取](references/算子json配置模板获取.md) - 算子JSON配置模板
- [算子json配置文件样例](references/算子json配置文件样例.md) - 算子JSON配置样例
- [params归一格式的算子json配置](references/params归一格式的算子json配置.md) - 归一格式JSON配置
- [固定输入_输出顺序的算子json配置](references/固定输入_输出顺序的算子json配置.md) - 固定IO顺序JSON配置
- [创建算子工程](references/创建算子工程.md) - 创建算子工程步骤
- [Kernel侧算子实现](references/Kernel侧算子实现.md) - Kernel侧算子开发
- [算子包安装](references/算子包安装.md) - 算子包安装指导
- [支持的算子](references/支持的算子.md) - 支持的算子列表
- [FusionParseParamsFn](references/FusionParseParamsFn.md) - 融合解析参数函数
- [FusionParseParamsFn（Overload）](references/FusionParseParamsFn（Overload）.md) - 融合解析参数函数（重载）
- [AI框架算子适配概述](references/AI框架算子适配概述.md) - AI框架算子适配说明
- [配置项目NAPI](references/配置项目NAPI.md) - 项目NAPI配置

### 推理与Shape推导

- [InferShape](references/InferShape.md) - Shape推导
- [InferShapeAndType](references/InferShapeAndType.md) - Shape和类型推导
- [InferShapeRange](references/InferShapeRange.md) - Shape范围推导
- [InferDataType](references/InferDataType.md) - 数据类型推导
- [InferOutDataTypeSameWithFirstInput](references/InferOutDataTypeSameWithFirstInput.md) - 输出类型与首个输入一致推导
- [InferFormatFuncRegister](references/InferFormatFuncRegister.md) - 格式推导函数注册
- [InferShapeFuncRegister](references/InferShapeFuncRegister.md) - Shape推导函数注册
- [InferValueRangeFuncRegister](references/InferValueRangeFuncRegister.md) - 值范围推导函数注册
- [BROADCAST_INFER](references/BROADCAST_INFER.md) - 广播推导宏
- [ELMTWISE_INFER_SHAPEANDTYPE](references/ELMTWISE_INFER_SHAPEANDTYPE.md) - 逐元素推导宏
- [COMMON_INFER_FUNC_REG](references/COMMON_INFER_FUNC_REG.md) - 通用推导函数注册宏
- [DECLARE_ERRORNO](references/DECLARE_ERRORNO.md) - 错误号声明宏
- [IMPLEMT_COMMON_INFERFUNC](references/IMPLEMT_COMMON_INFERFUNC.md) - 实现通用推导函数宏
- [IMPLEMT_INFERFORMAT_FUNC](references/IMPLEMT_INFERFORMAT_FUNC.md) - 实现格式推导函数宏
- [IMPLEMT_INFERFUNC](references/IMPLEMT_INFERFUNC.md) - 实现推导函数宏
- [IMPLEMT_VERIFIER](references/IMPLEMT_VERIFIER.md) - 实现校验函数宏
- [INFER_FORMAT_FUNC_REG](references/INFER_FORMAT_FUNC_REG.md) - 格式推导注册宏
- [INFER_FUNC_REG](references/INFER_FUNC_REG.md) - 推导函数注册宏
- [VERIFY_FUNC_REG](references/VERIFY_FUNC_REG.md) - 校验函数注册宏
- [VerifyAllAttr](references/VerifyAllAttr.md) - 校验所有属性
- [VerifyFuncRegister](references/VerifyFuncRegister.md) - 校验函数注册
- [OutputShapeDependOnCompute](references/OutputShapeDependOnCompute.md) - 输出Shape依赖计算
- [ShapeInfo](references/ShapeInfo.md) - Shape信息
- [TensorDescInfo](references/TensorDescInfo.md) - Tensor描述信息
- [TensorPlacement](references/TensorPlacement.md) - Tensor位置
- [TensorPlacementUtils](references/TensorPlacementUtils.md) - Tensor位置工具
- [TensorType](references/TensorType.md) - Tensor类型
- [ListTensorType](references/ListTensorType.md) - Tensor类型列表
- [ParamType](references/ParamType.md) - 参数类型
- [OpAttrDef](references/OpAttrDef.md) - 算子属性定义
- [Input](references/Input.md) - 输入定义
- [Output](references/Output.md) - 输出定义
- [OpExecuteFunc](references/OpExecuteFunc.md) - 算子执行函数
- [OpReceiver](references/OpReceiver.md) - 算子接收器
- [OperatorCreatorRegister](references/OperatorCreatorRegister.md) - 算子创建注册
- [PrivateAttr](references/PrivateAttr.md) - 私有属性
- [OriginOpType](references/OriginOpType.md) - 原始算子类型
- [FrameworkType](references/FrameworkType.md) - 框架类型
- [ImplyType](references/ImplyType.md) - 实现类型
- [SubgraphCountRegister](references/SubgraphCountRegister.md) - 子图数量注册
- [ParseParamsFn](references/ParseParamsFn.md) - 解析参数函数
- [ParseParamsByOperatorFn](references/ParseParamsByOperatorFn.md) - 按算子解析参数函数
- [ParseOpToGraphFn](references/ParseOpToGraphFn.md) - 解析算子到图函数
- [ParseSubgraphPostFn](references/ParseSubgraphPostFn.md) - 解析子图后处理函数
- [ge__graphStatus](references/ge__graphStatus.md) - 图状态
- [REGISTER_CUSTOM_OP宏](references/REGISTER_CUSTOM_OP宏.md) - 注册自定义算子宏
- [TryGetInputDesc](references/TryGetInputDesc.md) - 尝试获取输入描述
- [Attr](references/Attr.md) - 属性操作

### 模型转换与部署

- [AIPP参数](references/AIPP参数.md) - AIPP预处理参数说明
- [AIPP部署](references/AIPP部署.md) - AIPP端侧部署指导
- [OMG参数](references/OMG参数.md) - OMG离线模型转换参数
- [ONNX框架](references/ONNX框架.md) - ONNX框架适配说明
- [模型转换AIPP配置文件说明](references/模型转换AIPP配置文件说明.md) - AIPP配置文件说明
- [模型转换前准备](references/模型转换前准备.md) - 模型转换准备工作
- [模型转换示例](references/模型转换示例.md) - 模型转换示例
- [模型推理](references/模型推理.md) - 模型推理流程
- [集成模型](references/集成模型.md) - 模型集成指导
- [单算子应用](references/单算子应用.md) - 单算子调用
- [图编译和图执行](references/图编译和图执行.md) - 图编译执行流程
- [部署全流程](references/部署全流程.md) - 端侧部署全流程
- [异构](references/异构.md) - NPU/CPU异构调度
- [可变data_type](references/可变data_type.md) - 可变输入输出数据类型

### 模型优化

- [Model Zoo](references/Model Zoo.md) - 模型库和工具包
- [模型轻量化示例](references/模型轻量化示例.md) - 模型轻量化示例
- [模型收益](references/模型收益.md) - 模型优化收益分析
- [LLM模型一站式量化](references/LLM模型一站式量化.md) - 大模型一站式量化
- [无训练量化](references/无训练量化.md) - 无训练量化
- [插件式量化](references/插件式量化.md) - 插件式量化
- [插件式量化-1](references/插件式量化-1.md) - 插件式量化（补充）
- [量化基模外挂LoRA微调](references/量化基模外挂LoRA微调.md) - 量化基模LoRA微调
- [网络结构搜索训练](references/网络结构搜索训练.md) - 网络结构搜索

### 调试与工具

- [可视化工具](references/可视化工具.md) - 可视化调试工具
- [维测调优](references/维测调优.md) - 维测调优方法
- [精度比对结果输出样例](references/精度比对结果输出样例.md) - 精度比对样例
- [输入数据和标杆数据准备](references/输入数据和标杆数据准备.md) - 调测数据准备
- [数据生成脚本适配样例](references/数据生成脚本适配样例.md) - 数据生成脚本
- [同源算子调测样例](references/同源算子调测样例.md) - 同源算子调测

### 构造函数与运算符重载

- [构造函数](references/构造函数.md) - 构造函数
- [构造函数-1](references/构造函数-1.md) - 构造函数（重载）
- [构造函数-2](references/构造函数-2.md) - 构造函数（重载）
- [构造函数-3](references/构造函数-3.md) - 构造函数（重载）
- [构造函数-4](references/构造函数-4.md) - 构造函数（重载）
- [构造函数-5](references/构造函数-5.md) - 构造函数（重载）
- [构造函数-6](references/构造函数-6.md) - 构造函数（重载）
- [构造函数-7](references/构造函数-7.md) - 构造函数（重载）
- [构造函数-8](references/构造函数-8.md) - 构造函数（重载）
- [构造函数-9](references/构造函数-9.md) - 构造函数（重载）
- [构造函数-10](references/构造函数-10.md) - 构造函数（重载）
- [构造函数-11](references/构造函数-11.md) - 构造函数（重载）
- [构造函数-12](references/构造函数-12.md) - 构造函数（重载）
- [构造函数-13](references/构造函数-13.md) - 构造函数（重载）
- [构造函数-14](references/构造函数-14.md) - 构造函数（重载）
- [构造函数-15](references/构造函数-15.md) - 构造函数（重载）
- [构造函数和析构函数](references/构造函数和析构函数.md) - 构造与析构函数
- [构造函数和析构函数-1](references/构造函数和析构函数-1.md) - 构造与析构函数（重载）
- [构造函数和析构函数-2](references/构造函数和析构函数-2.md) - 构造与析构函数（重载）
- [构造函数和析构函数-3](references/构造函数和析构函数-3.md) - 构造与析构函数（重载）
- [构造函数和析构函数-4](references/构造函数和析构函数-4.md) - 构造与析构函数（重载）
- [构造函数和析构函数-5](references/构造函数和析构函数-5.md) - 构造与析构函数（重载）
- [构造函数和析构函数-6](references/构造函数和析构函数-6.md) - 构造与析构函数（重载）
- [构造函数和析构函数-7](references/构造函数和析构函数-7.md) - 构造与析构函数（重载）
- [构造函数和析构函数-8](references/构造函数和析构函数-8.md) - 构造与析构函数（重载）
- [构造函数和析构函数-9](references/构造函数和析构函数-9.md) - 构造与析构函数（重载）
- [构造函数和析构函数-10](references/构造函数和析构函数-10.md) - 构造与析构函数（重载）
- [构造函数和析构函数-11](references/构造函数和析构函数-11.md) - 构造与析构函数（重载）
- [构造函数与析构函数](references/构造函数与析构函数.md) - 构造与析构函数
- [构造和析构函数](references/构造和析构函数.md) - 构造和析构函数
- [关系符重载](references/关系符重载.md) - 关系运算符重载
- [operator!=](references/operator!=.md) - 不等于运算符
- [operator!=-1](references/operator!=-1.md) - 不等于运算符（重载）
- [operator!=-2](references/operator!=-2.md) - 不等于运算符（重载）
- [operator==](references/operator==.md) - 等于运算符
- [operator==-1](references/operator==-1.md) - 等于运算符（重载）
- [operator==-2](references/operator==-2.md) - 等于运算符（重载）
- [operator==-3](references/operator==-3.md) - 等于运算符（重载）
- [operator==-4](references/operator==-4.md) - 等于运算符（重载）
- [operator](references/operator.md) - 运算符
- [operator-1](references/operator-1.md) - 运算符（重载）

### 常见问题

- [判断模型能否在手机上运行？](references/判断模型能否在手机上运行？.md) - 模型运行兼容性判断
- [推理函数支持的数据格式有哪些？](references/推理函数支持的数据格式有哪些？.md) - 推理数据格式支持
- [算法在设计模型时，如何确认哪些算子在CANN上性能较优？](references/算法在设计模型时，如何确认哪些算子在CANN上性能较优？.md) - 算子性能优化指导
- [如何处理OMG离线模型输出算子类型错误？](references/如何处理OMG离线模型输出算子类型错误？.md) - OMG模型错误处理
- [如何申请workspace作为临时内存](references/如何申请workspace作为临时内存.md) - Workspace临时内存申请
- [如何升级工程到最新版本](references/如何升级工程到最新版本.md) - 工程版本升级指导
- [如何使用double buffer优化性能](references/如何使用double buffer优化性能.md) - Double Buffer性能优化
- [昇腾和麒麟同代AI处理器的映射关系](references/昇腾和麒麟同代AI处理器的映射关系.md) - 昇腾与麒麟处理器映射关系
