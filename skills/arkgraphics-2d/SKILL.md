---
name: arkgraphics-2d
description: ArkGraphics 2D提供HarmonyOS 2D图形绘制与显示能力，支持自定义绘制（几何形状、文本、图片）、文本渲染、图像效果处理、可变帧率等，提供ArkTS和C/C++原生图形接口。
---

## 功能说明

ArkGraphics 2D（方舟2D图形服务）主要提供图形绘制与显示相关的能力。开发者可以基于一套统一的图形接口进行应用开发，实现灵活的自定义2D图形绘制效果。核心能力包括图像效果处理（亮度调节、模糊化、灰度调节、智能取色）、色彩管理、可变帧率（支持同窗口多帧率和帧率动态配置）、HDR高动态显示以及完善的自绘制能力。

自绘制能力是ArkGraphics 2D的核心特性，支持ArkTS和C/C++两种开发语言。绘制流程包括四个关键步骤：创建画布、画布操作（裁剪、旋转、缩放）、设置绘制效果（通过画刷Brush和画笔Pen实现填充和描边效果）以及绘制图元（几何形状、字块、图片）。文本绘制方面，支持简单文本、自定义文本和复杂文本三种绘制模式，并提供文本测量、系统字体获取、自定义字体注册、主题字体使用等完整的字体管理能力。ArkTS侧通过RenderNode上屏显示，C/C++侧通过XComponent上屏显示。

ArkGraphics 2D还提供了丰富的Native图形能力，包括NativeWindow（窗口管理）、NativeBuffer（图形缓冲区）、NativeImage（图像处理）、NativeVSync（垂直同步）和NativeDisplaySoloist（显示独奏器）等C/C++接口。亮点特征包括同个窗口支持多个帧率、帧率动态配置兼顾体验与功耗、录制回放机制提升交互体验，以及多种渲染后端支持降低多端适配成本。

## 使用场景

当ArkUI标准组件无法满足自定义图形绘制需求时，请使用ArkGraphics 2D的Drawing模块实现灵活的自定义绘制效果。适用于游戏渲染、数据可视化图表、专业绘图工具、自定义动画效果等需要精细控制图形绘制的场景。对于性能要求高、绘制复杂、硬件依赖性强的场景，推荐使用C/C++ Native Drawing接口。

当应用需要自定义文本绘制与显示、字体管理（系统字体获取、自定义字体注册）、可变帧率控制、图像效果处理，或需要使用Native图形能力（如NativeWindow、NativeBuffer）时，请使用ArkGraphics 2D提供的对应能力。可变帧率特别适用于游戏和视频等需要根据场景动态调整帧率以平衡流畅性与功耗的场景。

## 典型场景

- 如何使用Drawing模块实现自定义几何形状、文本和图片的绘制
- 如何获取画布并将绘制结果显示到屏幕上（ArkTS通过RenderNode，C/C++通过XComponent）
- 如何设置画刷和画笔实现丰富的填充效果和描边效果
- 如何注册和使用自定义字体以及获取系统字体信息
- 如何实现简单文本、自定义文本和复杂文本的绘制与显示
- 如何请求和配置可变帧率以平衡绘制性能与功耗
- 如何使用NativeWindow和NativeBuffer等Native图形能力进行图形开发
- 如何处理文本开发中找不到字形的字符显示问题
- 如何使用过度绘制调试工具排查图形性能问题

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### Kit简介与术语

- [ArkGraphics 2D简介](references/ArkGraphics 2D简介.md) - 介绍ArkGraphics 2D的能力范围、使用场景和亮点特征
- [图形开发术语](references/图形开发术语.md) - 解释图形开发中涉及的专业术语

### 图形绘制与显示概述

- [图形绘制与显示开发概述](references/图形绘制与显示开发概述.md) - 介绍图形绘制的场景、能力范围、实现流程及显示方式
- [图元绘制概述](references/图元绘制概述.md) - 介绍图元绘制的基本概念和支持的图元类型
- [绘制效果概述](references/绘制效果概述.md) - 介绍绘制效果的分类和基本概念
- [文本开发概述](references/文本开发概述.md) - 介绍文本开发的能力范围和基本概念

### 文本绘制与显示

- [简单文本绘制与显示（ArkTS）](references/简单文本绘制与显示（ArkTS）.md) - 说明如何使用ArkTS语言进行简单文本的绘制与显示
- [简单文本绘制与显示（C_C++）](references/简单文本绘制与显示（C_C++）.md) - 说明如何使用C/C++语言进行简单文本的绘制与显示
- [自定义文本绘制与显示（ArkTS）](references/自定义文本绘制与显示（ArkTS）.md) - 说明如何使用ArkTS语言进行自定义文本的绘制与显示
- [自定义文本绘制与显示（C_C++）](references/自定义文本绘制与显示（C_C++）.md) - 说明如何使用C/C++语言进行自定义文本的绘制与显示
- [复杂文本绘制与显示（ArkTS）](references/复杂文本绘制与显示（ArkTS）.md) - 说明如何使用ArkTS语言进行复杂文本的绘制与显示
- [复杂文本绘制与显示（C_C++）](references/复杂文本绘制与显示（C_C++）.md) - 说明如何使用C/C++语言进行复杂文本的绘制与显示
- [文本测量（ArkTS）](references/文本测量（ArkTS）.md) - 说明如何使用ArkTS语言进行文本测量
- [文本测量（C_C++）](references/文本测量（C_C++）.md) - 说明如何使用C/C++语言进行文本测量
- [文本开发常见问题](references/文本开发常见问题.md) - 汇总文本开发中的常见问题及解决方法

### 字体管理

- [系统字体的信息获取和使用（ArkTS）](references/系统字体的信息获取和使用（ArkTS）.md) - 说明如何使用ArkTS语言获取系统字体信息并使用系统字体
- [系统字体的信息获取和使用（C_C++）](references/系统字体的信息获取和使用（C_C++）.md) - 说明如何使用C/C++语言获取系统字体信息并使用系统字体
- [自定义字体的注册和使用（ArkTS）](references/自定义字体的注册和使用（ArkTS）.md) - 说明如何使用ArkTS语言注册和使用自定义字体
- [自定义字体的注册和使用（C_C++）](references/自定义字体的注册和使用（C_C++）.md) - 说明如何使用C/C++语言注册和使用自定义字体
- [使用主题字体（ArkTS）](references/使用主题字体（ArkTS）.md) - 说明如何使用ArkTS语言使用主题字体
- [使用主题字体（C_C++）](references/使用主题字体（C_C++）.md) - 说明如何使用C/C++语言使用主题字体

### 图元绘制

- [几何形状绘制（ArkTS）](references/几何形状绘制（ArkTS）.md) - 说明如何使用ArkTS语言绘制几何形状
- [几何形状绘制（C_C++）](references/几何形状绘制（C_C++）.md) - 说明如何使用C/C++语言绘制几何形状
- [字块绘制（ArkTS）](references/字块绘制（ArkTS）.md) - 说明如何使用ArkTS语言进行字块绘制
- [字块绘制（C_C++）](references/字块绘制（C_C++）.md) - 说明如何使用C/C++语言进行字块绘制
- [图片绘制（ArkTS）](references/图片绘制（ArkTS）.md) - 说明如何使用ArkTS语言进行图片绘制
- [图片绘制（C_C++）](references/图片绘制（C_C++）.md) - 说明如何使用C/C++语言进行图片绘制

### 绘制效果

- [基础绘制效果（ArkTS）](references/基础绘制效果（ArkTS）.md) - 说明如何使用ArkTS语言设置基础绘制效果
- [基础绘制效果（C_C++）](references/基础绘制效果（C_C++）.md) - 说明如何使用C/C++语言设置基础绘制效果
- [复杂绘制效果（ArkTS）](references/复杂绘制效果（ArkTS）.md) - 说明如何使用ArkTS语言设置复杂绘制效果
- [复杂绘制效果（C_C++）](references/复杂绘制效果（C_C++）.md) - 说明如何使用C/C++语言设置复杂绘制效果
- [添加图像效果（C_C++）](references/添加图像效果（C_C++）.md) - 说明如何使用C/C++语言添加图像效果处理

### 画布操作

- [画布的获取与绘制结果的显示（ArkTS）](references/画布的获取与绘制结果的显示（ArkTS）.md) - 说明如何使用ArkTS语言获取画布并将绘制结果显示到屏幕
- [画布的获取与绘制结果的显示（C_C++）](references/画布的获取与绘制结果的显示（C_C++）.md) - 说明如何使用C/C++语言获取画布并将绘制结果显示到屏幕
- [画布操作及状态处理（ArkTS）](references/画布操作及状态处理（ArkTS）.md) - 说明如何使用ArkTS语言进行画布操作和状态处理
- [画布操作及状态处理（C_C++）](references/画布操作及状态处理（C_C++）.md) - 说明如何使用C/C++语言进行画布操作和状态处理

### 可变帧率

- [可变帧率简介](references/可变帧率简介.md) - 介绍可变帧率的概念、作用和使用场景
- [请求UI绘制帧率](references/请求UI绘制帧率.md) - 说明如何请求和配置UI绘制的帧率
- [请求动画绘制帧率](references/请求动画绘制帧率.md) - 说明如何请求和配置动画绘制的帧率
- [请求自绘制内容绘制帧率](references/请求自绘制内容绘制帧率.md) - 说明如何请求和配置自绘制内容的绘制帧率

### Native图形能力

- [NativeWindow开发指导 (C_C++)](references/NativeWindow开发指导 (C_C++).md) - 介绍NativeWindow的C/C++开发指导
- [NativeBuffer开发指导 (C_C++)](references/NativeBuffer开发指导 (C_C++).md) - 介绍NativeBuffer的C/C++开发指导
- [NativeImage开发指导 (C_C++)](references/NativeImage开发指导 (C_C++).md) - 介绍NativeImage的C/C++开发指导
- [NativeVSync开发指导 (C_C++)](references/NativeVSync开发指导 (C_C++).md) - 介绍NativeVSync的C/C++开发指导
- [NativeDisplaySoloist开发指导 (C_C++)](references/NativeDisplaySoloist开发指导 (C_C++).md) - 介绍NativeDisplaySoloist的C/C++开发指导
- [GPU_CPU内存访问同步操作开发指南 (C_C++)](references/GPU_CPU内存访问同步操作开发指南 (C_C++).md) - 说明如何使用C/C++进行GPU与CPU之间的内存访问同步操作

### 调试与问题排查

- [过度绘制调试使用指导](references/过度绘制调试使用指导.md) - 介绍过度绘制调试工具的使用方法
- [图形缓冲区常见稳定性问题 (C_C++)](references/图形缓冲区常见稳定性问题 (C_C++).md) - 汇总图形缓冲区开发中常见的稳定性问题及解决方案
