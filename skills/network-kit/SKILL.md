---
name: network-kit
description: 综合网络服务，提供HTTP请求、WebSocket、Socket（TCP/UDP/TLS）、连接管理、DNS解析、MDNS发现、VPN、防火墙配置和流量统计能力，支持ArkTS和C/C++开发接口。
---

## 功能说明

Network Kit（网络服务）是HarmonyOS网络基础能力的核心服务，主要提供HTTP数据请求、WebSocket连接、Socket连接、网络连接管理、MDNS管理、VPN连接、网络防火墙、流量统计等网络基础能力。该Kit同时提供ArkTS和C/C++两种开发接口。

在HTTP数据请求方面，支持GET、POST、OPTIONS、HEAD、PUT、DELETE等常见方法，提供标准请求（HttpRequest.request）和流式传输（HttpRequest.requestInstream）两种方式，从API version 22开始还支持HTTP拦截器在请求生命周期中插入自定义逻辑。WebSocket支持建立客户端与服务端的双向持久连接，适用于实时性要求高的在线聊天、实时游戏等场景。Socket连接支持TCP、UDP、Multicast和TLS协议进行数据传输。

网络连接管理提供WiFi/蜂窝/Ethernet等多网络连接优先级管理、网络质量评估、网络连接状态监听、连接信息查询和DNS解析等功能。MDNS（多播DNS）提供局域网内本地服务的添加、删除、发现和解析能力。VPN支持创建虚拟专用网络客户端、配置虚拟网卡和路由信息。流量管理提供基于网卡和UID的数据流量统计能力。网络防火墙提供防火墙规则配置和管理能力。扩展认证支持企业802.1X网络接入认证。使用Network Kit需要申请ohos.permission.GET_NETWORK_INFO和ohos.permission.INTERNET等相关权限。

## 使用场景

当您的应用需要进行任何形式的网络通信时，应使用Network Kit。典型场景包括：通过HTTP协议请求后端API数据、通过WebSocket实现实时双向通信（聊天、推送、协作）、通过Socket进行底层TCP/UDP数据传输、管理多网络连接并监控网络状态变化等。

当您需要开发VPN客户端应用、在局域网中通过MDNS发现和解析服务、配置网络防火墙规则、统计应用流量使用情况、或者进行域名解析时，也应使用Network Kit提供的相应能力。

## 典型场景

- 如何通过HTTP协议发起GET、POST等数据请求？
- 如何使用HTTP流式传输实现大文件的上传和下载？
- 如何使用WebSocket建立客户端与服务端的双向持久连接？
- 如何通过Socket进行TCP、UDP、TLS数据传输？
- 如何监听网络连接状态变化、查询网络连接信息和进行DNS解析？
- 如何使用MDNS在局域网内发现、添加、删除和解析本地服务？
- 如何开发VPN客户端应用，配置虚拟网卡和路由信息？
- 如何配置和管理网络防火墙规则？
- 如何查询应用和网卡的数据流量使用统计？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [Network Kit简介](references/Network Kit简介.md) - Network Kit的功能概述、模拟器支持与权限说明
- [Network Kit术语](references/Network Kit术语.md) - DNS、HTTP、HTTPS、MDNS、SSL、TCP、TLS、UDP、VPN等术语解释

### 网络连接管理

- [管理网络连接](references/管理网络连接.md) - 网络连接状态监听、连接信息查询、DNS解析等ArkTS开发指导
- [管理网络连接(C/C++)](references/管理网络连接(C_C++).md) - 网络信息查询的C/C++开发指导

### 网络访问

- [使用HTTP访问网络](references/使用HTTP访问网络.md) - 通过HTTP协议发起数据请求的开发方法，支持多种请求方式和拦截器
- [使用WebSocket访问网络](references/使用WebSocket访问网络.md) - 使用WebSocket建立客户端与服务端双向连接的开发方法
- [使用WebSocket访问网络(C/C++)](references/使用WebSocket访问网络(C_C++).md) - 使用C/C++接口进行WebSocket通信的开发方法
- [使用Socket访问网络](references/使用Socket访问网络.md) - 通过Socket进行TCP/UDP/TLS数据传输的开发方法

### DNS与MDNS

- [使用DNS解析域名](references/使用DNS解析域名.md) - 使用默认网络解析域名获取IP地址的开发方法
- [使用MDNS访问局域网服务](references/使用MDNS访问局域网服务.md) - 局域网内本地服务的添加、删除、发现和解析的开发方法

### VPN与安全

- [连接VPN](references/连接VPN.md) - 创建VPN客户端、配置虚拟网卡和路由信息的开发方法
- [使用网络防火墙](references/使用网络防火墙.md) - 配置和管理网络防火墙规则的开发方法

### 流量与认证

- [统计网络流量消耗](references/统计网络流量消耗.md) - 查询应用流量使用情况的开发方法
- [扩展认证](references/扩展认证.md) - 企业802.1X网络扩展认证相关功能的开发方法
