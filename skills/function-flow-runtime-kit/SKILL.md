---
name: function-flow-runtime-kit
description: 提供基于任务的并发编程框架 FFRT，通过串行队列、并发队列、任务依赖图和任务伙伴协作简化并行编程。采用协程执行方式提升线程利用率和多核资源利用率，提供 C 和 C++ 双套 API，并内置超时和长耗时任务监测诊断能力。
---

## 功能说明

Function Flow Runtime Kit（函数流运行时服务，简称 FFRT）是一种并发编程框架，旨在简化并发编程和任务调度的复杂性。FFRT 采用基于任务的调度方式，开发者只需关注任务及其依赖关系而无需处理底层的线程和计算资源；同时采用基于协程的任务执行方式，可以提高任务并行度、提升线程利用率并充分利用多核平台的计算资源，保证系统对所有资源的集约化管理，最终解决系统线程资源滥用问题。

FFRT 编程模型具有三大核心特性。Task-Based（以任务方式组织应用）特性允许开发者以任务粒度组织应用程序，任务之间可直接指定依赖关系或通过数据对象表达依赖，支持任务嵌套形成父子任务关系，多任务支持同步操作（等待、锁、条件变量等）。Queue-Enabled（队列约束执行）特性提供串行队列（确保任务按提交顺序依次执行，适用于保持特定执行顺序的任务流）和并发队列（允许多个任务同时执行并支持约束整体并发度，适用于并行计算和高效利用多核处理器）。Graph-Driven（图驱动调度）特性支持通过任务依赖（Task Dependence）和数据依赖（Data Flow）两种方式构建任务依赖图，管理复杂任务关系实现高效调度。

此外，FFRT 还提供任务伙伴（Job Partner）功能，支持多线程协作和动态并发调度。FFRT 同时提供 C 和 C++ 两套 API，并内置超时监测和长耗时任务监测等维测机制，帮助开发者快速定位性能问题。该 Kit 支持模拟器运行调试。

## 使用场景

当您需要开发高性能并发应用，希望以任务为单位组织程序逻辑而避免直接管理线程的复杂性时，应使用 Function Flow Runtime Kit。相比传统线程编程模型，FFRT 在用户态以协程方式调度执行，调度开销更小，且由运行时负责工作线程池的创建和管理，可有效避免线程资源滥用和负载不均问题。

当您的应用包含复杂任务依赖关系、需要精细控制任务执行顺序和并发度、或需要通过任务依赖图管理多任务协作时，应使用该 Kit 提供的串行队列、并发队列和图依赖并发能力。此外，当您需要对多线程任务进行协作调度时，可使用任务伙伴功能。

## 典型场景

- 如何使用串行队列确保任务按提交顺序依次执行
- 如何使用并发队列实现多任务并行计算并控制并发度
- 如何通过任务依赖和数据依赖构建任务依赖图实现复杂任务调度
- 如何使用任务伙伴（Job Partner）功能实现多线程协作调度
- 如何使用C和C++ API分别开发FFRT并发程序
- 如何利用FFRT的超时监测和长耗时任务监测等维测机制定位性能问题
- FFRT相比传统线程编程模型有哪些优势

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### Kit 概述

- [Function Flow Runtime Kit概述](references/Function%20Flow%20Runtime%20Kit概述.md) - 介绍 FFRT 的基本概念、两种编程模型对比以及 Task-Based、Queue-Enabled、Graph-Driven 三大编程模型特性
- [Function Flow Runtime并发范式](references/Function%20Flow%20Runtime并发范式.md) - 介绍串行队列、并发队列、图依赖并发和任务伙伴四种并发范式的原理与使用说明

### 开发指导

- [Function Flow Runtime开发指导](references/Function%20Flow%20Runtime开发指导.md) - 提供 FFRT 的开发指导，包括维测功能、超时监测和长耗时任务监测等诊断能力

### API 参考

- [Function Flow Runtime C API](references/Function%20Runtime%20C%20API.md) - 提供 FFRT 的 C 语言 API 详细参考文档
- [Function Flow Runtime并发队列(C)](references/Function%20Flow%20Runtime并发队列(C).md) - 提供 C 语言并发队列的开发样例和代码示例
- [Function Flow Runtime并发队列(C++)](references/Function%20Flow%20Runtime并发队列(C++).md) - 提供 C++ 并发队列的开发样例和代码示例
- [Function Flow Runtime串行队列(C)](references/Function%20Flow%20Runtime串行队列(C).md) - 提供 C 语言串行队列的开发样例和代码示例
- [Function Flow Runtime串行队列(C++)](references/Function%20Flow%20Runtime串行队列(C++).md) - 提供 C++ 串行队列的开发样例和代码示例
- [Function Flow Runtime图依赖并发(C)](references/Function%20Flow%20Runtime图依赖并发(C).md) - 提供 C 语言图依赖并发的开发样例和代码示例
- [Function Flow Runtime图依赖并发(C++)](references/Function%20Flow%20Runtime图依赖并发(C++).md) - 提供 C++ 图依赖并发的开发样例和代码示例
- [Function Flow Runtime任务伙伴(C++)](references/Function%20Flow%20Runtime任务伙伴(C++).md) - 提供 C++ 任务伙伴功能的开发样例和代码示例
