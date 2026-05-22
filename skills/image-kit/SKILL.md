---
name: image-kit
description: Image Kit（图片处理服务）为HarmonyOS应用提供全面的图片处理能力，包括图片解码、编码、编辑、EXIF元数据处理、HDR转换和AI超分辨率等。
---

## 功能说明

Image Kit（图片处理服务）为 HarmonyOS 开发者提供全面的图片处理能力，涵盖图片解码、编码、编辑、元数据处理和图片接收等功能。开发者可以使用 Image Kit 对 HEIF、JPEG、PNG、WebP 等主流图片格式进行编解码操作，并支持 HDR 图片处理和 AI 超分辨率等高级功能。

Image Kit 提供了 ArkTS 和 C/C++ 两套 API 接口。ArkTS 接口通过 ImageSource、ImagePacker、PixelMap、ImageReceiver 等组件完成图片处理全流程；C/C++ 接口提供了不依赖 JS 对象的 Image_NativeModule，支持多图对象编解码等新特性，推荐开发者在 C/C++ 场景下使用。

Image Kit 还提供丰富的图片编辑和处理能力，包括图像变换（裁剪、缩放、旋转、翻转）、位图操作（像素读写和区域处理）、滤镜效果（通过 ImageEffect）、EXIF 元数据读写、色彩空间转换、HDR 单双层转换、以及通过 VideoProcessingEngine 实现的 AI 超分辨率等。图片接收能力可配合相机预览流二次处理使用。

## 使用场景

当您的应用需要对图片进行解码显示、编码保存、格式转换等基础操作时，可使用 Image Kit 的编解码能力。当需要对图片进行裁剪、缩放、旋转等变换操作，或需要读写像素数据进行自定义处理时，可使用 PixelMap 或 Image_NativeModule 的位图操作能力。

当您需要处理 HDR 图片（单双层转换）、添加滤镜效果、读写图片 EXIF 元数据，或需要使用 AI 超分辨率提升图片清晰度时，也可以使用本 Kit 提供的相关高级能力。

## 典型场景

- 如何使用ImageSource完成图片解码并获取PixelMap用于显示？
- 如何使用ImagePacker将PixelMap编码为指定格式的图片文件？
- 如何使用PixelMap完成图片裁剪、缩放、旋转等图像变换操作？
- 如何使用C/C++的Image_NativeModule进行图片编解码？
- 如何使用ImageEffect为图片添加滤镜效果？
- 如何读写图片的EXIF元数据（如拍摄参数、GPS信息等）？
- 如何实现HDR图片的单层与双层格式转换？
- 如何使用VideoProcessingEngine进行AI超分辨率图片处理？
- 如何使用ImageReceiver接收相机预览流的图片数据？
- 如何处理HEIF格式的图片？图片解码时如何进行内存优化？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [Image Kit简介](references/Image Kit简介.md) - Image Kit图片处理服务的功能介绍、基础概念和使用方式说明

### 图片解码

- [图片解码](references/图片解码.md) - 图片解码的基础开发指导
- [使用ImageSource完成图片解码](references/使用ImageSource完成图片解码.md) - 使用ArkTS ImageSource进行图片解码
- [使用ImageSource完成多图对象解码](references/使用ImageSource完成多图对象解码.md) - 使用ArkTS ImageSource进行多图对象解码
- [使用Image_NativeModule完成图片解码](references/使用Image_NativeModule完成图片解码.md) - 使用C/C++ Image_NativeModule进行图片解码
- [使用Image_NativeModule完成多图对象解码](references/使用Image_NativeModule完成多图对象解码.md) - 使用C/C++ Image_NativeModule进行多图对象解码
- [图片解码内存优化(ArkTS)](references/图片解码内存优化(ArkTS).md) - ArkTS图片解码的内存优化方法
- [图片解码内存优化(C/C++)](references/图片解码内存优化(C_C++).md) - C/C++图片解码的内存优化方法

### 图片编码

- [图片编码](references/图片编码.md) - 图片编码的基础开发指导
- [使用ImagePacker完成图片编码](references/使用ImagePacker完成图片编码.md) - 使用ArkTS ImagePacker进行图片编码
- [使用ImagePacker完成多图对象编码](references/使用ImagePacker完成多图对象编码.md) - 使用ArkTS ImagePacker进行多图对象编码
- [使用Image_NativeModule完成图片编码](references/使用Image_NativeModule完成图片编码.md) - 使用C/C++ Image_NativeModule进行图片编码
- [使用Image_NativeModule完成多图对象编码](references/使用Image_NativeModule完成多图对象编码.md) - 使用C/C++ Image_NativeModule进行多图对象编码

### 图片编辑与处理

- [图像变换](references/图像变换.md) - 图像变换基础开发指导
- [使用PixelMap完成图像变换](references/使用PixelMap完成图像变换.md) - 使用PixelMap实现裁剪、缩放、旋转等图像变换
- [位图操作](references/位图操作.md) - 位图操作基础开发指导
- [使用PixelMap完成位图操作](references/使用PixelMap完成位图操作.md) - 使用PixelMap进行像素读写和区域处理
- [使用Image_NativeModule完成位图操作](references/使用Image_NativeModule完成位图操作.md) - 使用C/C++接口进行位图操作
- [使用ImageEffect编辑图片](references/使用ImageEffect编辑图片.md) - 使用ImageEffect为图片添加滤镜效果
- [编辑图片Exif信息](references/编辑图片Exif信息.md) - ArkTS读写图片EXIF元数据
- [使用Image_NativeModule编辑图片Exif信息](references/使用Image_NativeModule编辑图片Exif信息.md) - C/C++读写图片EXIF元数据

### 图片接收

- [图片接收](references/图片接收.md) - 图片接收基础开发指导
- [使用ImageReceiver完成图片接收](references/使用ImageReceiver完成图片接收.md) - 使用ArkTS ImageReceiver接收图片数据
- [使用Image_NativeModule完成图片接收](references/使用Image_NativeModule完成图片接收.md) - 使用C/C++接口接收图片数据

### HDR与色彩处理

- [图片色彩空间转换](references/图片色彩空间转换.md) - 图片色彩空间转换开发指导
- [单层HDR图片转换双层](references/单层HDR图片转换双层.md) - 将单层HDR图片转换为双层HDR图片
- [双层HDR图片转换单层](references/双层HDR图片转换单层.md) - 将双层HDR图片转换单层HDR图片
- [图片动态元数据生成](references/图片动态元数据生成.md) - 图片动态元数据生成方法
- [图片缩放](references/图片缩放.md) - 图片缩放处理方法
- [使用VideoProcessingEngine完成图片超分](references/使用VideoProcessingEngine完成图片超分.md) - 使用AI超分辨率提升图片清晰度

### 常见问题与异常处理

- [如何获取图片的旋转角度信息](references/如何获取图片的旋转角度信息.md) - 获取图片旋转角度的方法
- [如何处理HEIF图片](references/如何处理HEIF图片.md) - HEIF格式图片处理方法
- [Image Kit异常处理](references/Image Kit异常处理.md) - Image Kit异常处理指南
- [Image Kit常见崩溃报错问题](references/Image Kit常见崩溃报错问题.md) - Image Kit常见崩溃和报错问题汇总
