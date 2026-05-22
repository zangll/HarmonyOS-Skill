---
name: ui-design-kit
description: 提供符合HarmonyOS Design System规范的UI组件，包括导航、侧边栏、页签、光影效果、图标处理及应用内多窗，助力构建精致界面。
---

## 功能说明

UI Design Kit是华为提供的符合HarmonyOS Design System规范的UI界面开发套件集合，通过提供多样式的扩展组件、丰富的光影效果，支撑开发者高效构建高端精致的界面。该Kit基于ArkUI基础能力维度进行扩展，确保应用在HarmonyOS全场景设备上达成一致的视觉体验与设计品质。

UI Design Kit提供三大类核心能力：增强型UI组件（组件导航、侧边栏、底部页签、即时操作、核心操作栏、列表、应用内多窗）、HDS沉浸视效（点光源、流光、按压阴影、沉浸光感材质）以及资源与图标能力（分层图标处理、自定义Symbol注册）。组件导航支持动态模糊、半模态样式、标题栏自定义等；底部页签支持分割线动态显隐、页签栏模糊、图标出血等增强样式。

该Kit支持Phone、Tablet、PC/2in1、TV、Wearable等多种设备类型，不同能力对应的设备支持范围有所不同。图标批量处理接口最大并发数为10，单次最大处理量500个；Symbol资源注册接口最大支持10个自定义图标与动效参数资源注册。

## 使用场景

当你的应用需要使用符合HarmonyOS设计规范的高端UI组件时使用本Kit，例如需要动态模糊标题栏、流光效果、按压阴影等沉浸式视觉体验的场景。当需要对应用图标进行分层处理、剪切、缩放、描边等批量操作时，或者需要注册自定义Symbol图标资源时，应使用本Kit的图标处理能力。

当ArkUI基础组件无法满足你的视觉设计需求时，可以考虑使用UI Design Kit提供的增强型组件。本Kit支持模拟器开发，但模拟器不支持HDS沉浸视效相关能力。

## 典型场景

- 如何设置导航组件标题栏的动态模糊效果？
- 如何配置半模态页面样式和自定义标题栏区域？
- 如何设置overlay模式和embed模式的侧边栏？
- 如何配置侧边栏菜单的一级、二级菜单样式及红点提醒？
- 如何设置底部页签栏的分割线、模糊样式和悬浮样式？
- 如何使用即时操作控件发送常驻或定时通知弹窗？
- 如何配置核心操作栏的主按钮展开收起动效？
- 如何实现列表卡片的横滑删除效果？
- 如何使用点光源、流光、按压阴影等HDS沉浸视效？
- 如何对分层图标进行合成、剪切、缩放及描边处理？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [UI Design Kit简介](references/UI%20Design%20Kit%E7%AE%80%E4%BB%8B.md) - 介绍UI Design Kit功能全景、增强型组件、光影效果及与ArkUI基础能力的关系
- [开发实例](references/%E5%BC%80%E5%8F%91%E5%AE%9E%E4%BE%8B.md) - 提供UI Design Kit的完整开发示例代码
- [401 参数检查失败的可能原因和解决办法](references/401%20%E5%8F%82%E6%95%B0%E6%A3%80%E6%9F%A5%E5%A4%B1%E8%B4%A5%E7%9A%84%E5%8F%AF%E8%83%BD%E5%8E%9F%E5%9B%A0%E5%92%8C%E8%A7%A3%E5%86%B3%E5%8A%9E%E6%B3%95.md) - 介绍参数检查错误码401的排查思路和解决方法

### 组件导航

- [设置动态模糊样式](references/%E8%AE%BE%E7%BD%AE%E5%8A%A8%E6%80%81%E6%A8%A1%E7%B3%8A%E6%A0%B7%E5%BC%8F.md) - 介绍如何配置导航组件标题栏的动态模糊效果
- [半模态样式](references/%E5%8D%8A%E6%A8%A1%E6%80%81%E6%A0%B7%E5%BC%8F.md) - 介绍如何配置半模态页面样式
- [设置自定义区域](references/%E8%AE%BE%E7%BD%AE%E8%87%AA%E5%AE%9A%E4%B9%89%E5%8C%BA%E5%9F%9F.md) - 介绍如何自定义标题栏区域内容
- [标题栏动态显隐](references/%E6%A0%87%E9%A2%98%E6%A0%8F%E5%8A%A8%E6%80%81%E6%98%BE%E9%9A%90.md) - 介绍如何控制标题栏的动态显示与隐藏
- [图标类型设置](references/%E5%9B%BE%E6%A0%87%E7%B1%BB%E5%9E%8B%E8%AE%BE%E7%BD%AE.md) - 介绍如何设置导航栏图标为文字或图片类型
- [设置信息提醒](references/%E8%AE%BE%E7%BD%AE%E4%BF%A1%E6%81%AF%E6%8F%90%E9%86%92.md) - 介绍如何配置导航栏的信息提醒功能

### 侧边栏

- [设置overlay模式的侧边栏](references/%E8%AE%BE%E7%BD%AEoverlay%E6%A8%A1%E5%BC%8F%E7%9A%84%E4%BE%A7%E8%BE%B9%E6%A0%8F.md) - 介绍如何配置overlay模式的侧边栏容器
- [设置embed模式的侧边栏](references/%E8%AE%BE%E7%BD%AEembed%E6%A8%A1%E5%BC%8F%E7%9A%84%E4%BE%A7%E8%BE%B9%E6%A0%8F.md) - 介绍如何配置embed模式的侧边栏容器
- [侧边栏菜单样式](references/%E4%BE%A7%E8%BE%B9%E6%A0%8F%E8%8F%9C%E5%8D%95%E6%A0%B7%E5%BC%8F.md) - 介绍侧边栏一级、二级菜单样式及红点提醒配置
- [设置侧边栏半屏居中对齐样式](references/%E8%AE%BE%E7%BD%AE%E4%BE%A7%E8%BE%B9%E6%A0%8F%E5%8D%8A%E5%B1%8F%E5%B1%85%E4%B8%AD%E5%AF%B9%E9%BD%90%E6%A0%B7%E5%BC%8F.md) - 介绍侧边栏半屏居中对齐布局样式

### 底部页签

- [设置页签栏的分割线](references/%E8%AE%BE%E7%BD%AE%E9%A1%B5%E7%AD%BE%E6%A0%8F%E7%9A%84%E5%88%86%E5%89%B2%E7%BA%BF.md) - 介绍页签栏分割线动态显隐设置
- [设置页签栏的模糊样式](references/%E8%AE%BE%E7%BD%AE%E9%A1%B5%E7%AD%BE%E6%A0%8F%E7%9A%84%E6%A8%A1%E7%B3%8A%E6%A0%B7%E5%BC%8F.md) - 介绍页签栏背景模糊效果设置
- [设置页签栏的悬浮样式](references/%E8%AE%BE%E7%BD%AE%E9%A1%B5%E7%AD%BE%E6%A0%8F%E7%9A%84%E6%82%AC%E6%B5%AE%E6%A0%B7%E5%BC%8F.md) - 介绍页签栏悬浮样式配置
- [设置页签的图标出血样式](references/%E8%AE%BE%E7%BD%AE%E9%A1%B5%E7%AD%BE%E7%9A%84%E5%9B%BE%E6%A0%87%E5%87%BA%E8%A1%80%E6%A0%B7%E5%BC%8F.md) - 介绍页签图标出血设计样式

### 即时操作与核心操作栏

- [设置常驻通知弹窗](references/%E8%AE%BE%E7%BD%AE%E5%B8%B8%E9%A9%BB%E9%80%9A%E7%9F%A5%E5%BC%B9%E7%AA%97.md) - 介绍如何配置常驻型即时操作通知弹窗
- [设置定时通知弹窗](references/%E8%AE%BE%E7%BD%AE%E5%AE%9A%E6%97%B6%E9%80%9A%E7%9F%A5%E5%BC%B9%E7%AA%97.md) - 介绍如何配置定时型即时操作通知弹窗
- [设置有主按钮的组件](references/%E8%AE%BE%E7%BD%AE%E6%9C%89%E4%B8%BB%E6%8C%89%E9%92%AE%E7%9A%84%E7%BB%84%E4%BB%B6.md) - 介绍核心操作栏主按钮展开/收起动效配置
- [设置无主按钮的组件](references/%E8%AE%BE%E7%BD%AE%E6%97%A0%E4%B8%BB%E6%8C%89%E9%92%AE%E7%9A%84%E7%BB%84%E4%BB%B6.md) - 介绍核心操作栏无主按钮样式配置

### 列表

- [设置列表卡片样式](references/%E8%AE%BE%E7%BD%AE%E5%88%97%E8%A1%A8%E5%8D%A1%E7%89%87%E6%A0%B7%E5%BC%8F.md) - 介绍高端列表卡片样式的封装使用
- [设置附带横滑的列表样式](references/%E8%AE%BE%E7%BD%AE%E9%99%84%E5%B8%A6%E6%A8%AA%E6%BB%91%E7%9A%84%E5%88%97%E8%A1%A8%E6%A0%B7%E5%BC%8F.md) - 介绍列表项内置横滑删除动效的实现

### 应用内多窗

- [设置应用内多窗](references/%E8%AE%BE%E7%BD%AE%E5%BA%94%E7%94%A8%E5%86%85%E5%A4%9A%E7%AA%97.md) - 介绍应用内多窗口的配置说明
- [应用内多窗](references/%E5%BA%94%E7%94%A8%E5%86%85%E5%A4%9A%E7%AA%97.md) - 介绍单应用多窗口入口组件MultiWindowEntryInAPP的使用

### HDS沉浸视效

- [点光源效果](references/%E7%82%B9%E5%85%89%E6%BA%90%E6%95%88%E6%9E%9C.md) - 介绍物理光感系统的点光源效果
- [沉浸光感](references/%E6%B2%89%E6%B5%B8%E5%85%89%E6%84%9F.md) - 介绍HDS标题栏和底部页签的沉浸光感材质
- [背景流光](references/%E8%83%8C%E6%99%AF%E6%B5%81%E5%85%89.md) - 介绍背景流光效果的实现
- [双边边缘流光](references/%E5%8F%8C%E8%BE%B9%E8%BE%B9%E7%BC%98%E6%B5%81%E5%85%89.md) - 介绍双边边缘流光效果的实现
- [自带背景的双边流光](references/%E8%87%AA%E5%B8%A6%E8%83%8C%E6%99%AF%E7%9A%84%E5%8F%8C%E8%BE%B9%E6%B5%81%E5%85%89.md) - 介绍适配胶囊组件的自带背景双边流光效果
- [按压阴影](references/%E6%8C%89%E5%8E%8B%E9%98%B4%E5%BD%B1.md) - 介绍按压交互时的背景色变化阴影效果

### 资源与图标能力

- [（推荐）分层图标处理](references/%EF%BC%88%E6%8E%A8%E8%8D%90%EF%BC%89%E5%88%86%E5%B1%82%E5%9B%BE%E6%A0%87%E5%A4%84%E7%90%86.md) - 介绍分层图标的合成、剪切、缩放及描边处理
- [单层图标处理](references/%E5%8D%95%E5%B1%82%E5%9B%BE%E6%A0%87%E5%A4%84%E7%90%86.md) - 介绍单层图标的处理方式
- [怎么获取layeredDrawableDescriptor对象信息？](references/%E6%80%8E%E4%B9%88%E8%8E%B7%E5%8F%96layeredDrawableDescriptor%E5%AF%B9%E8%B1%A1%E4%BF%A1%E6%81%AF%EF%BC%9F.md) - 介绍获取分层图标描述符对象的方法
- [应用加载自定义Symbol](references/%E5%BA%94%E7%94%A8%E5%8A%A0%E8%BD%BD%E8%87%AA%E5%AE%9A%E4%B9%89Symbol.md) - 介绍如何注册应用侧自定义Symbol图标和动效资源
