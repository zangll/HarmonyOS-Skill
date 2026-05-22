---
name: camera-kit
description: Camera Kit提供相机硬件访问能力，支持预览、拍照、录像，以及对焦、闪光灯、变焦、HDR和多摄同开等高级相机控制功能。
---

## 功能说明

Camera Kit（相机服务）提供相机硬件访问和操作能力，开发者可以开发相机应用实现预览、拍照、录像等基础功能，以及闪光灯控制、曝光调节、对焦调焦等高级操作。Camera Kit支持ArkTS和C/C++两种开发语言，提供完整的相机设备管理、会话管理、数据输出管理体系。

相机应用开发的工作流程可概括为三部分：相机设备管理（选择相机镜头作为输入流）、相机会话管理（配置输入流、闪光灯、曝光、对焦等参数）、相机输出管理（配置预览流、拍照流或视频流输出）。采集的图像数据经过ISP处理后通过缓存队列传递到具体功能模块。如果仅需要拉起系统相机拍照或录像，可直接使用CameraPicker无需申请相机权限。

Camera Kit还支持多摄同开、HDR Vivid高动态范围拍照录像、分段式拍照、动态照片（Motion Photo）拍摄、安全相机、Worker线程相机、双路预览、折叠屏适配、YUV拍照、相机预配置、压力管控、动态调整预览帧率、白平衡设置、微距能力、相机控制器、相机基础动效、自动切换摄像头等高级特性。

## 使用场景

当你需要开发一个完整的相机应用或应用内的相机模块，需要精确控制相机硬件进行预览、拍照和录像时，可以使用Camera Kit提供的设备管理、会话管理和输出管理接口，支持ArkTS和C/C++两种开发语言。

当你仅需要简单拍照或录像而不需要自定义相机界面时，可以直接使用CameraPicker拉起系统相机完成拍摄。当需要高级特性如HDR Vivid、动态照片、安全相机、多摄同开、折叠屏适配时，可以使用Camera Kit提供的相应高级接口。

## 典型场景

- 如何使用CameraPicker直接拉起系统相机拍照和录像
- 如何实现相机预览、拍照和录像的基础功能（ArkTS/C/C++）
- 如何控制相机的闪光灯、曝光、对焦和白平衡
- 如何实现HDR Vivid高动态范围拍照和录像
- 如何实现多摄像头同时开启（多摄同开）
- 如何实现动态照片（Motion Photo）拍摄
- 如何实现分段式拍照和分段式拍照实践
- 如何在Worker线程中使用相机
- 如何适配折叠屏设备的摄像头变更
- 如何实现安全相机模式开发

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 服务概述

- [Camera Kit简介](references/Camera Kit简介.md) - 相机服务开发模型与工作流程总览
- [申请相机开发的权限](references/申请相机开发的权限.md) - 相机、麦克风、媒体位置等权限申请说明

### C/C++ 开发

- [相机旋转角度的术语-1](references/相机旋转角度的术语-1.md) - C/C++相机旋转角度相关术语说明
- [适配相机旋转角度(C/C++)](references/适配相机旋转角度(C_C++).md) - C/C++相机旋转角度适配开发指导
- [设备输入(C/C++)](references/设备输入(C_C++).md) - 相机设备输入管理开发指导
- [相机管理 (C/C++)](references/相机管理 (C_C++).md) - 相机设备管理开发指导
- [会话管理(C/C++)](references/会话管理(C_C++).md) - 相机会话配置与管理开发指导
- [预览(C/C++)](references/预览(C_C++).md) - 相机预览流开发指导
- [预览流二次处理(C/C++)](references/预览流二次处理(C_C++).md) - 预览流数据二次处理开发指导
- [拍照(C/C++)](references/拍照(C_C++).md) - 相机拍照基础功能开发指导
- [拍照实践(C/C++)](references/拍照实践(C_C++).md) - 拍照功能完整实践案例
- [录像(C/C++)](references/录像(C_C++).md) - 相机录像基础功能开发指导
- [录像实践(C/C++)](references/录像实践(C_C++).md) - 录像功能完整实践案例
- [对焦(C/C++)](references/对焦(C_C++).md) - 相机对焦控制开发指导
- [手电筒使用(C++)](references/手电筒使用(C++).md) - 闪光灯/手电筒控制开发指导
- [微距能力设置(C/C++)](references/微距能力设置(C_C++).md) - 微距拍摄能力设置开发指导
- [多摄同开(C/C++)](references/多摄同开(C_C++).md) - 多摄像头同时开启开发指导
- [压力管控(C/C++)](references/压力管控(C_C++).md) - 相机压力管控机制开发指导
- [动态调整预览帧率(C/C++)](references/动态调整预览帧率(C_C++).md) - 动态调整预览流帧率开发指导
- [分段式拍照(C/C++)](references/分段式拍照(C_C++).md) - 分段式拍照功能开发指导
- [元数据(C/C++)](references/元数据(C_C++).md) - 相机元数据获取开发指导
- [使用相机预配置(C/C++)](references/使用相机预配置(C_C++).md) - 相机预配置使用开发指导
- [YUV拍照(C/C++)](references/YUV拍照(C_C++).md) - YUV格式拍照开发指导

### ArkTS 开发

- [相机旋转角度的术语](references/相机旋转角度的术语.md) - ArkTS相机旋转角度相关术语说明
- [适配相机旋转角度(ArkTS)](references/适配相机旋转角度(ArkTS).md) - ArkTS相机旋转角度适配开发指导
- [设备输入(ArkTS)](references/设备输入(ArkTS).md) - 相机设备输入管理开发指导
- [相机管理(ArkTS)](references/相机管理(ArkTS).md) - 相机设备管理开发指导
- [会话管理(ArkTS)](references/会话管理(ArkTS).md) - 相机会话配置与管理开发指导
- [预览(ArkTS)](references/预览(ArkTS).md) - 相机预览流开发指导
- [拍照(ArkTS)](references/拍照(ArkTS).md) - 相机拍照基础功能开发指导
- [拍照实践(ArkTS)](references/拍照实践(ArkTS).md) - 拍照功能完整实践案例
- [录像(ArkTS)](references/录像(ArkTS).md) - 相机录像基础功能开发指导
- [录像实践(ArkTS)](references/录像实践(ArkTS).md) - 录像功能完整实践案例
- [对焦(ArkTS)](references/对焦(ArkTS).md) - 相机对焦控制开发指导
- [手电筒使用(ArkTS)](references/手电筒使用(ArkTS).md) - 闪光灯/手电筒控制开发指导
- [微距能力设置(ArkTS)](references/微距能力设置(ArkTS).md) - 微距拍摄能力设置开发指导
- [多摄同开(ArkTS)](references/多摄同开(ArkTS).md) - 多摄像头同时开启开发指导
- [压力管控(ArkTS)](references/压力管控(ArkTS).md) - 相机压力管控机制开发指导
- [动态调整预览帧率(ArkTS)](references/动态调整预览帧率(ArkTS).md) - 动态调整预览流帧率开发指导
- [分段式拍照(ArkTS)](references/分段式拍照(ArkTS).md) - 分段式拍照功能开发指导
- [分段式拍照实践(ArkTS)](references/分段式拍照实践(ArkTS).md) - 分段式拍照实践案例
- [元数据(ArkTS)](references/元数据(ArkTS).md) - 相机元数据获取开发指导
- [使用相机预配置(ArkTS)](references/使用相机预配置(ArkTS).md) - 相机预配置使用开发指导
- [YUV拍照(ArkTS)](references/YUV拍照(ArkTS).md) - YUV格式拍照开发指导
- [HDR Vivid相机拍照(ArkTS)](references/HDR Vivid相机拍照(ArkTS).md) - HDR Vivid高动态范围拍照开发指导
- [HDR Vivid相机录像(ArkTS)](references/HDR Vivid相机录像(ArkTS).md) - HDR Vivid高动态范围录像开发指导
- [安全相机(ArkTS)](references/安全相机(ArkTS).md) - 安全相机模式开发指导
- [双路预览(ArkTS)](references/双路预览(ArkTS).md) - 双路预览流输出开发指导
- [动态照片拍摄(ArkTS)](references/动态照片拍摄(ArkTS).md) - 动态照片（Motion Photo）拍摄开发指导
- [在Worker线程中使用相机(ArkTS)](references/在Worker线程中使用相机(ArkTS).md) - Worker线程中操作相机开发指导
- [相机控制器(ArkTS)](references/相机控制器(ArkTS).md) - 相机控制器使用开发指导
- [相机基础动效(ArkTS)](references/相机基础动效(ArkTS).md) - 相机基础动画效果开发指导
- [相机启动恢复实践(ArkTS)](references/相机启动恢复实践(ArkTS).md) - 相机启动与恢复实践指导
- [白平衡设置(ArkTS)](references/白平衡设置(ArkTS).md) - 白平衡参数设置开发指导
- [自动切换摄像头实践(ArkTS)](references/自动切换摄像头实践(ArkTS).md) - 自动切换前后摄像头实践指导
- [适配不同折叠状态的摄像头变更(ArkTS)](references/适配不同折叠状态的摄像头变更(ArkTS).md) - 折叠屏设备摄像头适配开发指导

### 系统相机

- [通过系统相机拍照和录像(CameraPicker)](references/通过系统相机拍照和录像(CameraPicker).md) - 直接拉起系统相机完成拍照和录像
