---
name: remote-communication-kit
description: 为HarmonyOS应用提供HTTP网络请求和URPC高性能远程过程调用能力，支持缓存、拦截器、流式传输及断点续传。
---

## 功能说明

Remote Communication Kit（远程通信服务）为HarmonyOS应用提供了场景化的网络请求能力，包括HTTP请求和URPC（Unified Remote Procedure Call）高性能远程过程调用两大核心能力。与Network Kit提供的标准HTTP能力不同，Remote Communication Kit构建了场景化API，强调易用性，开发者可根据需要选择合适的Kit。

HTTP请求能力支持GET、POST、PUT、DELETE、PATCH、OPTIONS、HEAD等多种请求方法，并提供请求拦截、缓存、断点续传、流式传输等高级特性。URPC通信库具备抗弱网传输、多径传输（蜂窝网络和Wi-Fi）等特性，可实现高效的远程函数调用。

开发者可以通过Configuration机制灵活定制DNS解析、代理设置、安全传输、数据传输处理等行为，同时支持拦截器机制实现更丰富的请求/响应定制能力。该Kit同时提供ArkTS和C++两种开发语言的接口支持，满足不同开发场景的需求。

Remote Communication Kit支持Phone、2in1、Tablet、Wearable设备，从5.1.1(19)开始新增支持TV设备。支持模拟器开发，但模拟器不支持URPC能力。

## 使用场景

当你需要在HarmonyOS应用中发送HTTP网络请求（如获取REST API数据、上传下载文件）时，应使用Remote Communication Kit。它提供了比Network Kit更易用的场景化API，并内置缓存、拦截器、断点续传等高级特性，减少开发工作量。

当你需要实现高性能的远程过程调用，特别是在弱网环境下需要抗弱网传输或多径传输能力时，应使用URPC通信库。URPC可以实现简单方便的远程函数调用，适用于对网络质量要求较高的实时通信场景。

## 典型场景

- 如何使用ArkTS发送GET、POST等HTTP网络请求？
- 如何使用C++发送HTTP网络请求？
- 如何取消已发送的网络请求并正确关闭会话？
- 如何使用URPC进行高性能远程过程调用？
- 如何通过Configuration定制DNS解析、代理设置和安全传输行为？
- 如何使用拦截器机制实现请求和响应的高级定制？
- 如何实现HTTP缓存和Session间缓存共享？
- 如何快速实现文件上传与下载功能？
- 如何实现网络请求的暂停、恢复和断点续传？
- 如何基于TracingConfiguration实现网络性能维测？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 入门与概述

- [Remote Communication Kit简介](references/Remote Communication Kit简介.md) - 远程通信服务简介，介绍HTTP请求和URPC通信的基本概念与支持场景
- [开发准备](references/开发准备.md) - 使用Remote Communication Kit前的开发环境配置与准备工作

### 网络请求（ArkTS）

- [发送网络请求（ArkTS）](references/发送网络请求（ArkTS）.md) - 使用ArkTS语言发送HTTP网络请求的开发指导
- [取消网络请求（ArkTS）](references/取消网络请求（ArkTS）.md) - 使用ArkTS语言取消已发送的网络请求
- [关闭会话（ArkTS）](references/关闭会话（ArkTS）.md) - 使用ArkTS语言关闭HTTP会话

### 网络请求（C++）

- [发送网络请求（C++）](references/发送网络请求（C++）.md) - 使用C++语言发送HTTP网络请求的开发指导
- [取消网络请求（C++）](references/取消网络请求（C++）.md) - 使用C++语言取消已发送的网络请求
- [关闭会话（C++）](references/关闭会话（C++）.md) - 使用C++语言关闭HTTP会话

### URPC远程调用

- [使用URPC进行远程程序调用](references/使用URPC进行远程程序调用.md) - 使用URPC进行高性能远程过程调用的开发指导

### Configuration配置定制

- [DnsConfiguration：定制DNS](references/DnsConfiguration：定制DNS.md) - 自定义DNS服务器或配置静态DNS规则
- [ProxyConfiguration：定制代理](references/ProxyConfiguration：定制代理.md) - 定制网络代理配置
- [SecurityConfiguration：定制安全传输行为](references/SecurityConfiguration：定制安全传输行为.md) - 定制SSL/TLS安全传输相关配置，如自定义证书校验、忽略SSL校验等
- [TransferConfiguration：定制数据传输](references/TransferConfiguration：定制数据传输.md) - 定制数据传输相关配置
- [ProcessingConfiguration：定制处理行为](references/ProcessingConfiguration：定制处理行为.md) - 定制请求/响应的处理行为
- [通过配置Configuration优化传输性能](references/通过配置Configuration优化传输性能.md) - 通过Configuration配置优化网络传输性能

### 高级特性

- [拦截器：更丰富、更高阶的定制能力](references/拦截器：更丰富、更高阶的定制能力.md) - 使用拦截器机制拦截请求和响应，实现高级定制
- [自定义缓存拦截器](references/自定义缓存拦截器.md) - 自定义缓存拦截器的开发指导
- [HTTP缓存基本功能](references/HTTP缓存基本功能.md) - HTTP缓存的基本功能介绍与使用方法
- [Session间缓存共享](references/Session间缓存共享.md) - 不同会话之间的缓存共享机制
- [流式传输](references/流式传输.md) - 流式数据传输的开发指导
- [快速实现上传下载](references/快速实现上传下载.md) - 快速实现文件上传与下载功能
- [实现请求暂停、恢复与断点续传](references/实现请求暂停、恢复与断点续传.md) - 实现网络请求的暂停、恢复和断点续传功能
- [基于TracingConfiguration实现性能维测](references/基于TracingConfiguration实现性能维测.md) - 基于TracingConfiguration实现网络性能监测与诊断
