---
name: xengine-kit
description: 提供基于华为马良GPU的图形渲染加速能力，包括AI/GPU超分、自适应VRS、光线追踪、Subpass Shading和高性能GPU排序。
---

## 功能说明

XEngine Kit（GPU加速引擎服务）提供基于马良GPU的性能提升方案，通过图形算法以及软硬件优化，让用户拥有更高画质、更高性能、更低功耗的3D游戏/应用和AR/VR体验。该Kit支持OpenGL ES和Vulkan两种图形API，仅在使用马良GPU芯片的设备上受支持。

XEngine Kit提供五大类核心能力：GPU/AI超分（空域GPU超分、空域AI超分、时域AI超分）用于将低分辨率图像重建为高分辨率图像以降低GPU渲染负载；自适应VRS（可变速率着色）通过合理分配画面计算资源来视觉无损降低渲染开销；Subpass Shading用于降低TBDR和Forward+管线的带宽开销；光线追踪技术（反射、阴影、环境光遮蔽、全局光照DDGI和NNGI）提升场景光影效果和画面质量；高性能GPU排序降低排序时延提升性能。

使用前需通过Syscap查询目标设备是否支持SystemCapability.Graphic.XEngine系统能力，并通过扩展特性查询接口确认设备支持的具体特性列表。

## 使用场景

当你的3D游戏或AR/VR应用在马良GPU设备上遇到性能瓶颈，需要提升渲染画质或降低功耗时使用本Kit的超分能力。当GPU性能不足以持续为每个像素提供相同质量的渲染时，使用自适应VRS功能降低渲染开销。

当需要实现高质量的光线追踪效果（如反射、阴影、环境光遮蔽、全局光照）以提升画面真实感时，应使用本Kit的光线追踪能力。当使用TBDR或Forward+渲染管线需要降低带宽开销时，应使用Subpass Shading能力。

## 典型场景

- 如何检查设备是否支持XEngine Kit特性？
- 如何使用空域GPU超分将低分辨率图像重建为高分辨率？
- 如何使用空域AI超分实现GPU/NPU协同的超采样？
- 如何使用时域AI超分获得更好的抗锯齿效果？
- 如何使用自适应VRS功能视觉无损降低渲染开销？
- 如何使用Subpass Shading降低TBDR和Forward+管线的带宽开销？
- 如何实现光线追踪反射、阴影和环境光遮蔽效果？
- 如何使用DDGI和NNGI两种全局光照算法？
- 如何使用高性能GPU排序降低排序时延？
- 超分和自适应VRS特性是否可以同时使用？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [XEngine Kit简介](references/XEngine%20Kit%E7%AE%80%E4%BB%8B.md) - 介绍XEngine Kit整体能力、基本概念（VRS、TBDR、DDGI等）和约束限制
- [开发准备](references/%E5%BC%80%E5%8F%91%E5%87%86%E5%A4%87.md) - 介绍XEngine Kit的软硬件要求和开发环境配置

### 超分能力

- [空域GPU超分](references/%E7%A9%BA%E5%9F%9FGPU%E8%B6%85%E5%88%86.md) - 介绍基于单帧图像的空域超采样能力，开销最小，建议1.2-1.5倍率
- [空域AI超分](references/%E7%A9%BA%E5%9F%9FAI%E8%B6%85%E5%88%86.md) - 介绍GPU/NPU协同空域超采样能力，效果更好，建议1.5倍以下
- [时域AI超分](references/%E6%97%B6%E5%9F%9FAI%E8%B6%85%E5%88%86.md) - 介绍GPU/NPU协同时域超采样能力，抗锯齿效果明显，建议1.25-2.0倍率

### 渲染优化

- [自适应VRS](references/%E8%87%AA%E9%80%82%E5%BA%94VRS.md) - 介绍自适应可变速率着色，视觉无损降低渲染开销
- [Subpass Shading](references/Subpass%20Shading.md) - 介绍如何降低TBDR和Forward+管线的带宽开销
- [高性能GPU排序](references/%E9%AB%98%E6%80%A7%E8%83%BFGPU%E6%8E%92%E5%BA%8F.md) - 介绍基于华为马良GPU的高性能GPU排序能力

### 光线追踪

- [光线追踪反射](references/%E5%85%89%E7%BA%BF%E8%BF%BD%E8%B8%AA%E5%8F%8D%E5%B0%84.md) - 介绍开箱即用的光线追踪反射渲染能力
- [光线追踪阴影和环境光遮蔽](references/%E5%85%89%E7%BA%BF%E8%BF%BD%E8%B8%AA%E9%98%B4%E5%BD%B1%E5%92%8C%E7%8E%AF%E5%A2%83%E5%85%89%E9%81%AE%E8%94%BD.md) - 介绍光线追踪阴影和AO渲染，支持FERT求交加速
- [光线追踪全局光照](references/%E5%85%89%E7%BA%BF%E8%BF%BD%E8%B8%AA%E5%85%A8%E5%B1%80%E5%85%89%E7%85%A7.md) - 介绍DDGI和NNGI两种全局光照算法

### 常见问题

- [超分和自适应VRS特性是否可以同时使用](references/%E8%B6%85%E5%88%86%E5%92%8C%E8%87%AA%E9%80%82%E5%BA%94VRS%E7%89%B9%E6%80%A7%E6%98%AF%E5%90%A6%E5%8F%AF%E4%BB%A5%E5%90%8C%E6%97%B6%E4%BD%BF%E7%94%A8.md) - 说明超分与VRS的兼容性
- [自适应VRS深度附件使用说明](references/%E8%87%AA%E9%80%82%E5%BA%94VRS%E6%B7%B1%E5%BA%A6%E9%99%84%E4%BB%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md) - 说明深度附件的使用注意事项
- [空域AI超分的输出颜色附件创建方式](references/%E7%A9%BA%E5%9F%9FAI%E8%B6%85%E5%88%86%E7%9A%84%E8%BE%93%E5%87%BA%E9%A2%9C%E8%89%B2%E9%99%84%E4%BB%B6%E6%98%AF%E5%90%A6%E9%9C%80%E8%A6%81%E9%80%9A%E8%BF%87OH_NativeBuffer%E5%88%9B%E5%BB%BA.md) - 说明输出颜色附件是否需要通过OH_NativeBuffer创建
- [创建特性实例失败如何处理](references/%E5%88%9B%E5%BB%BA%E7%89%B9%E6%80%A7%E5%AE%9E%E4%BE%8B%E5%A4%B1%E8%B4%A5%E5%A6%82%E4%BD%95%E5%A4%84%E7%90%86.md) - 介绍特性实例创建失败的排查方案
