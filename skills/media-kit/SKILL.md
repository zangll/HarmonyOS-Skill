---
name: media-kit
description: 综合媒体服务，通过轻量媒体引擎提供音视频播放、录制、屏幕录制、转码、元数据提取、缩略图生成和HDR视频处理能力，同时支持ArkTS和C/C++接口。
---

## 功能说明

Media Kit（媒体服务）用于开发音视频播放或录制的各类功能，是HarmonyOS音视频开发的核心服务。该Kit使用轻量媒体引擎，支持pipeline灵活拼装和插件化扩展，提供AVPlayer（音视频播放）、SoundPool（短音频低时延播放）、AVRecorder（音视频录制）、AVScreenCapture（屏幕录制）、AVMetadataExtractor（元数据获取）、AVImageGenerator（视频缩略图提取）、AVTranscoder（视频转码）等核心模块。

在播放能力方面，AVPlayer提供功能完善的一体化播放能力，支持本地文件播放（file descriptor）、网络点播（http/https/hls/dash）和网络直播（hls/http-flv），支持m4a/aac/mp3/ogg/wav/flac等音频格式和mp4/mkv/mpeg-ts等视频容器格式，同时支持HDR Vivid视频播放和外挂字幕。SoundPool针对短音效场景提供一次加载、多次低时延播放能力。LPP播放器提供低功耗视频播放方案。在录制能力方面，AVRecorder支持音频和视频的录制功能，支持多种编码格式和容器格式。

在处理能力方面，AVScreenCapture支持屏幕录制（包括矩形区域录制）、AVTranscoder支持视频转码（含异步线程执行）、AVMetadataExtractor支持从媒体资源提取元数据、AVImageGenerator支持获取指定时间的视频帧。此外还提供视频色彩空间转换（HDR2SDR/SDR2HDR）、视频缩放（清晰度增强）、HDRVivid动态元数据生成等高级视频处理能力。Media Kit同时提供ArkTS和C/C++两种开发接口。

## 使用场景

当您的应用需要开发任何音视频相关功能时，应使用Media Kit。具体场景包括：音乐播放器、视频播放器、流媒体直播应用、音视频录制应用、屏幕录制工具、视频转码工具等。如果您需要实现HDR视频播放、低时延音效播放、视频缩略图提取、元数据解析、视频色彩空间转换等高级功能，也应使用Media Kit。

当您需要构建完整的音视频应用（如短视频应用、直播平台、音乐播放器、视频编辑器等）时，Media Kit提供了从播放、录制到转码处理的全链路能力支持。

## 典型场景

- 如何使用AVPlayer实现端到端的音频播放功能（本地文件、网络点播、直播）？
- 如何使用AVPlayer实现视频播放，包括HDR视频和外挂字幕？
- 如何使用SoundPool实现短音频（如相机快门音效、通知音效）的低时延播放？
- 如何使用AVRecorder录制音频或视频？
- 如何使用AVScreenCapture实现屏幕录制（包括矩形区域录制）？
- 如何使用AVTranscoder实现视频转码（含异步线程执行）？
- 如何从媒体资源中提取元数据信息（如时长、分辨率、编码格式等）？
- 如何获取视频指定时间点的缩略图或视频帧？
- 如何实现视频色彩空间转换（HDR2SDR/SDR2HDR）和视频缩放增强？
- 如何使用LPP低功耗播放器播放视频？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [Media Kit简介](references/Media Kit简介.md) - Media Kit的整体介绍、模块说明、亮点特征与开发说明

### 音视频播放（ArkTS）

- [使用AVPlayer播放音频(ArkTS)](references/使用AVPlayer播放音频(ArkTS).md) - 使用AVPlayer实现端到端音频播放的完整流程
- [使用AVPlayer播放视频(ArkTS)](references/使用AVPlayer播放视频(ArkTS).md) - 使用AVPlayer实现端到端视频播放的完整流程
- [使用AVPlayer播放流媒体(ArkTS)](references/使用AVPlayer播放流媒体(ArkTS).md) - 使用AVPlayer开发流媒体直播和点播功能
- [使用AVPlayer设置播放URL(ArkTS)](references/使用AVPlayer设置播放URL(ArkTS).md) - 不同场景下为AVPlayer设置播放URL的方法
- [使用AVPlayer添加视频外挂字幕(ArkTS)](references/使用AVPlayer添加视频外挂字幕(ArkTS).md) - 为视频播放添加外挂字幕功能的开发方法
- [使用SoundPool播放短音频(ArkTS)](references/使用SoundPool播放短音频(ArkTS).md) - 使用SoundPool实现低时延短音效播放的开发方法

### 音视频播放（C/C++）

- [使用AVPlayer播放音频(C/C++)](references/使用AVPlayer播放音频(C_C++).md) - 使用C/C++接口实现音频播放的开发流程
- [使用AVPlayer播放视频(C/C++)](references/使用AVPlayer播放视频(C_C++).md) - 使用C/C++接口实现视频播放的开发流程
- [使用LPP播放器播放视频 (C/C++)](references/使用LPP播放器播放视频 (C_C++).md) - 使用低功耗播放器实现视频播放的开发方法

### 音视频录制

- [使用AVRecorder录制音频(ArkTS)](references/使用AVRecorder录制音频(ArkTS).md) - 使用AVRecorder进行音频录制的ArkTS开发指导
- [使用AVRecorder录制视频(ArkTS)](references/使用AVRecorder录制视频(ArkTS).md) - 使用AVRecorder进行视频录制的ArkTS开发指导
- [使用AVRecorder录制音频(C/C++)](references/使用AVRecorder录制音频(C_C++).md) - 使用C/C++接口进行音频录制的开发流程
- [使用AVRecorder录制视频(C/C++)](references/使用AVRecorder录制视频(C_C++).md) - 使用C/C++接口进行视频录制的开发流程

### 屏幕录制

- [AVScreenCapture录屏基础流程](references/AVScreenCapture录屏基础流程.md) - 屏幕录制的基础开发流程与配置方法
- [AVScreenCapture录屏自定义场景](references/AVScreenCapture录屏自定义场景.md) - 录屏的高级配置，包括通话设置、B帧编码、旋转适配等
- [使用AVScreenCapture录屏写文件(C/C++)](references/使用AVScreenCapture录屏写文件(C_C++).md) - 使用C/C++接口将录屏数据写入文件的开发方法
- [使用AVScreenCaptureRecorder录屏写文件(ArkTS)](references/使用AVScreenCaptureRecorder录屏写文件(ArkTS).md) - 使用ArkTS接口进行录屏写文件的开发方法
- [屏幕录制支持矩形区域录制](references/屏幕录制支持矩形区域录制.md) - 设置矩形区域进行局部屏幕录制的开发方法
- [录屏常见问题](references/录屏常见问题.md) - 录屏过程中的常见问题与解决方法

### 视频转码

- [使用AVTranscoder实现视频转码(ArkTS)](references/使用AVTranscoder实现视频转码(ArkTS).md) - 使用ArkTS接口进行视频转码的开发方法
- [使用AVTranscoder实现视频转码(C/C++)](references/使用AVTranscoder实现视频转码(C_C++).md) - 使用C/C++接口进行视频转码的开发方法
- [创建异步线程执行AVTranscoder视频转码(ArkTS)](references/创建异步线程执行AVTranscoder视频转码(ArkTS).md) - 在异步线程中执行视频转码任务的开发方法
- [转码常见问题](references/转码常见问题.md) - 视频转码过程中的常见问题与解决方法

### 元数据与缩略图

- [使用AVMetadataExtractor获取元数据(C/C++)](references/使用AVMetadataExtractor获取元数据(C_C++).md) - 使用C/C++接口从媒体资源中获取元数据的开发方法
- [使用AVMetadataExtractor提取音视频元数据信息(ArkTS)](references/使用AVMetadataExtractor提取音视频元数据信息(ArkTS).md) - 使用ArkTS接口提取音视频元数据的开发方法
- [使用AVImageGenerator获取视频帧(C/C++)](references/使用AVImageGenerator获取视频帧(C_C++).md) - 使用C/C++接口获取指定时间视频帧的开发方法
- [使用AVImageGenerator提取视频指定时间图像(ArkTS)](references/使用AVImageGenerator提取视频指定时间图像(ArkTS).md) - 使用ArkTS接口提取视频缩略图的开发方法

### 视频处理

- [视频色彩空间转换](references/视频色彩空间转换.md) - 实现HDR2SDR、SDR2HDR等色彩空间转换的开发方法
- [视频缩放](references/视频缩放.md) - 实现视频流图像的清晰度增强及缩放功能
- [视频动态元数据生成](references/视频动态元数据生成.md) - 实现HDRVivid标准动态元数据生成的开发方法
