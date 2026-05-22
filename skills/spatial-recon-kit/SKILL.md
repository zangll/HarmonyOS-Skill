---
name: spatial-recon-kit
description: 为HarmonyOS应用提供3D Gaussian Splatting模型渲染、滤镜效果及空间场景重建能力，使用C/C++接口。
---

## 功能说明

Spatial Recon Kit（空间建模套件）集成了3DGS（3D Gaussian Splatting）模型的渲染、运算等能力，便于开发者对三维模型实现自定义操作。该Kit是ArkGraphics 3D模块的扩展，需要与ArkGraphics 3D模块联合使用，支持Phone、Tablet、PC/2in1和TV设备。

Spatial Recon Kit提供两大核心能力：3DGS模型加载和滤镜效果。模型加载支持MP4、PLY、GLB三种格式，开发者可以将不同格式的三维模型加载到场景中进行渲染展示。滤镜效果功能可以对渲染图像进行风格化处理，包括复古效果、漫画效果、黑白bit效果和颜色编辑效果四种风格化滤镜。

此外，该Kit还支持通过视觉输入对三维场景进行重建。开发者可以输入一系列图像和对应的相机内参、位姿信息，使用C/C++接口完成场景重建，并将重建结果保存为PLY点云或MP4运镜视频文件。重建过程支持暂停、继续和进度查询。

## 使用场景

当你的应用需要进行三维空间建模和场景重建时使用本Kit。典型场景包括：通过手机拍摄多张照片重建三维场景、加载和展示3DGS格式的三维模型、对三维渲染画面添加艺术风格化滤镜效果等。

当你的项目已经使用了ArkGraphics 3D模块并需要扩展三维重建能力时，或者在AR/VR应用中需要将真实场景数字化为三维模型时，应当使用本Kit提供的C/C++接口完成开发。

## 典型场景

- 如何检查当前设备是否支持空间重建能力？
- 如何创建和销毁Spatial Recon Kit会话？
- 如何加载MP4、PLY、GLB格式的3DGS模型到场景中？
- 如何给3DGS渲染画面添加复古、漫画等滤镜效果？
- 如何使用AR Engine数据帧进行三维场景重建？
- 如何自定义数据帧进行三维场景重建？
- 如何在重建过程中暂停和继续重建？
- 如何将重建结果保存为PLY点云或MP4视频文件？
- 如何获取三维场景重建的进度？
- 3DGS、Kuwahara filter等术语的含义是什么？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 入门与概述

- [Spatial Recon Kit简介](references/Spatial%20Recon%20Kit%E7%AE%80%E4%BB%8B.md) - 介绍空间建模套件的功能、约束限制及与ArkGraphics 3D模块的关系
- [Spatial Recon Kit术语](references/Spatial%20Recon%20Kit%E6%9C%AF%E8%AF%AD.md) - 定义颜色抖动、3DGS、Kuwahara filter等术语概念

### 开发指导

- [管理Spatial Recon会话](references/%E7%AE%A1%E7%90%86Spatial%20Recon%E4%BC%9A%E8%AF%9D.md) - 介绍会话创建、设备支持检查、工作目录配置与销毁的完整流程
- [加载3DGS模型](references/%E5%8A%A0%E8%BD%BD3DGS%E6%A8%A1%E5%9E%8B.md) - 介绍如何加载MP4、PLY、GLB格式的3DGS模型到场景中进行渲染
- [添加滤镜效果](references/%E6%B7%BB%E5%8A%A0%E6%BB%A4%E9%95%9C%E6%95%88%E6%9E%9C.md) - 介绍如何为渲染画面添加复古、漫画、黑白bit和颜色编辑四种滤镜效果
- [重建三维场景（C/C++）](references/%E9%87%8D%E5%BB%BA%E4%B8%89%E7%BB%B4%E5%9C%BA%E6%99%AF%EF%BC%88C_C%2B%2B%EF%BC%89.md) - 介绍使用C/C++接口输入数据帧、执行重建、暂停继续及保存结果的完整开发流程
