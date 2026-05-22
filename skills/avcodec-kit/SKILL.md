---
name: avcodec-kit
description: AVCodec Kit提供音视频编解码、封装与解封装能力，支持硬件加速、HDR Vivid、Audio Vivid、可变帧率和时域可分层编码，适用于媒体应用开发。
---

## 功能说明

AVCodec Kit（音视频编解码服务）提供音视频编解码、媒体文件解析与封装等原子能力，基于性能考虑仅提供C接口。能力范围涵盖媒体数据输入（文件fd或流媒体url）、音频编码/解码、视频编码/解码、媒体文件解析（解封装）与封装。Kit支持H.264、H.265等硬件加速编解码，并具备系统内部数据零拷贝特性以提升性能。

音频编解码方面，支持异步和同步两种模式，将未压缩的PCM音频数据进行编码或将编码后的音频码流解码为PCM数据。视频编解码同样支持异步和同步两种模式，视频编码的输入和视频解码的输出支持Surface模式，通过回调函数通知应用数据处理情况。此外还支持创建视频解码器和NativeWindow初始化并行化优化，以及典型场景的视频编码参数配置。

高级编解码能力包括视频可变帧率编码、时域可分层视频编码、ROI（感兴趣区域）视频编码和B帧视频编码。Kit还支持HDR Vivid视频的播放与录制、HDR Vivid转SDR解码，以及Audio Vivid音频的解码、解封装与播放，满足从基础媒体播放到专业音视频处理的多种开发需求。

## 使用场景

当应用需要进行音视频编解码处理时，请使用AVCodec Kit。适用于音视频播放器、视频通话、音频录制、视频录制等场景。当需要将PCM音频编码为AAC等压缩格式，或将AAC等格式解码为PCM数据时，请使用音频编解码能力。当需要将视频原始数据编码为H.264/H.265格式，或将视频码流解码为可显示的图像数据时，请使用视频编解码能力。

当应用需要对媒体文件进行解封装（解析出音视频码流）或封装（将编码数据写入媒体文件）时，请使用媒体数据解析与封装能力。当需要实现HDR Vivid视频播放或录制、Audio Vivid音频处理时，请使用对应的高级编解码能力。当需要查询设备支持的编解码器能力时，请使用编解码能力查询接口。

## 典型场景

- 如何实现音频编码和音频解码（异步模式与同步模式）
- 如何实现视频编码和视频解码（Surface模式）
- 如何查询设备支持的编解码能力和编码格式
- 如何实现媒体文件的解封装（解析）和封装
- 如何配置视频编码参数以满足不同场景的需求
- 如何实现HDR Vivid视频的播放和录制
- 如何实现Audio Vivid音频的解码和播放
- 如何使用视频可变帧率、ROI编码和B帧编码等高级编码能力
- 如何优化视频解码器的创建与NativeWindow初始化并行性能

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### Kit简介与概述

- [AVCodec Kit简介](references/AVCodec Kit简介.md) - 介绍音视频编解码服务的能力范围、亮点特征和基础概念
- [AVCodec支持的格式](references/AVCodec支持的格式.md) - 列出AVCodec支持的所有编解码与封装格式

### 音频编解码

- [音频解码](references/音频解码.md) - 说明音频解码异步模式的开发指导
- [音频解码同步模式](references/音频解码同步模式.md) - 说明音频解码同步模式的开发指导
- [音频编码](references/音频编码.md) - 说明音频编码异步模式的开发指导
- [音频编码同步模式](references/音频编码同步模式.md) - 说明音频编码同步模式的开发指导

### 视频编解码

- [视频解码](references/视频解码.md) - 说明视频解码异步模式的开发指导
- [视频解码同步模式](references/视频解码同步模式.md) - 说明视频解码同步模式的开发指导
- [视频编码](references/视频编码.md) - 说明视频编码异步模式的开发指导
- [视频编码同步模式](references/视频编码同步模式.md) - 说明视频编码同步模式的开发指导
- [获取支持的编解码能力](references/获取支持的编解码能力.md) - 说明如何查询设备支持的编解码器能力
- [创建视频解码器和NativeWindow初始化并行](references/创建视频解码器和NativeWindow初始化并行.md) - 说明视频解码器创建与窗口初始化并行化优化的方法
- [典型场景的视频编码配置](references/典型场景的视频编码配置.md) - 提供常见视频编码场景的参数配置指导

### 高级编解码能力

- [视频可变帧率](references/视频可变帧率.md) - 说明视频可变帧率编码能力
- [时域可分层视频编码](references/时域可分层视频编码.md) - 说明时域可分层视频编码的开发指导
- [ROI视频编码](references/ROI视频编码.md) - 说明感兴趣区域视频编码能力
- [B帧视频编码](references/B帧视频编码.md) - 说明B帧视频编码的开发指导

### HDR Vivid与Audio Vivid

- [HDR Vivid视频播放](references/HDR Vivid视频播放.md) - 说明HDR Vivid视频播放的开发指导
- [HDR Vivid视频录制](references/HDR Vivid视频录制.md) - 说明HDR Vivid视频录制的开发指导
- [视频解码支持HDRVivid2SDR](references/视频解码支持HDRVivid2SDR.md) - 说明HDR Vivid转SDR解码能力
- [Audio Vivid能力介绍](references/Audio Vivid能力介绍.md) - 介绍Audio Vivid音频能力概述
- [Audio Vivid解码](references/Audio Vivid解码.md) - 说明Audio Vivid音频解码的开发指导
- [Audio Vivid解封装](references/Audio Vivid解封装.md) - 说明Audio Vivid音频解封装的开发指导
- [Audio Vivid播放](references/Audio Vivid播放.md) - 说明Audio Vivid音频播放的开发指导

### 媒体数据封装与解析

- [媒体数据解析](references/媒体数据解析.md) - 说明媒体文件解封装（解析）的开发指导
- [媒体数据封装](references/媒体数据封装.md) - 说明媒体文件封装的开发指导
