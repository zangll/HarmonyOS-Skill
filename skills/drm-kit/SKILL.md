---
name: drm-kit
description: DRM Kit提供数字版权管理能力，包括DRM插件管理、证书下载、许可证管理、节目授权与解密，支持HLS和DASH媒体协议、MP4和TS封装格式、安全视频通路保护渲染，并提供ArkTS和C/C++开发接口。
---

## 功能说明

DRM Kit（数字版权保护服务）提供DRM加密节目授权解密的完整功能，包括DRM插件管理、DRM证书管理、DRM许可证管理、DRM节目授权和DRM节目解密五大核心能力。DRM解决方案集成方可以通过实现DRM HDI接口集成不同的DRM方案，应用开发者可以调用对应的DRM解决方案实现DRM加密节目的播放。

DRM Kit支持多MediaKeySession会话管理，并支持在会话中申请和设置许可证，将解密会话与许可证绑定。同时支持安全视频通路，实现安全解密、安全解码、安全渲染和安全输出。媒体解密支持HLS、DASH媒体协议，MP4、TS封装格式，H264视频编码和AAC音频编码。应用开发者可以自行扩展支持的媒体协议、封装格式和视音频编码格式。

工作流程包括：创建MediaKeySystem及MediaKeySession实例、证书下载、许可证获取、DRM节目解密，以及许可证更新或过期处理。开发者可同时使用ArkTS接口和C/C++接口进行开发，并结合Media Kit的AVPlayer或AVCodec Kit实现DRM节目的完整播放流程。

## 使用场景

当你的应用需要播放DRM加密保护的音视频内容时使用DRM Kit。典型场景包括在线视频平台的付费内容播放、数字版权保护的直播流播放、企业内部加密媒体内容的分发与播放等。DRM Kit负责处理证书下载、许可证获取和内容解密等版权保护相关流程。

当你是DRM解决方案集成方，需要将特定DRM方案集成到系统中时使用DRM插件管理能力。当你的应用需要安全视频通路实现端到端的内容保护时，DRM Kit提供安全解密接口以实现内容在安全通路中的解密和渲染。

## 典型场景

- 如何使用ArkTS接口实现DRM加密节目的授权解密和播放？
- 如何使用C/C++接口实现DRM证书管理、许可证管理和节目解密？
- 如何结合AVPlayer实现DRM加密节目的播放？
- 如何结合AVCodec实现DRM加密节目的解码播放？
- 如何处理DRM证书下载（Provision）流程？
- 如何管理MediaKeySession会话和许可证的生命周期？
- 如何处理许可证更新和过期事件？
- 如何集成自定义DRM解决方案到系统中？

## 使用指南

**重要提示：** 本Kit的references目录下包含详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介与概述

- [DRM Kit 简介](references/DRM%20Kit%20简介.md) - 数字版权保护服务整体介绍，包括能力范围、工作流程和基础概念

### ArkTS开发

- [数字版权保护(ArkTS)](references/数字版权保护(ArkTS).md) - 使用ArkTS接口实现DRM证书管理、许可证管理和节目授权解密
- [基于AVPlayer播放DRM节目(ArkTS)](references/基于AVPlayer播放DRM节目(ArkTS).md) - 结合Media Kit的AVPlayer实现DRM节目播放的ArkTS开发指导

### C/C++开发

- [数字版权保护(C/C++)](references/数字版权保护(C_C++).md) - 使用C/C++接口实现DRM证书管理、许可证管理和节目授权解密
- [基于AVCodec播放DRM节目(C/C++)](references/基于AVCodec播放DRM节目(C_C++).md) - 结合AVCodec实现DRM节目播放的C/C++开发指导
