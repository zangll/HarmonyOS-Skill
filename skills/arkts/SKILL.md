---
name: arkts
description: ArkTS是HarmonyOS应用开发的主要编程语言，基于TypeScript扩展了增强并发能力（TaskPool、Worker、Sendable）、基础类库、字节码编译、代码混淆（ArkGuard）及模块加载能力。
---

## 功能说明

ArkTS是HarmonyOS应用开发的官方高级语言，基于TypeScript生态扩展，保持了TS的基本风格，同时通过规范定义强化开发期静态检查和分析，提升代码健壮性，并实现更好的程序执行稳定性和性能。ArkTS基础类库增强了语言的基础功能，提供高精度浮点运算、二进制Buffer、XML生成解析转换、JSON扩展库（ASON）、多种容器库（线性容器和非线性容器）等能力，协助开发者简化开发工作。

并发编程是ArkTS的核心增强能力。ArkTS提供异步并发（Promise和async/await）和多线程并发两种处理策略。多线程方面提供TaskPool和Worker两种API：TaskPool适用于独立的耗时任务、多个耗时任务并发执行等场景；Worker适用于常驻任务、需要与宿主线程即时消息通信的场景。ArkTS进一步提出Sendable概念，支持对象在并发实例间的引用传递，包含Sendable对象、共享模块、共享容器、异步锁、异步等待等机制，大幅提升ArkTS对象在并发实例间的通信性能。

方舟编译运行时（ArkCompiler）是ArkTS的运行基础，包含编译工具链（将ArkTS编译为方舟字节码）和运行时两部分。方舟字节码有独立的文件格式和函数命名规则。ArkGuard提供源码混淆和字节码混淆两层代码保护能力，防止应用代码被逆向分析。模块加载方面，支持延迟加载（lazy import）、动态加载、静态和动态方式加载Native模块、基于Node-API加载模块等多种加载策略，并支持模块加载副作用的优化。

## 使用场景

当开发HarmonyOS应用时，ArkTS是必须使用的编程语言。无论是UI开发、业务逻辑编写还是系统能力调用，都需要使用ArkTS语言。当应用中存在耗时任务（CPU密集型、I/O密集型）需要避免阻塞UI主线程时，请使用TaskPool或Worker进行多线程并发处理。当需要在线程间高效传递数据时，请使用Sendable对象和共享容器。

当需要对应用代码进行混淆保护以防止逆向工程时，请使用ArkGuard的源码混淆或字节码混淆能力。当需要优化应用的启动性能和模块加载效率时，请使用延迟加载和动态加载能力。当需要进行ArkTS与C/C++的跨语言交互时，请使用Node-API或静态/动态加载Native模块的方式。

## 典型场景

- 如何选择TaskPool和Worker进行多线程并发开发
- 如何使用Sendable对象实现线程间高性能数据传递
- 如何使用异步锁和异步等待解决并发场景下的数据同步问题
- 如何使用ArkGuard进行源码混淆和字节码混淆保护应用代码
- 如何使用延迟加载（lazy import）优化应用启动性能
- 如何实现ArkTS与C/C++的跨语言交互和Native模块加载
- 如何使用XML/JSON/ASON进行数据解析与生成
- 如何使用容器类库（线性容器、非线性容器）管理数据
- 如何排查TaskPool任务不执行等并发常见问题
- 如何使用方舟字节码和Disassembler反汇编工具进行调试分析

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介与概述

- [ArkTS简介](references/ArkTS简介.md) - 介绍ArkTS语言的定位、特性和与TypeScript的关系
- [ArkTS跨语言交互](references/ArkTS跨语言交互.md) - 说明ArkTS与C/C++等语言的跨语言交互机制
- [ArkTS基础类库概述](references/ArkTS基础类库概述.md) - 概述ArkTS基础类库的功能和使用场景

### 并发编程

- [并发概述](references/并发概述.md) - 介绍并发编程的基本概念、API选择策略和适用场景
- [异步并发 (Promise和async_await)](references/异步并发 (Promise和async_await).md) - 说明如何使用Promise和async/await进行异步并发编程
- [多线程并发概述](references/多线程并发概述.md) - 介绍多线程并发的基本概念和API选择
- [TaskPool简介](references/TaskPool简介.md) - 介绍TaskPool并发API的基本概念和特性
- [Worker简介](references/Worker简介.md) - 介绍Worker并发API的基本概念和特性
- [TaskPool和Worker的对比 (TaskPool和Worker)](references/TaskPool和Worker的对比 (TaskPool和Worker).md) - 对比TaskPool和Worker的特性帮助开发者选择合适的并发API
- [应用多线程开发概述](references/应用多线程开发概述.md) - 概述应用多线程开发的整体策略和最佳实践
- [并发常见问题](references/并发常见问题.md) - 汇总并发编程中的常见问题及排查方法

### 并发场景与开发指导

- [耗时任务并发场景简介](references/耗时任务并发场景简介.md) - 介绍耗时任务并发场景的分类和特点
- [长时任务并发场景简介](references/长时任务并发场景简介.md) - 介绍长时任务并发场景的特点和适用情况
- [常驻任务并发场景简介](references/常驻任务并发场景简介.md) - 介绍常驻任务并发场景的特点和适用情况
- [CPU密集型任务开发指导 (TaskPool和Worker)](references/CPU密集型任务开发指导 (TaskPool和Worker).md) - 指导如何使用TaskPool和Worker处理CPU密集型任务
- [I_O密集型任务开发指导 (TaskPool)](references/I_O密集型任务开发指导 (TaskPool).md) - 指导如何使用TaskPool处理I/O密集型任务
- [同步任务开发指导 (TaskPool和Worker)](references/同步任务开发指导 (TaskPool和Worker).md) - 指导如何使用TaskPool和Worker处理同步任务
- [长时任务开发指导（TaskPool）](references/长时任务开发指导（TaskPool）.md) - 指导如何使用TaskPool开发长时任务
- [常驻任务开发指导（Worker）](references/常驻任务开发指导（Worker）.md) - 指导如何使用Worker开发常驻任务

### 并发高级场景

- [使用TaskPool执行独立的耗时任务](references/使用TaskPool执行独立的耗时任务.md) - 说明如何使用TaskPool执行单个独立的耗时任务
- [使用TaskPool执行多个耗时任务](references/使用TaskPool执行多个耗时任务.md) - 说明如何使用TaskPool并发执行多个耗时任务
- [TaskPool指定任务并发度场景](references/TaskPool指定任务并发度场景.md) - 说明如何指定TaskPool任务的并发度
- [多线程取消TaskPool任务场景](references/多线程取消TaskPool任务场景.md) - 说明如何在多线程场景中取消TaskPool任务
- [Worker常驻线程通过TaskPool进行多任务并发处理](references/Worker常驻线程通过TaskPool进行多任务并发处理.md) - 说明Worker常驻线程如何配合TaskPool进行多任务并发处理
- [TaskPool任务与宿主线程通信](references/TaskPool任务与宿主线程通信.md) - 说明TaskPool任务如何与宿主线程进行通信
- [Worker和宿主线程的即时消息通信](references/Worker和宿主线程的即时消息通信.md) - 说明Worker如何与宿主线程进行即时消息通信
- [Worker同步调用宿主线程的接口](references/Worker同步调用宿主线程的接口.md) - 说明Worker如何同步调用宿主线程的接口
- [多级Worker间高性能消息通信](references/多级Worker间高性能消息通信.md) - 说明多级Worker之间如何进行高性能消息通信

### Sendable并发对象

- [Sendable对象简介](references/Sendable对象简介.md) - 介绍Sendable对象的基本概念和设计目标
- [Sendable使用规则与约束](references/Sendable使用规则与约束.md) - 说明Sendable对象的使用规则和约束条件
- [Sendable使用场景](references/Sendable使用场景.md) - 介绍Sendable对象的典型使用场景
- [Sendable对象冻结](references/Sendable对象冻结.md) - 说明Sendable对象的冻结机制和使用方法
- [异步锁](references/异步锁.md) - 说明异步锁的使用方法和适用场景
- [异步等待](references/异步等待.md) - 说明异步等待机制的使用方法
- [共享模块](references/共享模块.md) - 说明共享模块的概念和使用方法
- [共享容器](references/共享容器.md) - 说明共享容器的类型和使用方法
- [C++线程间数据共享场景](references/C++线程间数据共享场景.md) - 说明C++线程间数据共享的开发场景

### 线程间通信

- [ArkTS线程间通信概述](references/ArkTS线程间通信概述.md) - 概述ArkTS线程间通信的机制和方式
- [线程间通信对象概述](references/线程间通信对象概述.md) - 概述线程间通信支持的对象类型
- [普通对象](references/普通对象.md) - 说明普通对象在线程间通信中的传输方式
- [ArrayBuffer对象](references/ArrayBuffer对象.md) - 说明ArrayBuffer对象在线程间通信中的传输方式
- [SharedArrayBuffer对象](references/SharedArrayBuffer对象.md) - 说明SharedArrayBuffer对象在线程间通信中的使用方法
- [容器类对象](references/容器类对象.md) - 说明容器类对象在线程间通信中的传输方式
- [Transferable对象（NativeBinding对象）](references/Transferable对象（NativeBinding对象）.md) - 说明Transferable对象的线程间传输机制
- [自定义Native Transferable对象的多线程操作场景](references/自定义Native Transferable对象的多线程操作场景.md) - 说明自定义Native Transferable对象的多线程操作方法
- [自定义Native Sendable对象的多线程操作场景](references/自定义Native Sendable对象的多线程操作场景.md) - 说明自定义Native Sendable对象的多线程操作方法

### 高级应用场景

- [获取最近访问列表场景](references/获取最近访问列表场景.md) - 说明获取最近访问列表的并发开发实践
- [批量数据写数据库场景](references/批量数据写数据库场景.md) - 说明批量数据写数据库的并发开发实践
- [全局配置项功能场景](references/全局配置项功能场景.md) - 说明全局配置项功能的并发开发实践
- [业务模块并发加载场景](references/业务模块并发加载场景.md) - 说明业务模块并发加载的开发实践
- [ArkUI瀑布流渲染场景](references/ArkUI瀑布流渲染场景.md) - 说明ArkUI瀑布流渲染的并发优化实践
- [ArkUI数据更新场景](references/ArkUI数据更新场景.md) - 说明ArkUI数据更新的并发优化实践

### 模块加载

- [模块化运行简介](references/模块化运行简介.md) - 介绍模块化运行机制的基本概念
- [模块加载副作用及优化](references/模块加载副作用及优化.md) - 说明模块加载副作用的概念和优化方法
- [延迟加载（lazy import）](references/延迟加载（lazy import）.md) - 说明模块延迟加载的使用方法和优化效果
- [动态加载](references/动态加载.md) - 说明模块动态加载的使用方法
- [静态方式加载Native模块](references/静态方式加载Native模块.md) - 说明如何以静态方式加载Native模块
- [基于Node-API加载模块](references/基于Node-API加载模块.md) - 说明如何基于Node-API加载模块
- [同步方式动态加载Native模块](references/同步方式动态加载Native模块.md) - 说明如何以同步方式动态加载Native模块

### 方舟字节码

- [方舟字节码概述](references/方舟字节码概述.md) - 介绍方舟字节码的基本概念和作用
- [方舟字节码基本原理](references/方舟字节码基本原理.md) - 说明方舟字节码的基本原理和运行机制
- [方舟字节码文件格式](references/方舟字节码文件格式.md) - 说明方舟字节码文件的格式规范
- [方舟字节码函数命名规则](references/方舟字节码函数命名规则.md) - 说明方舟字节码中函数的命名规则
- [方舟字节码生成常见问题](references/方舟字节码生成常见问题.md) - 汇总方舟字节码生成过程中的常见问题
- [编译期自定义修改方舟字节码](references/编译期自定义修改方舟字节码.md) - 说明如何在编译期自定义修改方舟字节码

### ArkGuard源码混淆

- [ArkGuard源码混淆工具概述](references/ArkGuard源码混淆工具概述.md) - 介绍ArkGuard源码混淆工具的功能和特性
- [ArkGuard混淆原理及功能](references/ArkGuard混淆原理及功能.md) - 说明ArkGuard源码混淆的工作原理和支持的功能
- [ArkGuard混淆开启指南](references/ArkGuard混淆开启指南.md) - 指导如何开启ArkGuard源码混淆
- [ArkGuard混淆常见问题](references/ArkGuard混淆常见问题.md) - 汇总ArkGuard源码混淆的常见问题及解决方法
- [不同包类型的源码混淆建议](references/不同包类型的源码混淆建议.md) - 针对不同包类型给出源码混淆的配置建议

### ArkGuard字节码混淆

- [ArkGuard字节码混淆工具概述](references/ArkGuard字节码混淆工具概述.md) - 介绍ArkGuard字节码混淆工具的功能和特性
- [ArkGuard字节码混淆原理及功能](references/ArkGuard字节码混淆原理及功能.md) - 说明ArkGuard字节码混淆的工作原理和支持的功能
- [ArkGuard字节码混淆开启指南](references/ArkGuard字节码混淆开启指南.md) - 指导如何开启ArkGuard字节码混淆
- [ArkGuard字节码混淆常见问题](references/ArkGuard字节码混淆常见问题.md) - 汇总ArkGuard字节码混淆的常见问题及解决方法
- [不同包类型的字节码混淆建议](references/不同包类型的字节码混淆建议.md) - 针对不同包类型给出字节码混淆的配置建议

### 编译工具链

- [ArkTS编译工具链概述](references/ArkTS编译工具链概述.md) - 概述ArkTS编译工具链的组成和功能
- [在build-profile.json5中配置arkOptions](references/在build-profile.json5中配置arkOptions.md) - 说明如何在构建配置文件中配置arkOptions编译选项
- [Disassembler反汇编工具](references/Disassembler反汇编工具.md) - 介绍Disassembler反汇编工具的使用方法

### 运行时

- [ArkTS运行时概述](references/ArkTS运行时概述.md) - 概述ArkTS运行时的组成和功能
- [ArkTS运行时常见问题](references/ArkTS运行时常见问题.md) - 汇总ArkTS运行时的常见问题及解决方法
- [GC垃圾回收](references/GC垃圾回收.md) - 说明ArkTS的垃圾回收机制和工作原理

### 基础类库

- [XML概述](references/XML概述.md) - 概述XML功能模块的能力范围
- [XML解析](references/XML解析.md) - 说明如何进行XML数据解析
- [XML生成](references/XML生成.md) - 说明如何生成XML数据
- [XML转换](references/XML转换.md) - 说明如何进行XML数据转换
- [ASON解析与生成](references/ASON解析与生成.md) - 说明ASON（ArkTS JSON扩展）的解析与生成方法
- [JSON扩展库](references/JSON扩展库.md) - 介绍JSON扩展库的功能和使用方法
- [Buffer与FastBuffer](references/Buffer与FastBuffer.md) - 说明Buffer和FastBuffer的使用方法和区别
- [容器类库概述](references/容器类库概述.md) - 概述容器类库的功能和分类
- [线性容器](references/线性容器.md) - 说明线性容器的类型和使用方法
- [非线性容器](references/非线性容器.md) - 说明非线性容器的类型和使用方法
- [基础库常见问题](references/基础库常见问题.md) - 汇总基础类库使用中的常见问题及解决方法
