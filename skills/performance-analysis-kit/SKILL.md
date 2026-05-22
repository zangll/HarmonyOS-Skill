---
name: performance-analysis-kit
description: Performance Analysis Kit 提供应用事件打点、链路跟踪、故障检测、性能监控及调试工具，用于提升HarmonyOS应用质量。当调试崩溃、分析性能瓶颈、监控应用健康状态、记录事件或使用HiLog、HiTraceMeter、hdc等DFX工具时使用本技能。
---

## 功能说明

Performance Analysis Kit（性能分析服务）为开发者提供应用事件、日志、跟踪分析工具，可观测应用运行时状态，用于行为分析、故障分析、安全分析和统计分析，帮助开发者持续改进应用体验。该Kit承载着HarmonyOS DFX子系统面向应用开发者提供的提升应用质量的全部能力。

Performance Analysis Kit提供全面的故障检测能力，包括JS Crash（进程崩溃）、Cpp Crash（C++崩溃）、AppFreeze（应用冻屏）、Resource Leak（资源泄漏）、App Killed（应用终止）、AddrSanitizer（地址越界）和任务超时检测。同时提供功耗检测（CPU高负载）、性能检测（启动耗时、滑动丢帧）等运行时质量监控能力。

在开发调试方面，提供HiLog日志打印、HiAppEvent事件订阅（应用事件和系统事件）、HiTraceMeter性能跟踪、HiTraceChain分布式调用链跟踪、HiChecker检测模式、HiDebug系统调试信息获取、HiCollie业务线程超时检测、错误管理与应用恢复等能力。还提供hdc、hilog、hitrace、hiperf等调试命令工具。所有核心能力均提供ArkTS和C/C++两套开发接口。

## 使用场景

当应用出现崩溃、冻屏、资源泄漏等稳定性问题时使用本Kit的故障检测能力。通过订阅各类系统事件（崩溃事件、冻屏事件、资源泄漏事件等），开发者可以获取故障现场信息，精准定位问题根因。

当需要进行性能优化、功耗分析或运行时监控时使用本Kit。HiTraceMeter可用于性能追踪分析，HiLog用于流水日志记录，HiAppEvent用于事件打点和上报，方便构建端侧APM系统进行线上质量监控。

## 典型场景

- 如何使用HiLog打印和管理应用日志？
- 如何检测和订阅应用崩溃事件（JS Crash、Cpp Crash）？
- 如何检测应用冻屏（AppFreeze）和资源泄漏问题？
- 如何使用HiTraceMeter进行性能跟踪分析？
- 如何使用HiTraceChain实现跨线程/跨进程调用链跟踪？
- 如何订阅系统事件（启动耗时、滑动丢帧、CPU高负载等）？
- 如何使用HiChecker检测线程耗时和资源泄漏？
- 如何使用HiCollie监控业务线程卡死卡顿？
- 如何实现应用的错误管理和自动恢复？
- 如何使用hdc、hilog、hitrace等调试命令工具？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 概述

- [Performance Analysis Kit简介](references/Performance Analysis Kit简介.md) - Kit整体介绍，包括使用场景、能力范围和亮点特征
- [Performance Analysis Kit术语](references/Performance Analysis Kit术语.md) - 日志版本、稳定性、崩溃类型等术语解释
- [简介](references/简介.md) - 故障检测的整体概述，包括各类故障场景介绍

### 故障检测

- [JS Crash（进程崩溃）检测](references/JS Crash（进程崩溃）检测.md) - JS/ArkTS代码异常导致的崩溃检测
- [Cpp Crash（进程崩溃）检测](references/Cpp Crash（进程崩溃）检测.md) - C++代码崩溃信号导致的崩溃检测
- [Resource Leak（资源泄漏）检测](references/Resource Leak（资源泄漏）检测.md) - 应用资源泄漏检测说明
- [AppFreeze（应用冻屏）检测](references/AppFreeze（应用冻屏）检测.md) - 应用无响应或卡死检测说明
- [App Killed（应用终止）检测](references/App Killed（应用终止）检测.md) - 应用进程被系统终止检测说明
- [AddrSanitizer（地址越界）检测](references/AddrSanitizer（地址越界）检测.md) - 非法地址访问检测说明
- [任务超时检测](references/任务超时检测.md) - 任务执行超时检测说明

### 事件订阅（HiAppEvent）

- [事件订阅简介](references/事件订阅简介.md) - HiAppEvent的应用事件和系统事件介绍及三种订阅方式
- [事件订阅（ArkTS）](references/事件订阅（ArkTS）.md) - ArkTS接口的事件订阅开发指导
- [事件订阅（C_C++）](references/事件订阅（C_C++）.md) - C/C++接口的事件订阅开发指导
- [HiAppEvent介绍](references/HiAppEvent介绍.md) - HiAppEvent的功能介绍
- [HiAppEvent常见问题](references/HiAppEvent常见问题.md) - HiAppEvent常见问题解答
- [使用FaultLogExtensionAbility订阅事件](references/使用FaultLogExtensionAbility订阅事件.md) - 通过ExtensionAbility订阅故障事件

### 系统事件订阅

- [崩溃事件介绍](references/崩溃事件介绍.md) - 崩溃系统事件的检测原理和参数说明
- [订阅崩溃事件（ArkTS）](references/订阅崩溃事件（ArkTS）.md) - ArkTS接口订阅崩溃事件
- [订阅崩溃事件（C_C++）](references/订阅崩溃事件（C_C++）.md) - C/C++接口订阅崩溃事件
- [应用冻屏事件介绍](references/应用冻屏事件介绍.md) - 应用冻屏事件的检测原理
- [订阅应用冻屏事件（ArkTS）](references/订阅应用冻屏事件（ArkTS）.md) - ArkTS接口订阅冻屏事件
- [订阅应用冻屏事件（C_C++）](references/订阅应用冻屏事件（C_C++）.md) - C/C++接口订阅冻屏事件
- [资源泄漏事件介绍](references/资源泄漏事件介绍.md) - 资源泄漏事件的检测原理
- [订阅资源泄漏事件（ArkTS）](references/订阅资源泄漏事件（ArkTS）.md) - ArkTS接口订阅资源泄漏事件
- [订阅资源泄漏事件（C_C++）](references/订阅资源泄漏事件（C_C++）.md) - C/C++接口订阅资源泄漏事件
- [地址越界事件介绍](references/地址越界事件介绍.md) - 地址越界事件的检测原理
- [订阅地址越界事件（ArkTS）](references/订阅地址越界事件（ArkTS）.md) - ArkTS接口订阅地址越界事件
- [订阅地址越界事件（C_C++）](references/订阅地址越界事件（C_C++）.md) - C/C++接口订阅地址越界事件
- [应用终止事件介绍](references/应用终止事件介绍.md) - 应用终止事件的检测原理
- [订阅应用终止事件（ArkTS）](references/订阅应用终止事件（ArkTS）.md) - ArkTS接口订阅应用终止事件
- [订阅应用终止事件（C_C++）](references/订阅应用终止事件（C_C++）.md) - C/C++接口订阅应用终止事件
- [主线程超时事件介绍](references/主线程超时事件介绍.md) - 主线程超时事件的检测原理
- [订阅主线程超时事件（ArkTS）](references/订阅主线程超时事件（ArkTS）.md) - ArkTS接口订阅主线程超时事件
- [订阅主线程超时事件（C_C++）](references/订阅主线程超时事件（C_C++）.md) - C/C++接口订阅主线程超时事件
- [任务执行超时事件介绍](references/任务执行超时事件介绍.md) - 任务执行超时事件的检测原理
- [订阅任务执行超时事件（ArkTS）](references/订阅任务执行超时事件（ArkTS）.md) - ArkTS接口订阅任务执行超时事件
- [订阅任务执行超时事件（C_C++）](references/订阅任务执行超时事件（C_C++）.md) - C/C++接口订阅任务执行超时事件
- [启动耗时事件介绍](references/启动耗时事件介绍.md) - 应用启动耗时事件的检测原理
- [订阅启动耗时事件（ArkTS）](references/订阅启动耗时事件（ArkTS）.md) - ArkTS接口订阅启动耗时事件
- [滑动丢帧事件介绍](references/滑动丢帧事件介绍.md) - 滑动丢帧事件的检测原理
- [订阅滑动丢帧事件（ArkTS）](references/订阅滑动丢帧事件（ArkTS）.md) - ArkTS接口订阅滑动丢帧事件
- [CPU高负载事件介绍](references/CPU高负载事件介绍.md) - CPU高负载事件的检测原理
- [订阅CPU高负载事件（ArkTS）](references/订阅CPU高负载事件（ArkTS）.md) - ArkTS接口订阅CPU高负载事件
- [音频卡顿事件介绍](references/音频卡顿事件介绍.md) - 音频卡顿事件的检测原理
- [订阅音频卡顿事件（ArkTS）](references/订阅音频卡顿事件（ArkTS）.md) - ArkTS接口订阅音频卡顿事件
- [订阅音频卡顿事件（C_C++）](references/订阅音频卡顿事件（C_C++）.md) - C/C++接口订阅音频卡顿事件
- [ArkWeb抛滑丢帧事件介绍](references/ArkWeb抛滑丢帧事件介绍.md) - ArkWeb抛滑丢帧事件的检测原理
- [订阅ArkWeb抛滑丢帧事件（ArkTS）](references/订阅ArkWeb抛滑丢帧事件（ArkTS）.md) - ArkTS接口订阅ArkWeb丢帧事件
- [24h功耗器件分解统计事件介绍](references/24h功耗器件分解统计事件介绍.md) - 功耗器件分解统计事件的检测原理
- [订阅24h功耗器件分解统计事件（ArkTS）](references/订阅24h功耗器件分解统计事件（ArkTS）.md) - ArkTS接口订阅功耗统计事件

### 性能与功耗检测

- [性能检测](references/性能检测.md) - 应用性能异常检测概述
- [功耗检测](references/功耗检测.md) - 应用功耗异常检测概述

### 日志（HiLog）

- [使用HiLog打印日志（ArkTS）](references/使用HiLog打印日志（ArkTS）.md) - ArkTS接口流水日志打印开发指导
- [使用HiLog打印日志（C_C++）](references/使用HiLog打印日志（C_C++）.md) - C/C++接口流水日志打印开发指导

### 性能跟踪（HiTraceMeter）

- [HiTraceMeter介绍](references/HiTraceMeter介绍.md) - HiTraceMeter性能跟踪功能介绍
- [使用HiTraceMeter跟踪性能（ArkTS）](references/使用HiTraceMeter跟踪性能（ArkTS）.md) - ArkTS接口性能跟踪开发指导
- [使用HiTraceMeter跟踪性能（C_C++）](references/使用HiTraceMeter跟踪性能（C_C++）.md) - C/C++接口性能跟踪开发指导
- [查看HiTraceMeter日志](references/查看HiTraceMeter日志.md) - HiTraceMeter日志查看方法

### 分布式调用链跟踪（HiTraceChain）

- [HiTraceChain介绍](references/HiTraceChain介绍.md) - HiTraceChain跨线程/跨进程跟踪功能介绍
- [使用HiTraceChain打点（ArkTS）](references/使用HiTraceChain打点（ArkTS）.md) - ArkTS接口调用链打点开发指导
- [使用HiTraceChain打点（C_C++）](references/使用HiTraceChain打点（C_C++）.md) - C/C++接口调用链打点开发指导

### 调试信息与检测

- [HiDebug能力概述](references/HiDebug能力概述.md) - HiDebug获取应用和系统资源使用情况的能力介绍
- [HiDebug接口使用示例(ArkTS)](references/HiDebug接口使用示例(ArkTS).md) - ArkTS接口HiDebug使用示例
- [HiDebug接口使用示例(C_C++)](references/HiDebug接口使用示例(C_C++).md) - C/C++接口HiDebug使用示例
- [使用HiChecker检测问题（ArkTS）](references/使用HiChecker检测问题（ArkTS）.md) - HiChecker检测线程耗时和资源泄漏问题
- [使用HiCollie监控函数执行时间超长问题（C_C++）](references/使用HiCollie监控函数执行时间超长问题（C_C++）.md) - HiCollie监控函数超时
- [使用HiCollie检测业务线程卡死卡顿问题（C_C++）](references/使用HiCollie检测业务线程卡死卡顿问题（C_C++）.md) - HiCollie检测线程卡死卡顿

### 错误管理与恢复

- [错误管理开发指导](references/错误管理开发指导.md) - 捕获应用运行时异常的能力
- [应用恢复开发指导](references/应用恢复开发指导.md) - 应用非预期退出后的状态和数据自恢复

### 调试命令工具

- [hdc](references/hdc.md) - HarmonyOS设备连接器命令工具
- [hilog](references/hilog.md) - 日志查询命令工具
- [hilogtool](references/hilogtool.md) - 日志工具命令
- [hitrace](references/hitrace.md) - 跟踪采集命令工具
- [hiperf](references/hiperf.md) - 性能采样命令工具
- [hiprofiler](references/hiprofiler.md) - 性能分析命令工具
- [hidumper](references/hidumper.md) - 系统信息导出命令工具
- [uinput](references/uinput.md) - 输入事件注入命令工具
- [PrivacyManagerService](references/PrivacyManagerService.md) - 隐私管理服务
