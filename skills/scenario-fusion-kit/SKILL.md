---
name: scenario-fusion-kit
description: 为HarmonyOS应用提供场景化UI组件，支持智能表单填充、Button交互、系统API访问及智能自动填充服务。
---

## 功能说明

Scenario Fusion Kit（融合场景服务）基于ArkUI框架组件开发，提供跨多个子系统融合的场景化组件，降低开发者接入复杂度，确保鸿蒙生态体验统一。ArkUI一行核心代码启用，智能推荐输入建议，复杂表单一键填充。融合场景服务通过完善应用/元服务的系统开发能力，进一步丰富鸿蒙生态，满足开发者在HarmonyOS系统下的服务闭环诉求。

该Kit提供场景化Button组件，包括快速验证手机号Button、获取手机号和风险等级Button、选择头像Button、打开APP Button、选择收货地址Button、选择发票抬头Button、地图选点Button和权限设置Button。这些Button组件与华为账号、系统设置等部件协同，规范组件单击行为，保障用户体验一致性。

该Kit还提供场景化Input组件（如省市区选择器）、场景化API（获取系统信息/设置属性、展示关注组件、文件路径转换API）以及智能填充服务。智能填充服务支持H5及多种前端框架接入，包括Flutter、React Native、Taro、Weex、mPaas等框架，帮助用户轻松完成表单填写。

Scenario Fusion Kit仅支持在中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）提供服务，支持Phone、Tablet、PC/2in1等设备。该Kit支持模拟器开发，但部分场景在模拟器上存在能力限制。

## 使用场景

当你需要快速集成常用业务场景的UI组件时，应使用Scenario Fusion Kit的场景化Button和Input组件。例如需要一键验证用户手机号、选择用户头像、选择收货地址、地图选点等高频场景，只需一行代码即可启用，大幅提升开发效率。

当你需要为应用提供智能表单填充能力时，应使用Scenario Fusion Kit的智能填充服务。它可以根据用户历史数据智能推荐输入建议，实现复杂表单一键填充，支持多种前端框架和H5页面接入。

当你需要获取系统信息属性或系统设置属性时，该Kit提供的场景化API可以简化开发流程。

## 典型场景

- 如何使用快速验证手机号Button实现一键手机号验证？
- 如何集成选择收货地址Button让用户快速选择地址？
- 如何使用地图选点Button实现地图选点功能？
- 如何使用省市区选择器Input实现地区选择？
- 如何通过API获取系统信息属性和系统设置属性？
- 如何在H5页面中接入智能填充服务？
- 如何在Flutter、React Native等三方框架中接入智能填充？
- 如何实现自动补全地址表单所在地区？
- 如何实现推荐车牌号场景的智能填充？
- 如何排查单击快速验证手机号按钮无法拉起页面的问题？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 入门与概述

- [Scenario Fusion Kit简介](references/Scenario Fusion Kit简介.md) - 融合场景服务简介，介绍业务价值、支持设备、约束与限制等
- [开发准备](references/开发准备.md) - 使用Scenario Fusion Kit前的开发环境配置与准备工作
- [典型场景展示](references/典型场景展示.md) - 融合场景服务的典型使用场景展示
- [个人数据处理说明](references/个人数据处理说明.md) - Scenario Fusion Kit个人数据处理的合规说明
- [支持的国家_地区](references/支持的国家_地区.md) - 融合场景服务支持的国家和地区列表

### 场景化Button组件

- [快速验证手机号Button](references/快速验证手机号Button.md) - 快速验证手机号按钮组件的开发指导
- [获取手机号和风险等级Button](references/获取手机号和风险等级Button.md) - 获取手机号和风险等级按钮组件的开发指导
- [选择头像Button](references/选择头像Button.md) - 选择头像按钮组件的开发指导
- [打开APP Button](references/打开APP Button.md) - 打开应用按钮组件的开发指导
- [选择收货地址Button](references/选择收货地址Button.md) - 选择收货地址按钮组件的开发指导
- [选择发票抬头Button](references/选择发票抬头Button.md) - 选择发票抬头按钮组件的开发指导
- [地图选点Button](references/地图选点Button.md) - 地图选点按钮组件的开发指导
- [权限设置Button](references/权限设置Button.md) - 权限设置按钮组件的开发指导

### 场景化Input组件

- [省市区选择器Input](references/省市区选择器Input.md) - 省市区选择器输入组件的开发指导

### 场景化API

- [通过API获取系统信息属性](references/通过API获取系统信息属性.md) - 通过API获取系统信息属性的开发指导
- [通过API异步获取系统信息属性](references/通过API异步获取系统信息属性.md) - 通过API异步获取系统信息属性的开发指导
- [通过API获取系统设置属性](references/通过API获取系统设置属性.md) - 通过API获取系统设置属性的开发指导
- [通过API展示关注组件](references/通过API展示关注组件.md) - 通过API展示关注组件的开发指导
- [文件路径转换API](references/文件路径转换API.md) - 文件路径转换API的开发指导

### 智能填充

- [智能填充概述](references/智能填充概述.md) - 智能填充服务的整体介绍与使用说明
- [H5接入智能填充](references/H5接入智能填充.md) - H5页面接入智能填充服务的开发指导
- [H5_三方框架和HarmonyOS配置项映射关系](references/H5_三方框架和HarmonyOS配置项映射关系.md) - H5三方框架与HarmonyOS配置项的映射关系说明
- [Flutter框架+H5接入智能填充](references/Flutter框架+H5接入智能填充.md) - Flutter框架结合H5接入智能填充的开发指导
- [React Native框架+H5接入智能填充](references/React Native框架+H5接入智能填充.md) - React Native框架结合H5接入智能填充的开发指导
- [Taro框架+H5接入智能填充](references/Taro框架+H5接入智能填充.md) - Taro框架结合H5接入智能填充的开发指导
- [Weex框架+H5接入智能填充](references/Weex框架+H5接入智能填充.md) - Weex框架结合H5接入智能填充的开发指导
- [mPaas框架+H5接入智能填充](references/mPaas框架+H5接入智能填充.md) - mPaas框架结合H5接入智能填充的开发指导
- [ContentType使用场景说明](references/ContentType使用场景说明.md) - ContentType在智能填充中的使用场景说明
- [动态修改ContentType值](references/动态修改ContentType值.md) - 动态修改ContentType值的方法说明
- [自动补全地址表单所在地区](references/自动补全地址表单所在地区.md) - 自动补全地址表单所在地区的开发指导
- [推荐数据源及推荐逻辑说明](references/推荐数据源及推荐逻辑说明.md) - 智能填充推荐数据源及推荐逻辑的详细说明
- [推荐车牌号场景](references/推荐车牌号场景.md) - 推荐车牌号场景的开发指导

### 常见问题

- [剪贴板粘贴框遮挡智能填充选择框](references/剪贴板粘贴框遮挡智能填充选择框.md) - 剪贴板粘贴框遮挡智能填充选择框的排查
- [单击快速验证手机号按钮，无法拉起页面](references/单击快速验证手机号按钮，无法拉起页面.md) - 单击快速验证手机号按钮无法拉起页面的排查
- [打开应用功能跳转第三方应用失败](references/打开应用功能跳转第三方应用失败.md) - 打开应用功能跳转第三方应用失败的排查
