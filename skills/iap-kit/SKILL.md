---
name: iap-kit
description: IAP Kit（应用内支付服务）为HarmonyOS应用提供应用内支付能力，支持消耗型、非消耗型及订阅型数字商品购买，并提供完整的生命周期管理。
---

## 功能说明

IAP Kit（应用内支付服务）为 HarmonyOS 开发者提供便捷的应用内支付体验，帮助开发者快速实现应用内商品购买和商业变现。开发者可以通过 IAP Kit 提供的系统级支付 API 启动 IAP 收银台，支持消耗型商品、非消耗型商品、自动续期订阅商品和非续期订阅商品四种商品类型的购买。

IAP Kit 涵盖了从服务开通、商品配置、购买接入、权益发放、沙盒测试到收益分析的完整支付流程，同时提供退款、开票等售后服务能力。开发者可以在 AppGallery Connect 中管理商品信息，配置签名和应用身份信息，并通过沙盒环境完成测试验证后正式上线。

IAP Kit 还支持嵌入式收银台组件（适用于 TV 设备），提供 developerPayload 参数处理机制，以及完整的签名校验和 JWT 验签安全保障。本 Kit 适用于 Phone、PC/2in1、Tablet、Wearable、TV 设备。

## 使用场景

当您的应用需要实现虚拟商品购买功能（如游戏货币、道具、会员订阅等）时，可使用 IAP Kit 的购买接入能力。当您需要管理自动续期订阅商品的切换、续费逻辑时，可使用订阅相关能力。

当您需要处理购买后的权益发放、退款处理、发票开具等售后流程，或需要查看收益分析报告时，也可以使用本 Kit 提供的完整支付生命周期管理能力。

## 典型场景

- 如何在AppGallery Connect中创建项目和开通应用内购买服务？
- 如何配置商品信息（消耗型、非消耗型、订阅型商品）？
- 如何接入应用内购买功能并启动IAP收银台？
- 如何实现自动续期订阅商品的接入和切换管理？
- 如何处理购买后的权益发放逻辑？
- 如何进行沙盒环境测试？
- 如何处理退款和开票流程？
- 签名校验应该在客户端还是服务端执行？
- 如何解决证书链不完整或JWT密钥验签错误？
- purchaseToken和purchaseOrderId参数的最大长度是多少？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [IAP Kit简介](references/IAP Kit简介.md) - IAP Kit应用内支付服务的功能介绍、商品类型说明和设备支持范围
- [IAP Kit接入规范](references/IAP Kit接入规范.md) - IAP Kit接入开发规范说明
- [使用入门](references/使用入门.md) - IAP Kit快速入门指引

### 准备工作

- [创建项目和应用](references/创建项目和应用.md) - 在AppGallery Connect中创建项目和应用的步骤
- [开通商户服务](references/开通商户服务.md) - 开通商户服务的方法
- [开启和激活应用内购买服务](references/开启和激活应用内购买服务.md) - 启用IAP服务的步骤
- [配置应用身份信息](references/配置应用身份信息.md) - 配置应用的身份信息
- [配置签名](references/配置签名.md) - 配置应用签名
- [配置商品信息](references/配置商品信息.md) - 在AppGallery Connect中配置商品信息
- [（可选）配置应用内购买服务参数](references/（可选）配置应用内购买服务参数.md) - 可选的IAP服务参数配置
- [（可选）申请嵌入式收银台开放能力权限](references/（可选）申请嵌入式收银台开放能力权限.md) - 申请嵌入式收银台权限的步骤

### 购买接入

- [接入购买](references/接入购买.md) - 接入应用内购买功能的开发指导
- [接入购买-1](references/接入购买-1.md) - 接入购买功能的补充说明
- [接入自动续期订阅](references/接入自动续期订阅.md) - 自动续期订阅商品的接入开发指导
- [自动续期订阅说明](references/自动续期订阅说明.md) - 自动续期订阅机制详细说明
- [自动续期订阅商品，A切换B且立即生效时，新订阅有效期的组成](references/自动续期订阅商品，A切换B且立即生效时，新订阅有效期的组成.md) - 自动续期订阅切换时的有效期计算规则

### 权益发放

- [权益发放](references/权益发放.md) - 购买后的权益发放流程说明
- [权益发放-1](references/权益发放-1.md) - 权益发放的补充开发指导
- [权益发放-2](references/权益发放-2.md) - 权益发放的额外说明

### 售后与分析

- [退款](references/退款.md) - 退款流程和处理说明
- [开票](references/开票.md) - 发票开具相关说明
- [收益分析和报告](references/收益分析和报告.md) - 收益数据分析与报告查看
- [沙盒测试](references/沙盒测试.md) - 沙盒环境的测试方法和流程

### 范围与附录

- [华为IAP范围覆盖](references/华为IAP范围覆盖.md) - 华为IAP服务覆盖的国家和地区范围
- [subGroupId（订阅组ID）、subGroupGenerationId（订阅组的代ID）和subscriptionId（订阅ID）说明](references/subGroupId（订阅组ID）、subGroupGenerationId（订阅组的代ID）和subscriptionId（订阅ID）说明.md) - 订阅相关ID的详细说明
- [developerPayload处理机制及使用建议](references/developerPayload处理机制及使用建议.md) - developerPayload参数的处理机制和使用建议

### 常见问题

- [签名校验是否可以都在服务端执行？](references/签名校验是否可以都在服务端执行？.md) - 签名校验执行位置的说明
- [是否能在删除商品后添加具有相同productId的商品？](references/是否能在删除商品后添加具有相同productId的商品？.md) - 删除后重新添加商品的规则说明
- [是否必须使用SHA256的证书才能通过验签？](references/是否必须使用SHA256的证书才能通过验签？.md) - 验签证书算法要求说明
- [如何解决证书链不完整？](references/如何解决证书链不完整？.md) - 证书链不完整问题的解决方案
- [应用迁移后，JWT密钥验签错误自查方法](references/应用迁移后，JWT密钥验签错误自查方法.md) - 应用迁移后JWT验签错误的自查方法
- [应用在子窗口中调用createPurchase拉起IAP Kit收银台时，子窗口会被隐藏，此现象正常吗？](references/应用在子窗口中调用createPurchase拉起IAP Kit收银台时，子窗口会被隐藏，此现象正常吗？.md) - 子窗口调用createPurchase时窗口隐藏的问题说明
- [在沙盒环境进行测试，但是实际需要真实支付是为什么？](references/在沙盒环境进行测试，但是实际需要真实支付是为什么？.md) - 沙盒测试出现真实支付的原因分析
- [在AppGallery Connect中单独修改商品在某个地区的价格，以后汇率变动，是否会影响应用内的商品价格？](references/在AppGallery Connect中单独修改商品在某个地区的价格，以后汇率变动，是否会影响应用内的商品价格？.md) - 地区价格与汇率变动的关系说明
- [purchaseToken和purchaseOrderId这两个参数的最大长度是多少？](references/purchaseToken和purchaseOrderId这两个参数的最大长度是多少？.md) - purchaseToken和purchaseOrderId参数长度限制
- [IAP服务器支持的证书范围](references/IAP服务器支持的证书范围.md) - IAP服务器支持的证书类型列表
- [IAP服务器支持的加密套件范围](references/IAP服务器支持的加密套件范围.md) - IAP服务器支持的加密套件范围
- [HarmonyOS元服务和HarmonyOS应用是否可以共用同一个API密钥？](references/HarmonyOS元服务和HarmonyOS应用是否可以共用同一个API密钥？.md) - 元服务与应用API密钥共用问题说明
- [AppGallery Connect获取的IAP公钥最大长度是多少？便于用户存储设置的最大长度是多少？](references/AppGallery Connect获取的IAP公钥最大长度是多少？便于用户存储设置的最大长度是多少？.md) - IAP公钥长度限制说明
- [AppGallery Connect商品管理页面，商品价格编辑界面的默认价格表示什么意思？](references/AppGallery Connect商品管理页面，商品价格编辑界面的默认价格表示什么意思？.md) - 商品默认价格含义说明
- [AppGallery Connect商品管理页面中，价格展示是否做了数字调整？比如小数点第二位6_9等调整？](references/AppGallery Connect商品管理页面中，价格展示是否做了数字调整？比如小数点第二位6_9等调整？.md) - 价格展示的数字调整规则说明
- [AppGallery Connect中可以配置多个关键事件通知接收地址吗？](references/AppGallery Connect中可以配置多个关键事件通知接收地址吗？.md) - 关键事件通知地址配置说明
