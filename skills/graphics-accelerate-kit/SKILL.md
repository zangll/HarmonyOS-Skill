---
name: graphics-accelerate-kit
description: 为 HarmonyOS 上高性能游戏和图形密集型应用提供图形渲染加速、游戏资源下载加速和游戏启动加速服务，全面提升图形处理性能和用户体验。
---

## 功能说明

Graphics Accelerate Kit（图形加速服务）是集成了先进的图形渲染加速和资源管理优化的综合解决方案，旨在通过软硬件协同优化，全面提升图形处理相关应用的性能和用户体验。该服务主要面向游戏、AR、VR、UI交互渲染、3D动效等场景，已构建三大核心服务：游戏渲染加速服务、游戏资源加速服务和游戏启动加速服务。

游戏渲染加速服务帮助游戏应用快速构建超帧（Frame Generation，含内插和外插模式）、ABR（自适应稳态渲染）、OpenGTX（动态帧率/刷新率调整）等渲染加速能力，解决游戏运行不流畅、卡顿掉帧、发热发烫等体验问题。超帧利用MEMC技术在真实渲染帧间高效插入预测帧，ABR通过感知游戏和设备状态自适应调整分辨率，OpenGTX实时感知渲染状态自适应调整帧率和频率。

游戏资源加速服务通过后台任务调度和预加载技术实现资源包的高效后台更新，降低游戏启动等待时间，避免因资源包更新导致玩家流失。游戏启动加速服务基于游戏内存镜像精准恢复技术实现游戏秒级启动，无需再经过漫长的加载过程。本Kit支持 OpenGL ES 和 Vulkan 两种图形 API 平台，适用于 Phone、Tablet、TV、PC/2in1 设备。

## 使用场景

当您的游戏应用需要提升渲染性能、解决卡顿掉帧问题时，可使用游戏渲染加速服务的超帧、ABR、OpenGTX能力。当需要实现游戏资源包的静默后台下载和高效更新时，可使用游戏资源加速服务。当希望实现游戏冷启动秒级打开时，可接入游戏启动加速服务。

本Kit适用于各种游戏类型，从休闲游戏到重度GPU渲染的大型3D游戏均可受益，也适用于使用Unity等游戏引擎开发的应用。

## 典型场景

- 如何为OpenGL ES平台的游戏接入超帧内插或外插模式以提升帧率？
- 如何为Vulkan平台的游戏接入超帧增强模式并使用运动估计能力？
- 如何开发ABR自适应稳态渲染功能，根据设备状态动态调整分辨率？
- 如何接入OpenGTX动态帧率调整能力，降低游戏功耗？
- 如何使用ExtensionAbility实现游戏资源包的后台托管下载？
- 如何实现游戏前台下载资源包，并支持切后台接续下载？
- 如何实现游戏秒级启动（快速启动）功能？
- 超帧外插模式下运动物体边缘出现拖影如何排查和解决？
- 集成ABR后Native纹理内容为空或渲染异常如何处理？
- 游戏秒级启动后出现闪退、黑屏、无法热更等问题如何解决？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### Kit 简介

- [Graphics Accelerate Kit简介](references/Graphics Accelerate Kit简介.md) - Kit的整体介绍、三大核心服务说明及约束限制
- [Kit支持的设备类型有哪些？](references/Kit支持的设备类型有哪些？.md) - Kit支持的设备类型说明

### 业务概述

- [业务概述-1](references/业务概述-1.md) - 游戏渲染加速服务的业务概述，包括超帧、ABR、OpenGTX能力介绍
- [业务概述-2](references/业务概述-2.md) - 游戏资源加速服务的业务概述，包括后台下载和前台接续下载场景
- [业务概述](references/业务概述.md) - 游戏启动加速（秒级启动）服务的业务概述

### 超帧概述

- [概述](references/概述.md) - AI超帧能力介绍
- [概述-1](references/概述-1.md) - 超帧内插模式原理说明
- [概述-2](references/概述-2.md) - 超帧外插模式原理说明
- [概述-3](references/概述-3.md) - 系统送显模式说明
- [概述-4](references/概述-4.md) - Vulkan平台增强模式运动估计及顶点标记方法

### 开发准备

- [开发准备](references/开发准备.md) - 游戏启动加速服务的开发准备，包括申请秒级启动开放能力
- [开发准备-1](references/开发准备-1.md) - 游戏资源加速服务的开发准备，包括配置网络权限等

### ABR 功能开发

- [ABR功能开发](references/ABR功能开发.md) - ABR自适应稳态渲染功能的完整开发流程

### OpenGTX 功能开发

- [OpenGTX功能开发](references/OpenGTX功能开发.md) - OpenGTX动态帧率调整功能的开发指导

### OpenGL ES 平台超帧开发

- [OpenGL ES平台](references/OpenGL ES平台.md) - OpenGL ES平台超帧开发概述
- [OpenGL ES平台-1](references/OpenGL ES平台-1.md) - OpenGL ES平台超帧内插模式开发指导
- [OpenGL ES平台-2](references/OpenGL ES平台-2.md) - OpenGL ES平台超帧外插模式开发指导
- [OpenGL ES平台-3](references/OpenGL ES平台-3.md) - OpenGL ES平台系统送显模式开发指导

### Vulkan 平台超帧开发

- [Vulkan平台](references/Vulkan平台.md) - Vulkan平台超帧开发概述
- [Vulkan平台-1](references/Vulkan平台-1.md) - Vulkan平台超帧内插模式开发指导
- [Vulkan平台-2](references/Vulkan平台-2.md) - Vulkan平台超帧外插模式开发指导
- [Vulkan平台-3](references/Vulkan平台-3.md) - Vulkan平台系统送显模式开发指导
- [Vulkan平台-4](references/Vulkan平台-4.md) - Vulkan平台增强模式开发指导

### 游戏资源加速服务 - 功能开发

- [发布资源包下载任务](references/发布资源包下载任务.md) - 发布资源包下载任务的开发指导
- [应用前台下载资源包](references/应用前台下载资源包.md) - 应用前台下载资源包的开发指导
- [系统后台切应用前台接续下载资源包](references/系统后台切应用前台接续下载资源包.md) - 系统后台切前台接续下载资源包的开发指导
- [查看资源包分发数据](references/查看资源包分发数据.md) - 查看资源包分发数据的开发指导
- [extension系统托管下载](references/extension系统托管下载.md) - ExtensionAbility系统托管下载方式
- [extension协同下载](references/extension协同下载.md) - ExtensionAbility协同下载方式

### 游戏启动加速服务

- [实现游戏启动加速](references/实现游戏启动加速.md) - 游戏秒级启动的完整开发流程

### 常见问题

- [超帧和ABR支持的图形API有哪些？](references/超帧和ABR支持的图形API有哪些？.md) - 超帧和ABR支持的图形API列表
- [开启超帧外插模式后运动物体边缘出现严重拖影现象，可能的原因是什么？](references/开启超帧外插模式后运动物体边缘出现严重拖影现象，可能的原因是什么？.md) - 超帧外插模式拖影问题排查
- [哪些特征的Buffer适合使能ABR？](references/哪些特征的Buffer适合使能ABR？.md) - 适合使能ABR的Buffer特征说明
- [集成ABR后，从游戏引擎获取到的Native纹理内容为空，该如何解决_](references/集成ABR后，从游戏引擎获取到的Native纹理内容为空，该如何解决_.md) - ABR集成后纹理内容为空的问题排查
- [ABR进行Buffer分辨率调整引起其他Pass渲染效果异常，该如何解决？](references/ABR进行Buffer分辨率调整引起其他Pass渲染效果异常，该如何解决？.md) - ABR分辨率调整导致渲染异常的问题排查
- [集成了游戏资源加速ExtensionAbility方法，未配置网络权限，导致功能未生效。](references/集成了游戏资源加速ExtensionAbility方法，未配置网络权限，导致功能未生效。.md) - 未配置网络权限导致功能未生效的问题
- [集成游戏资源加速ExtensionAbility方法，未配置游戏资源加速ExtensionAbility组件类型信息，导致功能未生效。](references/集成游戏资源加速ExtensionAbility方法，未配置游戏资源加速ExtensionAbility组件类型信息，导致功能未生效。.md) - 未配置组件类型信息导致功能未生效的问题
- [接入资源包后台下载功能后如何使用指定测试设备进行自测？](references/接入资源包后台下载功能后如何使用指定测试设备进行自测？.md) - 资源包后台下载功能自测方法
- [若开发者在游戏中使用Unity Addressables资源管理框架，如何集成游戏资源包后台下载功能？](references/若开发者在游戏中使用Unity Addressables资源管理框架，如何集成游戏资源包后台下载功能？.md) - Unity Addressables框架集成资源包下载
- [上传至华为CDN的资源包文件支持哪些格式类型？](references/上传至华为CDN的资源包文件支持哪些格式类型？.md) - 华为CDN支持的资源包文件格式
- [如何解析华为CDN场景下manifestUrl对应的xml文件？](references/如何解析华为CDN场景下manifestUrl对应的xml文件？.md) - 华为CDN manifestUrl xml文件解析方法
- [是否可以仅接入下载ExtensionAbility，而不改写原先在游戏引擎内部的下载逻辑或下载中间件？](references/是否可以仅接入下载ExtensionAbility，而不改写原先在游戏引擎内部的下载逻辑或下载中间件？.md) - 仅接入下载ExtensionAbility的可行性
- [是否可以申请长时任务，在游戏前台下载资源包过程中切后台时免冻结并继续下载资源包？](references/是否可以申请长时任务，在游戏前台下载资源包过程中切后台时免冻结并继续下载资源包？.md) - 切后台继续下载资源包的可行性
- [是否可以终止已发布的下载任务，例如游戏出现问题时是否能够及时关闭？](references/是否可以终止已发布的下载任务，例如游戏出现问题时是否能够及时关闭？.md) - 终止下载任务的可行性
- [快速启动的游戏存在三方SDK功能异常，应该如何排查？](references/快速启动的游戏存在三方SDK功能异常，应该如何排查？.md) - 快速启动后三方SDK功能异常的排查方法
- [秒级启动后，游戏出现类似UIContent is nullptr报错导致登录等异常，应该如何排查？](references/秒级启动后，游戏出现类似UIContent is nullptr报错导致登录等异常，应该如何排查？.md) - 秒级启动后UIContent空指针异常排查
- [通过加载内存镜像启动的游戏会全屏显示来电提醒，应该如何避免？](references/通过加载内存镜像启动的游戏会全屏显示来电提醒，应该如何避免？.md) - 内存镜像启动后来电提醒全屏的问题
- [游戏出现卡死后，应该如何避免下一次秒启后还是卡死场景？](references/游戏出现卡死后，应该如何避免下一次秒启后还是卡死场景？.md) - 游戏卡死后秒启场景的处理方法
- [游戏调用UnityEngine.Application.Quit侧滑退出时出现黑屏现象，应该如何避免？](references/游戏调用UnityEngine.Application.Quit侧滑退出时出现黑屏现象，应该如何避免？.md) - Unity侧滑退出黑屏问题排查
- [游戏接入秒级启动后无法热更应该如何处理？](references/游戏接入秒级启动后无法热更应该如何处理？.md) - 秒级启动后无法热更的问题处理
- [游戏秒级启动场景中闪屏播放与游戏音频恢复不同步，应该如何解决？](references/游戏秒级启动场景中闪屏播放与游戏音频恢复不同步，应该如何解决？.md) - 闪屏与音频不同步的问题解决
- [游戏上划退出后，场景切换阶段存在振动，应该如何避免？](references/游戏上划退出后，场景切换阶段存在振动，应该如何避免？.md) - 场景切换阶段振动的避免方法
- [游戏因未实现防沉迷提醒提审被拒，应该如何解决？](references/游戏因未实现防沉迷提醒提审被拒，应该如何解决？.md) - 防沉迷提醒提审被拒的解决方法
- [游戏资源加速ExtensionAbility方法中使用static静态变量为什么不生效？](references/游戏资源加速ExtensionAbility方法中使用static静态变量为什么不生效？.md) - ExtensionAbility中static变量不生效的原因
- [日志中频繁打印BusinessError_ The Worker instance is not running, maybe worker is terminated when PostMessage错误信息，应该如何排查？](references/日志中频繁打印BusinessError_ The Worker instance is not running, maybe worker is terminated when PostMessage错误信息，应该如何排查？.md) - Worker实例错误日志排查方法
