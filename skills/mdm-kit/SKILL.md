---
name: mdm-kit
description: 企业设备管理服务，为MDM应用提供API，支持在COPE和BYOD场景下集中管理、配置、监控和保护企业设备、策略、应用及网络通信。
---

## 功能说明

MDM Kit（企业设备管理服务）为企业移动设备管理（Mobile Device Management）应用提供完整的设备管理API，帮助企业通过集中管理、远程配置和监控来保障设备和数据的安全性与稳定性。MDM Kit支持企业派发设备（COPE）和自带设备办公（BYOD）两种核心场景，广泛应用于企业和政府机构，确保员工和客户使用的设备与数据受到保护。

该Kit提供全面的管控能力，涵盖企业设备管理与事件监听、应用管理（安装/卸载/禁用）、安全管理（密码策略/加密）、设备设置（蓝牙/WiFi/屏幕亮度等）、设备控制（锁屏/恢复出厂）、硬件外设管理（USB/相机）、系统管理、网络通信管理等多个领域。开发者需要创建EnterpriseAdminExtensionAbility组件作为MDM应用的必备组件，通过ACL授权和Admin组件激活来使用各项管控接口。MDM Kit支持多应用管控，允许多家EMM厂商通过不同管理员角色（SDA/DA/BDA）共同管理企业PC设备。

在开发范式上，MDM Kit仅支持Stage模型，需要SDK版本5.0.0（API 12）及以上，仅支持HarmonyOS NEXT设备。框架层和服务层提供enterprise_device_management部件和enterprise_device_management_ext部件，分别提供基础设备管理能力和扩展企业设备管理能力。

## 使用场景

当您的应用需要为企业或政府机构提供设备集中管理能力时，应使用MDM Kit。典型场景包括：企业统一采购并分发设备给员工使用（COPE），需要远程配置设备策略、管控应用安装、限制设备功能、设置安全策略等；以及允许员工携带个人设备接入办公环境（BYOD），需要在员工设备上部署企业安全策略、隔离企业数据等。

当您需要开发MDM管理类应用（如EMM客户端）、实现设备安全合规检查、批量配置企业设备、或者需要对设备进行远程锁定/擦除等安全操作时，也应当使用MDM Kit。

## 典型场景

- 如何开发企业MDM应用，实现设备集中管理和远程配置？
- 如何创建EnterpriseAdminExtensionAbility组件作为MDM应用的必备组件？
- 如何实现企业设备的应用管理（安装/卸载/禁用指定应用）？
- 如何设置设备安全策略，如密码策略、设备加密等？
- 如何远程控制设备，如锁屏、恢复出厂设置？
- 如何管理设备硬件外设，如禁用USB、限制相机使用？
- 如何配置设备的蓝牙、WiFi、屏幕亮度等系统设置？
- 如何实现COPE（企业派发设备）和BYOD（自带设备办公）场景下的设备管理？
- 如何处理多家EMM厂商共同管理设备时的角色激活与策略冲突？
- 如何申请MDM应用资质和声明所需权限？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [MDM Kit简介](references/MDM Kit简介.md) - 介绍MDM Kit的业务背景、适用场景（COPE/BYOD）、实现原理与约束限制
- [MDM Kit术语](references/MDM Kit术语.md) - 解释EDM、BYOD、Admin角色（SDA/DA/BDA）、MDM应用、EMM厂商等核心术语

### 开发指南

- [MDM Kit开发指南](references/MDM Kit开发指南.md) - MDM应用开发的完整步骤，包括申请资质、声明权限和功能开发
- [EnterpriseAdminExtensionAbility开发指南](references/EnterpriseAdminExtensionAbility开发指南.md) - 企业设备管理扩展能力组件的创建方法与回调接口使用说明

### 架构与模型

- [应用模型](references/应用模型.md) - MDM应用的进程模型、Admin组件生命周期和激活规格差异说明
- [多应用管控](references/多应用管控.md) - 多家EMM厂商共同管理设备时的角色激活与策略冲突处理机制

### 合规与隐私

- [个人数据处理说明](references/个人数据处理说明.md) - MDM Kit处理的个人数据清单及数据主体权利指导
