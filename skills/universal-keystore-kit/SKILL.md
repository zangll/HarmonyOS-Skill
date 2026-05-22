---
name: universal-keystore-kit
description: 提供统一的密钥管理服务，支持通过ArkTS和C/C++ API进行密钥生成、导入、加密解密、签名验签、密钥协商、HMAC/CMAC、密钥证明及访问控制。
---

## 功能说明

Universal Keystore Kit（密钥管理服务，HUKS）向应用提供各类密钥的统一安全操作能力，涵盖密钥管理全生命周期。核心功能包括密钥生成/销毁、密钥导入（明文导入、安全导入、数字信封导入）、密钥证明、密钥协商、密钥派生、加密/解密、签名/验签、HMAC/CMAC以及密钥访问控制等。HUKS支持ArkTS和C/C++两种API。

HUKS管理的密钥在具备安全环境（TEE）的设备上，其明文仅在安全环境中进行访问操作，确保密钥安全。HUKS架构分为SDK层、服务层和核心层三大部分，其中核心层承载密钥的密码学运算、明文密钥加解密和密钥访问控制等核心功能。

此外，HUKS还提供加密导出导入密钥、群组密钥管理、外部密钥管理扩展（Provider机制）、CryptoExtensionAbility扩展能力、Ukey PIN码认证以及应用真实性证明等高级功能，满足企业级安全需求。

## 使用场景

当你的应用需要对敏感数据进行加密存储或传输时使用本Kit，例如加密用户密码、保护本地文件、实现安全通信等场景。当需要使用数字签名验证数据完整性或身份认证时，应使用签名/验签能力。

当应用需要基于用户身份认证（人脸、指纹、口令）来控制密钥访问权限时，HUKS提供了与User Authentication Kit联动的密钥访问控制能力。当需要在应用端和服务器端之间进行安全密钥协商、派生会话密钥时，也应使用本Kit的相关能力。

## 典型场景

- 如何生成AES、RSA、ECC等不同算法类型的密钥？
- 如何使用明文导入、安全导入或数字信封方式导入外部密钥？
- 如何使用AES或RSA进行数据的加密和解密操作？
- 如何使用密钥对数据进行签名和验签？
- 如何使用ECDH进行密钥协商，或使用HKDF进行密钥派生？
- 如何配置基于用户身份认证的密钥访问控制？
- 如何进行密钥证明以验证密钥的合法性？
- 如何查询密钥是否存在、获取密钥属性、导出和删除密钥？
- 如何使用HMAC和CMAC进行消息认证码计算？
- 如何集成外部密钥管理Provider和使用CryptoExtensionAbility？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [Universal Keystore Kit简介](references/Universal%20Keystore%20Kit%E7%AE%80%E4%BB%8B.md) - 介绍HUKS整体架构、核心功能和与相关Kit的关系
- [本地密钥管理基础概念](references/%E6%9C%AC%E5%9C%B0%E5%AF%86%E9%92%A5%E7%AE%A1%E7%90%86%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5.md) - 介绍TEE、密钥材料格式、密钥对材料格式等基础概念
- [密钥使用介绍及通用流程](references/%E5%AF%86%E9%92%A5%E4%BD%BF%E7%94%A8%E4%BB%8B%E7%BB%8D%E5%8F%8A%E9%80%9A%E7%94%A8%E6%B5%81%E7%A8%8B.md) - 介绍密钥使用的通用流程
- [个人数据处理说明](references/%E4%B8%AA%E4%BA%BA%E6%95%B0%E6%8D%AE%E5%A4%84%E7%90%86%E8%AF%B4%E6%98%8E.md) - 列举HUKS处理的个人数据清单及数据控制指导

### 密钥生成

- [密钥生成介绍及算法规格](references/%E5%AF%86%E9%92%A5%E7%94%9F%E6%88%90%E4%BB%8B%E7%BB%8D%E5%8F%8A%E7%AE%97%E6%B3%95%E8%A7%84%E6%A0%BC.md) - 介绍密钥生成的算法规格和支持的算法
- [生成密钥(ArkTS)](references/%E7%94%9F%E6%88%90%E5%AF%86%E9%92%A5(ArkTS).md) - 介绍使用ArkTS接口生成密钥的开发指导
- [生成密钥(C/C++)](references/%E7%94%9F%E6%88%90%E5%AF%86%E9%92%A5(C_C%2B%2B).md) - 介绍使用C/C++接口生成密钥的开发指导

### 密钥导入

- [密钥导入介绍及算法规格](references/%E5%AF%86%E9%92%A5%E5%AF%BC%E5%85%A5%E4%BB%8B%E7%BB%8D%E5%8F%8A%E7%AE%97%E6%B3%95%E8%A7%84%E6%A0%BC.md) - 介绍密钥导入的算法规格和支持的导入方式
- [明文导入密钥(ArkTS)](references/%E6%98%8E%E6%96%87%E5%AF%BC%E5%85%A5%E5%AF%86%E9%92%A5(ArkTS).md) - 介绍使用ArkTS接口明文导入密钥
- [明文导入密钥(C/C++)](references/%E6%98%8E%E6%96%87%E5%AF%BC%E5%85%A5%E5%AF%86%E9%92%A5(C_C%2B%2B).md) - 介绍使用C/C++接口明文导入密钥
- [安全导入密钥(ArkTS)](references/%E5%AE%89%E5%85%A8%E5%AF%BC%E5%85%A5%E5%AF%86%E9%92%A5(ArkTS).md) - 介绍使用ArkTS接口安全导入密钥
- [安全导入密钥(C/C++)](references/%E5%AE%89%E5%85%A8%E5%AF%BC%E5%85%A5%E5%AF%86%E9%92%A5(C_C%2B%2B).md) - 介绍使用C/C++接口安全导入密钥
- [数字信封导入密钥(ArkTS)](references/%E6%95%B0%E5%AD%97%E4%BF%A1%E5%B0%81%E5%AF%BC%E5%85%A5%E5%AF%86%E9%92%A5(ArkTS).md) - 介绍使用ArkTS接口数字信封方式导入密钥
- [数字信封密钥(C/C++)](references/%E6%95%B0%E5%AD%97%E4%BF%A1%E5%B0%81%E5%AF%86%E9%92%A5(C_C%2B%2B).md) - 介绍使用C/C++接口数字信封方式导入密钥

### 加密/解密

- [加密/解密介绍及算法规格](references/%E5%8A%A0%E5%AF%86_%E8%A7%A3%E5%AF%86%E4%BB%8B%E7%BB%8D%E5%8F%8A%E7%AE%97%E6%B3%95%E8%A7%84%E6%A0%BC.md) - 介绍加解密算法规格和支持的算法
- [加解密(ArkTS)](references/%E5%8A%A0%E8%A7%A3%E5%AF%86(ArkTS).md) - 介绍使用ArkTS接口进行加解密的开发指导
- [加解密(C/C++)](references/%E5%8A%A0%E8%A7%A3%E5%AF%86(C_C%2B%2B).md) - 介绍使用C/C++接口进行加解密的开发指导

### 签名/验签

- [签名/验签介绍及算法规格](references/%E7%AD%BE%E5%90%8D_%E9%AA%8C%E7%AD%BE%E4%BB%8B%E7%BB%8D%E5%8F%8A%E7%AE%97%E6%B3%95%E8%A7%84%E6%A0%BC.md) - 介绍签名验签的算法规格
- [签名/验签(ArkTS)](references/%E7%AD%BE%E5%90%8D_%E9%AA%8C%E7%AD%BE(ArkTS).md) - 介绍使用ArkTS接口进行签名验签的开发指导
- [签名/验签(C/C++)](references/%E7%AD%BE%E5%90%8D_%E9%AA%8C%E7%AD%BE(C_C%2B%2B).md) - 介绍使用C/C++接口进行签名验签的开发指导
- [签名/验签介绍及算法规格（补充）](references/%E7%AD%BE%E5%90%8D_%E9%AA%8C%E7%AD%BE%E4%BB%8B%E7%BB%8D%E5%8F%8A%E7%AE%97%E6%B3%95%E8%A7%84%E6%A0%BC-1.md) - 签名验签算法规格补充说明
- [签名/验签(ArkTS)（补充）](references/%E7%AD%BE%E5%90%8D_%E9%AA%8C%E7%AD%BE(ArkTS)-1.md) - ArkTS接口签名验签的补充开发指导
- [签名/验签(C/C++)（补充）](references/%E7%AD%BE%E5%90%8D_%E9%AA%8C%E7%AD%BE(C_C%2B%2B)-1.md) - C/C++接口签名验签的补充开发指导

### 密钥派生

- [密钥派生介绍及算法规格](references/%E5%AF%86%E9%92%A5%E6%B4%BE%E7%94%9F%E4%BB%8B%E7%BB%8D%E5%8F%8A%E7%AE%97%E6%B3%95%E8%A7%84%E6%A0%BC.md) - 介绍密钥派生的算法规格
- [密钥派生(ArkTS)](references/%E5%AF%86%E9%92%A5%E6%B4%BE%E7%94%9F(ArkTS).md) - 介绍使用ArkTS接口进行密钥派生的开发指导
- [密钥派生(C/C++)](references/%E5%AF%86%E9%92%A5%E6%B4%BE%E7%94%9F(C_C%2B%2B).md) - 介绍使用C/C++接口进行密钥派生的开发指导

### 密钥协商

- [密钥协商介绍及算法规格](references/%E5%AF%86%E9%92%A5%E5%8D%8F%E5%95%86%E4%BB%8B%E7%BB%8D%E5%8F%8A%E7%AE%97%E6%B3%95%E8%A7%84%E6%A0%BC.md) - 介绍密钥协商的算法规格
- [密钥协商(ArkTS)](references/%E5%AF%86%E9%92%A5%E5%8D%8F%E5%95%86(ArkTS).md) - 介绍使用ArkTS接口进行密钥协商的开发指导
- [密钥协商(C/C++)](references/%E5%AF%86%E9%92%A5%E5%8D%8F%E5%95%86(C_C%2B%2B).md) - 介绍使用C/C++接口进行密钥协商的开发指导

### HMAC/CMAC

- [HMAC介绍及算法规格](references/HMAC%E4%BB%8B%E7%BB%8D%E5%8F%8A%E7%AE%97%E6%B3%95%E8%A7%84%E6%A0%BC.md) - 介绍HMAC的算法规格
- [HMAC(ArkTS)](references/HMAC(ArkTS).md) - 介绍使用ArkTS接口进行HMAC的开发指导
- [HMAC(C/C++)](references/HMAC(C_C%2B%2B).md) - 介绍使用C/C++接口进行HMAC的开发指导
- [CMAC(ArkTS)](references/CMAC(ArkTS).md) - 介绍使用ArkTS接口进行CMAC的开发指导
- [CMAC(C/C++)](references/CMAC(C_C%2B%2B).md) - 介绍使用C/C++接口进行CMAC的开发指导

### 密钥管理

- [查询密钥是否存在(ArkTS)](references/%E6%9F%A5%E8%AF%A2%E5%AF%86%E9%92%A5%E6%98%AF%E5%90%A6%E5%AD%98%E5%9C%A8(ArkTS).md) - 介绍使用ArkTS接口查询密钥是否存在
- [查询密钥是否存在(C/C++)](references/%E6%9F%A5%E8%AF%A2%E5%AF%86%E9%92%A5%E6%98%AF%E5%90%A6%E5%AD%98%E5%9C%A8(C_C%2B%2B).md) - 介绍使用C/C++接口查询密钥是否存在
- [查询密钥别名集(ArkTS)](references/%E6%9F%A5%E8%AF%A2%E5%AF%86%E9%92%A5%E5%88%AB%E5%90%8D%E9%9B%86(ArkTS).md) - 介绍使用ArkTS接口查询密钥别名集合
- [查询密钥别名集(C/C++)](references/%E6%9F%A5%E8%AF%A2%E5%AF%86%E9%92%A5%E5%88%AB%E5%90%8D%E9%9B%86(C_C%2B%2B).md) - 介绍使用C/C++接口查询密钥别名集合
- [获取密钥属性(ArkTS)](references/%E8%8E%B7%E5%8F%96%E5%AF%86%E9%92%A5%E5%B1%9E%E6%80%A7(ArkTS).md) - 介绍使用ArkTS接口获取密钥属性
- [获取密钥属性(C/C++)](references/%E8%8E%B7%E5%8F%96%E5%AF%86%E9%92%A5%E5%B1%9E%E6%80%A7(C_C%2B%2B).md) - 介绍使用C/C++接口获取密钥属性
- [密钥导出(ArkTS)](references/%E5%AF%86%E9%92%A5%E5%AF%BC%E5%87%BA(ArkTS).md) - 介绍使用ArkTS接口导出密钥
- [密钥导出(C/C++)](references/%E5%AF%86%E9%92%A5%E5%AF%BC%E5%87%BA(C_C%2B%2B).md) - 介绍使用C/C++接口导出密钥
- [密钥删除(ArkTS)](references/%E5%AF%86%E9%92%A5%E5%88%A0%E9%99%A4(ArkTS).md) - 介绍使用ArkTS接口安全删除密钥
- [密钥删除(C/C++)](references/%E5%AF%86%E9%92%A5%E5%88%A0%E9%99%A4(C_C%2B%2B).md) - 介绍使用C/C++接口安全删除密钥

### 加密导出导入

- [加密导出导入密钥介绍](references/%E5%8A%A0%E5%AF%86%E5%AF%BC%E5%87%BA%E5%AF%BC%E5%85%A5%E5%AF%86%E9%92%A5%E4%BB%8B%E7%BB%8D.md) - 介绍加密导出导入密钥的整体方案
- [加密导出导入密钥(ArkTS)](references/%E5%8A%A0%E5%AF%86%E5%AF%BC%E5%87%BA%E5%AF%BC%E5%85%A5%E5%AF%86%E9%92%A5(ArkTS).md) - 介绍使用ArkTS接口进行加密导出导入密钥
- [加密导出导入密钥(C/C++)](references/%E5%8A%A0%E5%AF%86%E5%AF%BC%E5%87%BA%E5%AF%BC%E5%85%A5%E5%AF%86%E9%92%A5(C_C%2B%2B).md) - 介绍使用C/C++接口进行加密导出导入密钥

### 密钥证明

- [密钥证明介绍及算法规格](references/%E5%AF%86%E9%92%A5%E8%AF%81%E6%98%8E%E4%BB%8B%E7%BB%8D%E5%8F%8A%E7%AE%97%E6%B3%95%E8%A7%84%E6%A0%BC.md) - 介绍密钥证明的算法规格说明
- [匿名密钥证明(ArkTS)](references/%E5%8C%BF%E5%90%8D%E5%AF%86%E9%92%A5%E8%AF%81%E6%98%8E(ArkTS).md) - 介绍使用ArkTS接口进行匿名密钥证明
- [匿名密钥证明(C/C++)](references/%E5%8C%BF%E5%90%8D%E5%AF%86%E9%92%A5%E8%AF%81%E6%98%8E(C_C%2B%2B).md) - 介绍使用C/C++接口进行匿名密钥证明

### 访问控制

- [用户身份认证访问控制简介](references/%E7%94%A8%E6%88%B7%E8%BA%AB%E4%BB%BD%E8%AE%A4%E8%AF%81%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6%E7%AE%80%E4%BB%8B.md) - 介绍基于用户身份认证的密钥访问控制概述
- [用户身份认证访问控制开发指导](references/%E7%94%A8%E6%88%B7%E8%BA%AB%E4%BB%BD%E8%AE%A4%E8%AF%81%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC.md) - 介绍用户身份认证访问控制的开发指导
- [细粒度用户身份认证访问控制开发指导](references/%E7%BB%86%E7%B2%92%E5%BA%A6%E7%94%A8%E6%88%B7%E8%BA%AB%E4%BB%BD%E8%AE%A4%E8%AF%81%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC.md) - 介绍细粒度访问控制的开发指导

### 群组密钥

- [群组密钥介绍](references/%E7%BE%A4%E7%BB%84%E5%AF%86%E9%92%A5%E4%BB%8B%E7%BB%8D.md) - 介绍群组密钥管理概念
- [群组密钥(ArkTS)](references/%E7%BE%A4%E7%BB%84%E5%AF%86%E9%92%A5(ArkTS).md) - 介绍使用ArkTS接口进行群组密钥开发
- [群组密钥(C/C++)](references/%E7%BE%A4%E7%BB%84%E5%AF%86%E9%92%A5(C_C%2B%2B).md) - 介绍使用C/C++接口进行群组密钥开发

### 应用端与服务器端开发

- [应用端开发](references/%E5%BA%94%E7%94%A8%E7%AB%AF%E5%BC%80%E5%8F%91.md) - 介绍应用端开发指导
- [应用端开发（补充）](references/%E5%BA%94%E7%94%A8%E7%AB%AF%E5%BC%80%E5%8F%91-1.md) - 应用端开发指导补充说明
- [服务器端开发](references/%E6%9C%8D%E5%8A%A1%E5%99%A8%E7%AB%AF%E5%BC%80%E5%8F%91.md) - 介绍服务器端开发指导
- [服务器端开发（补充）](references/%E6%9C%8D%E5%8A%A1%E5%99%A8%E7%AB%AF%E5%BC%80%E5%8F%91-1.md) - 服务器端开发指导补充说明

### 应用真实性证明

- [应用真实性证明简介](references/%E5%BA%94%E7%94%A8%E7%9C%9F%E5%AE%9E%E6%80%A7%E8%AF%81%E6%98%8E%E7%AE%80%E4%BB%8B.md) - 介绍应用真实性证明概念
- [验证应用请求真实性集成设计实践](references/%E9%AA%8C%E8%AF%81%E5%BA%94%E7%94%A8%E8%AF%B7%E6%B1%82%E7%9C%9F%E5%AE%9E%E6%80%A7%E9%9B%86%E6%88%90%E8%AE%BE%E8%AE%A1%E5%AE%9E%E8%B7%B5.md) - 介绍验证应用请求真实性的集成设计实践

### CryptoExtensionAbility

- [CryptoExtensionAbility扩展能力介绍](references/CryptoExtensionAbility%E6%89%A9%E5%B1%95%E8%83%BD%E5%8A%9B%E4%BB%8B%E7%BB%8D.md) - 介绍CryptoExtensionAbility扩展框架
- [CryptoExtensionAbility适配开发指导](references/CryptoExtensionAbility%E9%80%82%E9%85%8D%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC.md) - 介绍CryptoExtensionAbility的适配开发指导

### 通用查询与资源管理

- [通用查询介绍及规格](references/%E9%80%9A%E7%94%A8%E6%9F%A5%E8%AF%A2%E4%BB%8B%E7%BB%8D%E5%8F%8A%E8%A7%84%E6%A0%BC.md) - 介绍通用查询能力
- [通用查询(ArkTS)](references/%E9%80%9A%E7%94%A8%E6%9F%A5%E8%AF%A2(ArkTS).md) - 介绍使用ArkTS接口进行通用查询
- [通用查询(C/C++)](references/%E9%80%9A%E7%94%A8%E6%9F%A5%E8%AF%A2(C_C%2B%2B).md) - 介绍使用C/C++接口进行通用查询
- [资源管理介绍及规格](references/%E8%B5%84%E6%BA%90%E7%AE%A1%E7%90%86%E4%BB%8B%E7%BB%8D%E5%8F%8A%E8%A7%84%E6%A0%BC.md) - 介绍资源管理能力
- [打开资源/关闭资源(C/C++)](references/%E6%89%93%E5%BC%80%E8%B5%84%E6%BA%90_%E5%85%B3%E9%97%AD%E8%B5%84%E6%BA%90(C_C%2B%2B).md) - 介绍使用C/C++接口打开和关闭资源

### 外部密钥管理

- [外部密钥管理扩展简介](references/%E5%A4%96%E9%83%A8%E5%AF%86%E9%92%A5%E7%AE%A1%E7%90%86%E6%89%A9%E5%B1%95%E7%AE%80%E4%BB%8B.md) - 介绍外部密钥管理扩展框架
- [Provider管理介绍及规格](references/Provider%E7%AE%A1%E7%90%86%E4%BB%8B%E7%BB%8D%E5%8F%8A%E8%A7%84%E6%A0%BC.md) - 介绍Provider管理能力
- [注册/注销Provider(ArkTS)](references/%E6%B3%A8%E5%86%8C_%E6%B3%A8%E9%94%80Provider(ArkTS).md) - 介绍使用ArkTS接口注册和注销Provider
- [注册/注销Provider(C/C++)](references/%E6%B3%A8%E5%86%8C_%E6%B3%A8%E9%94%80Provider(C_C%2B%2B).md) - 介绍使用C/C++接口注册和注销Provider

### Ukey

- [Ukey PIN码认证介绍及规格](references/Ukey%20PIN%E7%A0%81%E8%AE%A4%E8%AF%81%E4%BB%8B%E7%BB%8D%E5%8F%8A%E8%A7%84%E6%A0%BC.md) - 介绍Ukey PIN码认证能力
- [查询认证状态(ArkTS)](references/%E6%9F%A5%E8%AF%A2%E8%AE%A4%E8%AF%81%E7%8A%B6%E6%80%81(ArkTS).md) - 介绍使用ArkTS接口查询认证状态
- [查询认证状态(C/C++)](references/%E6%9F%A5%E8%AF%A2%E8%AE%A4%E8%AF%81%E7%8A%B6%E6%80%81(C_C%2B%2B).md) - 介绍使用C/C++接口查询认证状态
- [Ukey流程示例指导](references/Ukey%E6%B5%81%E7%A8%8B%E7%A4%BA%E4%BE%8B%E6%8C%87%E5%AF%BC.md) - 介绍Ukey完整使用流程示例
