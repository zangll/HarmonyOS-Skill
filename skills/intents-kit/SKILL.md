---
name: intents-kit
description: Intents Kit（意图框架服务）提供HarmonyOS意图标准框架，利用AI意图识别能力将应用功能智能分发到小艺对话、小艺搜索、小艺建议等系统入口。
---

## 功能说明

Intents Kit（意图框架服务）是 HarmonyOS 级的意图标准体系，通过意图连接应用/元服务内的业务功能。意图框架利用 HarmonyOS 的大模型、多维设备感知等 AI 能力，准确获取用户意图，实现个性化、多模态、精准的智慧分发，将应用功能智能分发到小艺对话、小艺搜索、小艺建议等系统入口。

Intents Kit 支持多种智慧分发特性，包括习惯推荐（系统学习用户行为习惯后进行主动预测推荐）、事件推荐（提取意图中的事件结合时间位置等推荐）、位置推荐（基于室内外高精度定位的地理围栏服务）、技能调用（基于 AI 大模型深度理解用户意图）和本地搜索（构建本地索引满足搜索需求）。

意图的运行方式分为意图共享（应用主动向系统共享意图）和意图调用（系统主动调用应用功能）。开发者可以通过配置文件接入方式或装饰器方案接入，支持功能一步达和任务执行类场景。

## 使用场景

当您希望将应用内的功能智能分发到小艺对话、小艺搜索、小艺建议等系统入口时，可使用 Intents Kit 的智慧分发能力。当您需要根据用户习惯、事件、位置等信息主动推荐应用功能时，可使用习惯推荐、事件推荐或位置推荐特性。

当您希望用户通过语音对话即可调用应用功能（如搜索机票、播放音乐），或希望应用内容能被小艺搜索检索到时，可使用技能调用或本地搜索特性。

## 典型场景

- 如何接入习惯推荐，让系统学习用户行为习惯后主动推荐应用功能？
- 如何接入事件推荐，根据时间和位置等信息向用户推荐提醒服务？
- 如何接入位置感知推荐，基于GNSS、WLAN和基站等实现室内外高精度定位推荐？
- 如何使用技能调用特性，让用户通过小艺对话调用应用功能？
- 如何实现功能一步达场景方案？
- 如何使用配置文件接入方式或装饰器方案接入任务执行类场景？
- 如何接入本地搜索，让应用内容能被小艺搜索检索到？
- 如何进行意图框架的联调测试和自测试？
- 意图标准协议和MCP协议如何上架？
- intentName报错或inputParams报错如何解决？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [Intents Kit简介](references/Intents Kit简介.md) - Intents Kit意图框架服务的功能介绍、智慧分发特性和运行逻辑说明
- [Intents Kit接入流程](references/Intents Kit接入流程.md) - Intents Kit的整体接入流程说明
- [方案概述](references/方案概述.md) - 意图框架各接入方案的概述
- [自定义意图相关信息定义规范](references/自定义意图相关信息定义规范.md) - 自定义意图的定义规范

### 习惯推荐

- [概述](references/概述.md) - 习惯推荐功能概述，系统学习用户行为习惯后进行主动预测推荐
- [接入方案](references/接入方案.md) - 习惯推荐的接入开发方案
- [场景体验](references/场景体验.md) - 习惯推荐的典型场景和卡片展示效果
- [开发者测试](references/开发者测试.md) - 习惯推荐功能的真机测试方法

### 事件推荐

- [概述-1](references/概述-1.md) - 事件推荐功能概述，包括用户事件和公共事件
- [接入方案-1](references/接入方案-1.md) - 事件推荐的接入开发方案
- [场景体验-1](references/场景体验-1.md) - 事件推荐的典型场景说明
- [开发者测试-1](references/开发者测试-1.md) - 事件推荐功能的真机测试方法

### 位置推荐

- [概述-2](references/概述-2.md) - 位置感知推荐能力概述
- [接入方案-2](references/接入方案-2.md) - 位置感知推荐的接入开发方案
- [场景体验-2](references/场景体验-2.md) - 位置推荐的室内外典型场景说明
- [POI方案](references/POI方案.md) - 基于POI的位置推荐方案
- [Beacon（蓝牙信标设备）方案](references/Beacon（蓝牙信标设备）方案.md) - 基于蓝牙信标设备的位置推荐方案

### 技能调用（小艺对话）

- [概述-3](references/概述-3.md) - 技能调用特性概述，基于AI大模型深度理解用户意图
- [场景体验-3](references/场景体验-3.md) - 技能调用的任务执行和功能一步达场景说明
- [概述-4](references/概述-4.md) - 技能调用不同接入方式的选择说明
- [功能一步达场景方案](references/功能一步达场景方案.md) - 功能一步达场景的接入方案
- [任务执行类场景方案（配置文件接入方式）](references/任务执行类场景方案（配置文件接入方式）.md) - 配置文件接入方式的任务执行类场景方案
- [基于函数的装饰器方案](references/基于函数的装饰器方案.md) - 基于函数装饰器的接入方案
- [基于Page的装饰器方案](references/基于Page的装饰器方案.md) - 基于Page装饰器的接入方案
- [基于Link的装饰器方案](references/基于Link的装饰器方案.md) - 基于Link装饰器的接入方案
- [配置文件接入方式自测试方案](references/配置文件接入方式自测试方案.md) - 配置文件接入方式的自测试方法
- [装饰器接入方式自测试方案](references/装饰器接入方式自测试方案.md) - 装饰器接入方式的自测试方法

### 本地搜索

- [概述-5](references/概述-5.md) - 本地搜索功能概述
- [场景体验-4](references/场景体验-4.md) - 本地搜索的功能搜索和内容搜索场景体验
- [功能搜索方案](references/功能搜索方案.md) - 功能搜索的接入方案和开发指导
- [内容搜索方案](references/内容搜索方案.md) - 内容搜索的接入方案和开发指导

### 上架与附录

- [意图标准协议上架指导](references/意图标准协议上架指导.md) - 意图标准协议的上架发布指导
- [MCP协议上架指导](references/MCP协议上架指导.md) - MCP协议的上架发布指导
- [附录A：获取华为账号对应UID的方式](references/附录A：获取华为账号对应UID的方式.md) - 获取华为账号UID的方法说明

### 常见问题

- [功能一步达场景是否有云侧动态声明词条的方案？](references/功能一步达场景是否有云侧动态声明词条的方案？.md) - 功能一步达云侧动态声明词条的问题解答
- [使用意图框架调试助手Agent进行联调时，小艺拉起应用后，出现闪退情况，应该如何处理？](references/使用意图框架调试助手Agent进行联调时，小艺拉起应用后，出现闪退情况，应该如何处理？.md) - 调试联调时应用闪退问题的处理方法
- [intentName报错Intent 'xxxxxx' is not included in domain 'xxxxxx'. Select an intent from the list of suggestions.如何解决？](references/intentName报错Intent 'xxxxxx' is not included in domain 'xxxxxx'. Select an intent from the list of suggestions.如何解决？.md) - intentName报错的解决方法
- [inputParams报错Value should be one of: "intentName", "domain", "intentVersion", "srcEntry", "uiAbility", "serviceExtension", "uiExtension", "form"如何解决？](references/inputParams报错Value should be one of_ _intentName_, _domain_, _intentVersion_, _srcEntry_, _uiAbility_, _serviceExtension_, _uiExtension_, _form_如何解决？.md) - inputParams报错的解决方法
