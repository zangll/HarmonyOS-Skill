---
name: connectivity-kit
description: Connectivity Kit提供蓝牙、WLAN和NFC短距无线通信能力，支持传统/BLE蓝牙、Wi-Fi STA/P2P/AP模式以及NFC标签读写和卡模拟。
---

## 功能说明

Connectivity Kit（短距通信服务）提供蓝牙、WLAN（Wi-Fi）和NFC三大短距通信能力，帮助开发者实现设备间的无线数据传输和通信。

蓝牙模块支持传统蓝牙（BR/EDR）和低功耗蓝牙（BLE）两种模式。传统蓝牙提供设备发现、配对连接、基于SPP协议的数据传输、A2DP高品质音频传输、HFP免提通话等能力；低功耗蓝牙提供BLE扫描、BLE广播、基于GATT协议的数据通信等能力，适用于智能穿戴、健康监测等场景。此外还提供ACCESS模块管理蓝牙开关状态，以及SOCKET、HID、SPP等模块。

WLAN模块支持三种工作模式：STA模式（连接Wi-Fi网络，支持扫描、连接、断开与状态监听）、P2P模式（Wi-Fi直连，支持群组创建与设备连接）、以及AP模式（热点分享）。支持Wi-Fi扫描、PNO扫描与周期扫描等多种扫描策略。

NFC模块提供标签读写、HCE（基于主机的卡模拟）和安全单元访问三大能力。标签读写支持前台和后台读写模式；HCE卡模拟支持通过NFC模拟非接卡片；安全单元访问支持读写eSE和SIM卡中的安全单元。此外还提供融合短距服务，支持伙伴设备（手表、耳机等）与HarmonyOS设备的互通。

## 使用场景

当你的应用需要通过蓝牙与外部设备通信时（如连接蓝牙耳机、音箱、键盘、鼠标，或与智能穿戴设备进行低功耗数据交换），可以使用蓝牙模块的相关API。

当你的应用需要管理Wi-Fi连接（如连接网络、Wi-Fi直连传输文件、开启热点分享）或需要使用NFC功能（如读取NFC标签、实现门禁卡模拟、访问安全单元）时，可以使用WLAN或NFC模块。如果需要开发与伙伴设备互通的应用，可以使用融合短距服务接口。

## 典型场景

- 如何开启和关闭蓝牙并获取蓝牙开关状态
- 如何扫描周边蓝牙设备并进行配对连接
- 如何基于SPP协议实现蓝牙数据传输
- 如何实现BLE设备扫描、广播和GATT数据通信
- 如何实现Wi-Fi扫描、连接和状态监听
- 如何使用Wi-Fi直连（P2P）创建群组和连接设备
- 如何实现NFC标签的前台和后台读写
- 如何实现HCE卡模拟功能
- 如何访问eSE/SIM卡安全单元
- 如何开发伙伴设备与HarmonyOS设备的互通应用

## 使用指南

**重要提示：** 本Kit的references目录下包含详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 服务概述

- [Connectivity Kit简介](references/Connectivity Kit简介.md) - 短距通信服务总览，包含蓝牙、WLAN、NFC各模块能力介绍
- [Connectivity Kit术语](references/Connectivity Kit术语.md) - 蓝牙、WLAN、NFC相关术语解释

### 蓝牙开发

- [蓝牙服务开发概述](references/蓝牙服务开发概述.md) - 传统蓝牙与低功耗蓝牙技术概述
- [蓝牙设置](references/蓝牙设置.md) - 开启、关闭蓝牙及获取蓝牙开关状态
- [查找设备](references/查找设备.md) - 扫描周边蓝牙设备（传统蓝牙设备发现）
- [配对与连接设备](references/配对与连接设备.md) - 蓝牙设备配对与Profile连接管理
- [连接和传输数据](references/连接和传输数据.md) - 基于SPP协议的蓝牙数据传输开发（传统蓝牙）
- [查找设备-1](references/查找设备-1.md) - BLE扫描与BLE广播开发（低功耗蓝牙）
- [连接和传输数据-1](references/连接和传输数据-1.md) - 基于GATT协议的BLE数据传输开发

### WLAN开发

- [WLAN服务开发概述](references/WLAN服务开发概述.md) - WLAN STA、P2P、AP三种工作模式介绍
- [Wi-Fi扫描开发指南](references/Wi-Fi扫描开发指南.md) - Wi-Fi扫描、PNO扫描与周期扫描开发
- [STA模式开发指南](references/STA模式开发指南.md) - Wi-Fi连接、断开与网络状态监听
- [P2P模式开发指南](references/P2P模式开发指南.md) - Wi-Fi直连的群组创建与设备连接

### NFC开发

- [NFC服务开发概述](references/NFC服务开发概述.md) - NFC开关、标签读写与卡模拟模块介绍
- [NFC标签读写开发指南](references/NFC标签读写开发指南.md) - NFC标签前台和后台读写开发指导
- [HCE卡模拟开发指南](references/HCE卡模拟开发指南.md) - 基于主机的NFC卡模拟开发指导
- [安全单元访问开发指南](references/安全单元访问开发指南.md) - 访问eSE/SIM卡安全单元的开发指导

### 融合短距服务

- [融合短距服务开发概述](references/融合短距服务开发概述.md) - 伙伴设备互通服务架构与模块说明
- [伙伴设备与HarmonyOS设备互通的开发指南](references/伙伴设备与HarmonyOS设备互通的开发指南.md) - 伙伴设备生命周期管理应用开发指导
