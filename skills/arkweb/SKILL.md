---
name: arkweb
description: ArkWeb提供Web组件用于在HarmonyOS应用中展示网页内容，支持页面加载、JavaScript交互、安全隐私管理、媒体播放、文件管理、DevTools调试以及同层渲染等高级渲染能力。
---

## 功能说明

ArkWeb（方舟Web）提供Web组件，用于在HarmonyOS应用中显示Web页面内容。常见使用场景包括应用集成Web页面、浏览器网页浏览、小程序渲染等。Web组件基于Chromium内核开发，HarmonyOS 6.0默认使用M132内核版本，提供完整的W3C标准支持。

ArkWeb提供丰富的Web页面控制能力。页面加载与管理方面，支持声明式和离屏加载Web页面、页面跳转与历史记录导航、前进后退缓存、页面访问加速、新窗口打开、跨窗口迁移、离线Web组件使用等。与前端页面交互方面，支持应用侧与Web页面建立数据通道、应用侧调用前端JavaScript函数、前端页面调用应用侧函数、浏览器扩展与应用通信等双向交互能力。网络请求方面，支持拦截Web组件网络请求、自定义页面请求响应、User-Agent设置等。

安全与隐私方面，ArkWeb提供位置权限管理、Cookie及数据存储管理、隐私模式（无痕浏览）、Web深色模式适配、坚盾守护安全模式、智能防跟踪、广告过滤、模拟点击检测等能力。页面显示方面，支持网页弹框处理、内容滚动、缩放管理、手势交互、拖拽交互、焦点管理、嵌套滚动、软键盘对接、安全区域避让、菜单处理、智能分词、剪贴板交互等。此外还支持文件上传下载、PDF预览与打印、媒体托管播放、摄像头麦克风访问、视频沉浸式全屏和画中画、同层渲染、Web组件大小自适应等高级能力。维测方面提供DevTools调试、Crashpad崩溃信息收集、Web白屏问题定位、Hypium自动化测试等工具。

## 使用场景

当应用需要嵌入和显示Web页面内容时，请使用ArkWeb的Web组件。适用于应用内嵌Web页面、浏览器应用、小程序宿主应用等场景。当应用需要与Web前端页面进行JavaScript双向交互时，请使用ArkWeb的应用侧与前端页面数据通道和函数调用能力。

当应用需要实现Web内容的安全与隐私保护时，请使用ArkWeb提供的权限管理、Cookie管理、隐私模式、广告拦截、防跟踪等能力。当需要调试Web页面或排查Web组件问题时，请使用DevTools调试工具和Crashpad崩溃信息收集功能。当应用需要处理Web页面的媒体播放、文件操作、打印等特定场景时，请使用ArkWeb对应的能力。

## 典型场景

- 如何使用Web组件加载和显示Web页面
- 如何实现应用侧与Web前端页面的JavaScript双向调用
- 如何管理Web组件的Cookie和数据存储
- 如何拦截Web组件发起的网络请求并自定义响应
- 如何使用隐私模式、广告过滤和智能防跟踪保护用户隐私
- 如何实现Web页面的深色模式适配
- 如何使用DevTools调试Web页面和定位Web白屏问题
- 如何实现Web组件的同层渲染和画中画功能
- 如何处理Web组件中的文件上传下载和PDF预览
- 如何优化Web页面跳转过程中的页面闪烁现象

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### Kit简介与架构

- [ArkWeb简介](references/ArkWeb简介.md) - 介绍ArkWeb的能力范围、使用场景、权限要求和约束限制
- [ArkWeb进程](references/ArkWeb进程.md) - 说明ArkWeb的多进程架构设计
- [Web组件的生命周期](references/Web组件的生命周期.md) - 说明Web组件的生命周期状态变化过程

### 页面加载与管理

- [使用Web组件加载页面](references/使用Web组件加载页面.md) - 说明Web页面的加载方式和开发指导
- [管理页面跳转及浏览记录导航](references/管理页面跳转及浏览记录导航.md) - 说明页面跳转与浏览历史记录的导航管理方法
- [设置Web组件前进后退缓存](references/设置Web组件前进后退缓存.md) - 说明前进后退缓存的配置方法
- [加速Web页面的访问](references/加速Web页面的访问.md) - 说明Web页面访问加速的优化方法
- [在新窗口中打开页面](references/在新窗口中打开页面.md) - 说明如何在新窗口中打开Web页面
- [Web组件在不同的窗口间迁移](references/Web组件在不同的窗口间迁移.md) - 说明Web组件在不同窗口间迁移的方法
- [使用离线Web组件](references/使用离线Web组件.md) - 说明离线Web组件的使用方法
- [解决Web组件本地资源跨域问题](references/解决Web组件本地资源跨域问题.md) - 说明Web组件本地资源跨域问题的解决方案

### 与前端页面交互

- [建立应用侧与前端页面数据通道](references/建立应用侧与前端页面数据通道.md) - 说明如何在ArkTS中建立应用与Web页面的数据通道
- [建立应用侧与前端页面数据通道(C_C++)](references/建立应用侧与前端页面数据通道(C_C++).md) - 说明如何在C/C++中建立应用与Web页面的数据通道
- [应用侧调用前端页面函数](references/应用侧调用前端页面函数.md) - 说明应用侧如何调用Web页面的JavaScript函数
- [前端页面调用应用侧函数](references/前端页面调用应用侧函数.md) - 说明Web页面的JavaScript如何调用应用侧函数
- [应用侧与前端页面的相互调用(C_C++)](references/应用侧与前端页面的相互调用(C_C++).md) - 说明C/C++中应用侧与前端页面的相互调用方法
- [使用WebNativeMessagingExtensionAbility组件实现浏览器扩展和应用通信场景](references/使用WebNativeMessagingExtensionAbility组件实现浏览器扩展和应用通信场景.md) - 说明浏览器扩展与应用通信的实现方法

### 网络与请求

- [拦截Web组件发起的网络请求](references/拦截Web组件发起的网络请求.md) - 说明如何拦截Web组件发起的网络请求
- [自定义页面请求响应](references/自定义页面请求响应.md) - 说明如何自定义页面请求的响应处理
- [User-Agent开发指导](references/User-Agent开发指导.md) - 说明User-Agent的设置和开发方法

### 安全与隐私

- [管理位置权限](references/管理位置权限.md) - 说明Web组件位置权限的管理方法
- [管理Cookie及数据存储](references/管理Cookie及数据存储.md) - 说明Cookie和数据存储的管理方法
- [使用隐私模式](references/使用隐私模式.md) - 说明无痕浏览隐私模式的使用方法
- [Web深色模式适配](references/Web深色模式适配.md) - 说明Web页面的深色模式适配方法
- [坚盾守护模式](references/坚盾守护模式.md) - 说明坚盾守护安全模式的使用方法
- [使用智能防跟踪功能](references/使用智能防跟踪功能.md) - 说明智能防跟踪功能的使用方法
- [使用Web组件的广告过滤功能](references/使用Web组件的广告过滤功能.md) - 说明Web组件广告过滤功能的使用方法
- [Web应用模拟点击检测](references/Web应用模拟点击检测.md) - 说明Web应用模拟点击行为的检测方法

### 页面显示与交互

- [使用Web组件显示网页弹框](references/使用Web组件显示网页弹框.md) - 说明网页弹框的显示处理方法
- [Web页面显示内容滚动](references/Web页面显示内容滚动.md) - 说明Web页面内容的滚动控制方法
- [使用Web组件管理网页缩放](references/使用Web组件管理网页缩放.md) - 说明网页缩放的管理方法
- [使用Web组件的手势与应用交互](references/使用Web组件的手势与应用交互.md) - 说明Web组件手势与应用交互的实现方法
- [使用Web组件的拖拽功能与网页交互](references/使用Web组件的拖拽功能与网页交互.md) - 说明Web组件拖拽功能与网页交互的实现方法
- [Web组件焦点管理](references/Web组件焦点管理.md) - 说明Web组件焦点管理的方法
- [Web组件嵌套滚动](references/Web组件嵌套滚动.md) - 说明Web组件嵌套滚动的处理方法
- [Web组件对接软键盘](references/Web组件对接软键盘.md) - 说明Web组件与软键盘的对接方法
- [网页中安全区域计算和避让适配](references/网页中安全区域计算和避让适配.md) - 说明网页中安全区域的计算和避让适配方法
- [使用Web组件菜单处理网页内容](references/使用Web组件菜单处理网页内容.md) - 说明使用Web组件菜单处理网页内容的方法
- [使用Web组件的智能分词能力](references/使用Web组件的智能分词能力.md) - 说明Web组件智能分词能力的使用方法
- [使用Web组件与系统剪贴板交互处理网页内容](references/使用Web组件与系统剪贴板交互处理网页内容.md) - 说明Web组件与系统剪贴板交互处理网页内容的方法

### 文件与媒体

- [使用Web组件的下载能力](references/使用Web组件的下载能力.md) - 说明Web组件文件下载能力的使用方法
- [使用Web组件上传文件](references/使用Web组件上传文件.md) - 说明Web组件文件上传的使用方法
- [使用Web组件的PDF文档预览能力](references/使用Web组件的PDF文档预览能力.md) - 说明Web组件PDF文档预览功能的使用方法
- [使用Web组件打印前端页面](references/使用Web组件打印前端页面.md) - 说明Web组件打印前端页面的方法
- [使用Web组件保存前端页面为PDF](references/使用Web组件保存前端页面为PDF.md) - 说明使用Web组件将前端页面保存为PDF的方法
- [托管网页中的媒体播放](references/托管网页中的媒体播放.md) - 说明网页中媒体播放的托管管理方法
- [在Web中打开摄像头和麦克风](references/在Web中打开摄像头和麦克风.md) - 说明在Web中访问摄像头和麦克风的方法
- [Web组件支持视频沉浸式全屏播放](references/Web组件支持视频沉浸式全屏播放.md) - 说明Web组件视频沉浸式全屏播放的实现方法
- [Web组件支持画中画](references/Web组件支持画中画.md) - 说明Web组件画中画功能的实现方法
- [使用运动和方向传感器监测设备状态](references/使用运动和方向传感器监测设备状态.md) - 说明使用运动和方向传感器监测设备状态的方法

### 渲染与布局

- [Web组件渲染模式](references/Web组件渲染模式.md) - 说明Web组件的渲染模式选择
- [Web组件大小自适应页面内容布局](references/Web组件大小自适应页面内容布局.md) - 说明Web组件大小自适应页面内容布局的实现方法
- [同层渲染](references/同层渲染.md) - 说明Web组件同层渲染能力的实现方法

### 调试与维测

- [使用DevTools工具调试前端页面](references/使用DevTools工具调试前端页面.md) - 说明使用DevTools工具调试Web前端页面的方法
- [使用Crashpad收集Web组件崩溃信息](references/使用Crashpad收集Web组件崩溃信息.md) - 说明使用Crashpad收集Web组件崩溃信息的方法
- [定位与解决Web白屏问题](references/定位与解决Web白屏问题.md) - 说明Web白屏问题的定位和解决方法
- [获取网页内容高度](references/获取网页内容高度.md) - 说明如何获取网页内容高度
- [优化跳转至新Web组件过程中的页面闪烁现象](references/优化跳转至新Web组件过程中的页面闪烁现象.md) - 说明如何优化跳转至新Web组件过程中的页面闪烁现象
- [使用Hypium实现ArkWeb自动化测试](references/使用Hypium实现ArkWeb自动化测试.md) - 说明使用Hypium实现ArkWeb自动化测试的方法
