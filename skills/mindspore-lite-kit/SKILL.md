---
name: mindspore-lite-kit
description: 轻量化端侧AI引擎，支持模型推理和训练，兼容TensorFlow Lite、Caffe、ONNX等多种框架模型转换，通过CPU和NNRt实现硬件加速，提供ArkTS和Native C/C++开发接口。
---

## 功能说明

MindSpore Lite Kit是HarmonyOS内置的轻量化AI引擎，面向全场景构建支持多处理器架构的开放AI架构，为开发者提供端到端的AI模型推理和训练解决方案。该Kit具有更优性能（高效内核算法和汇编级优化，支持CPU、NNRt专用芯片高性能推理）、轻量化（支持模型量化压缩，模型更小跑得更快）、全场景支持（适配多种软硬件智能设备）和高效部署（统一训练和推理IR）等优势。

MindSpore Lite使用.ms格式模型进行推理，支持将MindSpore、TensorFlow Lite、Caffe、ONNX等多种第三方框架模型通过模型转换工具转换为.ms格式。开发流程分为模型转换和模型部署两个阶段：模型转换阶段使用转换工具将第三方模型转为.ms模型；模型部署阶段通过运行时接口创建上下文、加载模型、设置输入数据、执行推理或训练并读取输出。已在图像分类、目标识别、人脸识别、文字识别、语音识别等应用中广泛使用。

在开发方式上，MindSpore Lite提供两种途径：一是使用ArkTS API直接在UI代码中加载模型并进行推理，适合快速验证效果；二是使用Native C/C++ API将算法模型封装成动态库，通过N-API封装成ArkTS接口供UI调用，适合生产级应用。MindSpore Lite与Neural Network Runtime Kit共享同一份模型图格式（MindIR），在NNRt上加载模型比其他AI推理框架更高效，还支持CPU/GPU与NNRt之间的模型异构推理功能。

## 使用场景

当您需要在HarmonyOS设备上进行端侧AI模型推理或训练时，应使用MindSpore Lite Kit。典型场景包括：图像分类（判断图像所属类别）、目标检测（检测并标识图像中的对象）、图像分割（检测像素级目标位置）、人脸识别、文字识别、语音识别等计算机视觉和自然语言处理应用。

当您需要将已有的TensorFlow、Caffe、ONNX等框架训练好的模型部署到HarmonyOS设备上运行，或者需要在端侧进行模型微调和增量训练时，也应使用MindSpore Lite Kit。

## 典型场景

- 如何将TensorFlow Lite、Caffe、ONNX等第三方框架模型转换为.ms格式？
- 如何使用C/C++接口加载.ms模型并进行推理？
- 如何使用ArkTS接口在UI代码中直接加载模型并推理？
- 如何使用MindSpore Lite实现图像分类应用（判断图像所属类别）？
- 如何使用MindSpore Lite实现语音识别应用？
- 如何在端侧进行模型训练（微调和增量训练）？
- 如何利用NNRt专用芯片加速模型推理？
- 如何实现CPU/GPU与NNRt之间的模型异构推理？
- MindSpore Lite Kit支持哪些CPU后端算子？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [MindSpore Lite Kit简介](references/MindSpore Lite Kit简介.md) - MindSpore Lite的使用场景、优势、开发流程和与其他Kit的关系
- [MindSpore Lite Kit算子支持列表](references/MindSpore Lite Kit算子支持列表.md) - MindSpore Lite Kit支持的CPU后端算子列表及与ONNX算子的对应关系

### 模型转换

- [使用MindSpore Lite进行模型转换](references/使用MindSpore Lite进行模型转换.md) - 将第三方框架模型转换为.ms格式的模型转换工具使用指南

### 模型推理

- [使用MindSpore Lite进行模型推理 (C/C++)](references/使用MindSpore Lite进行模型推理 (C_C++).md) - 使用C/C++接口进行模型推理的通用开发流程
- [使用MindSpore Lite实现图像分类（C/C++）](references/使用MindSpore Lite实现图像分类（C_C++）.md) - 使用C/C++接口实现图像分类应用的完整示例
- [使用MindSpore Lite实现图像分类（ArkTS）](references/使用MindSpore Lite实现图像分类（ArkTS）.md) - 使用ArkTS接口实现图像分类应用的完整示例
- [使用MindSpore Lite实现语音识别（C/C++）](references/使用MindSpore Lite实现语音识别（C_C++）.md) - 使用C/C++接口实现语音识别应用的完整示例

### 模型训练

- [使用MindSpore Lite进行端侧训练 (C/C++)](references/使用MindSpore Lite进行端侧训练 (C_C++).md) - 使用C/C++接口在端侧进行模型训练的完整流程
