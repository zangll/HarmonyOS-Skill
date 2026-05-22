---
name: ability-kit
description: Ability Kit提供HarmonyOS核心应用模型，支持应用生命周期管理、UIAbility与ServiceAbility组件、基于Want和Deep Linking的应用间跳转、意图框架、跨端协同和多窗口能力，兼容Stage模型和FA模型两种开发范式。
---

## 功能说明

Ability Kit（程序框架服务）是HarmonyOS应用程序开发和运行的核心框架，提供了完整的应用模型。开发者可以基于该框架实现不同类型的应用组件（UIAbility、ServiceAbility、PageAbility、DataAbility等），高效完成应用生命周期管理、组件间交互、进程线程管理等业务逻辑，无需关注底层实现细节。Ability Kit支持Stage模型和FA模型两种开发范式，其中Stage模型实现了UI与业务逻辑分离，支持应用组件级的跨端迁移和多端协同，适用于多设备和多窗口形态。

Ability Kit提供了强大的意图框架能力，支持通过配置文件或装饰器开发意图，实现拉起金融、邮件、航班、快递、导航、图片编辑等指定类型的应用。应用间跳转支持Deep Linking和App Linking两种方式，满足不同场景下的跨应用协作需求。Want作为信息传递载体，支持显式Want和隐式Want两种匹配规则，灵活实现组件间的数据传递与启动控制。

在进程与线程管理方面，Ability Kit提供了清晰的进程模型和线程模型，支持多进程架构和任务管理。应用启动框架（AppStartup）帮助开发者优化应用启动性能，应用上下文（Context）机制统一了资源访问和环境变量管理。此外还提供了权限申请、应用异常退出原因获取、UIAbility备份恢复、Native子进程管理等基础能力。

Stage模型作为推荐的开发范式，提供了UIAbility、ExtensionAbility（包括AppServiceExtensionAbility、EmbeddedUIExtensionAbility等）等丰富的组件类型。UIAbility组件支持多种启动模式（singleton、multiton、specified），具备完整的生命周期管理（Create、WindowStageCreate、Foreground、Background、Destroy），并能与UI层实现双向数据同步。

FA模型作为兼容性开发范式，提供了PageAbility、ServiceAbility、DataAbility三种组件类型，分别用于页面展示、后台服务和数据访问场景。DataAbility组件支持权限控制和跨应用数据共享，ServiceAbility支持启动和连接两种使用方式。

## 使用场景

当开发者需要构建HarmonyOS应用程序时，Ability Kit是必不可少的框架。无论你是开发简单的单页面应用还是复杂的多组件协作应用，都需要通过Ability Kit定义应用模型、管理组件生命周期和配置应用权限。如果你需要实现UIAbility组件的开发、页面间导航或应用间跳转，应使用Ability Kit提供的Stage模型和Want机制。

当开发者需要实现跨应用协作或拉起指定类型应用时，应使用Ability Kit的意图框架和应用链接能力。例如需要拉起金融类、邮件类、航班类、快递类、导航类或图片编辑类应用时，可以通过startAbilityByType接口实现。如果你需要实现Deep Linking或App Linking跳转，或者需要通过意图框架接入标准意图，Ability Kit提供了完整的开发指导。

当开发者需要实现多端协同、跨设备迁移或应用启动优化时，Ability Kit提供了Call调用、应用启动框架AppStartup、应用预加载等能力。如果你需要管理Native子进程、获取应用异常退出原因、或进行应用备份恢复，也应当使用Ability Kit的相关能力。

## 典型场景

- 如何创建和管理UIAbility组件的生命周期（Create、Foreground、Background、Destroy）
- 如何使用Want实现应用间跳转和组件间数据传递
- 如何通过Deep Linking和App Linking实现跨应用跳转
- 如何使用startAbilityByType拉起金融、邮件、航班、快递、导航、图片编辑等指定类型应用
- 如何使用Stage模型和FA模型开发应用，两者有什么区别
- 如何通过意图框架（配置文件或装饰器方式）开发意图并接入标准意图
- 如何使用应用启动框架AppStartup优化应用启动性能
- 如何创建和管理ServiceAbility、DataAbility、PageAbility等FA模型组件
- 如何通过Call调用实现多端协同和跨设备迁移
- 如何申请运行时权限、获取应用异常退出原因、管理Native子进程

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### Kit简介与术语

- [Ability Kit简介](references/Ability Kit简介.md) - 介绍Ability Kit的能力范围、使用场景和核心特征，包括应用模型、组件类型和开发范式的总体说明
- [Ability Kit术语](references/Ability Kit术语.md) - 解释Ability Kit开发中涉及的关键术语，包括UIAbility、ExtensionAbility、Stage模型、FA模型、Want等概念的定义和含义

### 应用模型与配置

- [应用模型](references/应用模型.md) - 介绍HarmonyOS应用模型的整体架构，包括Stage模型和FA模型两种开发范式的对比和适用场景
- [应用/组件级配置](references/应用_组件级配置-1.md) - 详细说明Stage模型下应用级和组件级的配置方法，包括module.json5配置文件中各字段的含义和使用规范
- [应用/组件级配置](references/应用_组件级配置.md) - 详细说明FA模型下应用级和组件级的配置方法，包括config.json配置文件的编写规范
- [应用上下文Context](references/应用上下文Context.md) - 介绍应用上下文Context的概念、获取方式和使用方法，包括资源管理、文件访问和环境变量等能力
- [进程模型概述](references/进程模型概述.md) - 介绍HarmonyOS应用的进程模型架构，包括主进程、渲染进程和子进程的概念及运行机制
- [进程模型](references/进程模型.md) - 详细说明进程模型的运行机制，包括进程创建、进程间通信和多进程场景下的开发注意事项

### Stage模型开发

- [Stage模型开发概述](references/Stage模型开发概述.md) - 介绍Stage模型的开发理念、核心概念和整体架构，帮助开发者理解Stage模型的设计思想和优势
- [Stage模型应用配置文件](references/Stage模型应用配置文件.md) - 说明Stage模型应用配置文件app.json5和module.json5的结构、字段定义和配置方法
- [线程模型](references/线程模型.md) - 详细介绍Stage模型下的线程模型，包括主线程、TaskPool线程和Worker线程的使用场景和开发指导
- [组件启动规则（Stage模型）](references/组件启动规则（Stage模型）.md) - 说明Stage模型下应用组件的启动规则和权限要求，包括同应用和跨应用组件启动的约束条件

### UIAbility组件

- [UIAbility组件概述](references/UIAbility组件概述.md) - 介绍UIAbility组件的基本概念、设计理念和在Stage模型中的核心地位
- [UIAbility组件基本用法](references/UIAbility组件基本用法.md) - 详细说明UIAbility组件的创建方法、基本使用流程和开发步骤，包括如何实现一个简单的UIAbility
- [UIAbility组件生命周期](references/UIAbility组件生命周期.md) - 介绍UIAbility组件的完整生命周期流程，包括Create、WindowStageCreate、Foreground、Background、Destroy等回调的使用
- [UIAbility组件启动模式](references/UIAbility组件启动模式.md) - 说明UIAbility组件支持的三种启动模式（singleton、multiton、specified）的配置方法和使用场景
- [UIAbility组件与UI的数据同步](references/UIAbility组件与UI的数据同步.md) - 介绍UIAbility组件与UI层之间的数据同步机制，包括EventHub和AppStorage等方式
- [UIAbility备份恢复](references/UIAbility备份恢复.md) - 说明UIAbility组件的备份和恢复能力，帮助应用实现数据保护和灾难恢复功能
- [启动应用内的UIAbility组件](references/启动应用内的UIAbility组件.md) - 介绍在同一应用内启动UIAbility组件的方法，包括通过Want传递参数和获取返回结果
- [AbilityStage组件管理器](references/AbilityStage组件管理器.md) - 介绍AbilityStage组件管理器的概念和使用方法，包括HAP加载时的回调处理
- [使用AppServiceExtensionAbility组件实现后台服务](references/使用AppServiceExtensionAbility组件实现后台服务.md) - 说明如何使用AppServiceExtensionAbility扩展组件实现后台长时运行的服务能力
- [EmbeddedUIExtensionAbility](references/EmbeddedUIExtensionAbility.md) - 介绍嵌入式UI扩展能力的使用方法，支持将其他应用的UI界面嵌入到当前应用中显示

### FA模型开发

- [FA模型开发概述](references/FA模型开发概述.md) - 介绍FA模型的设计理念、核心概念和整体架构，帮助开发者理解FA模型与Stage模型的区别
- [FA模型应用配置文件](references/FA模型应用配置文件.md) - 说明FA模型应用配置文件config.json的结构、字段定义和配置方法
- [FA模型的Context](references/FA模型的Context.md) - 介绍FA模型下应用上下文Context的获取方式和使用方法
- [线程模型](references/线程模型-1.md) - 详细介绍FA模型下的线程模型，包括主线程和Worker线程的使用场景和开发注意事项
- [组件启动规则（FA模型）](references/组件启动规则（FA模型）.md) - 说明FA模型下应用组件的启动规则和权限要求，包括同应用和跨应用组件启动的约束条件

### PageAbility组件

- [PageAbility组件概述](references/PageAbility组件概述.md) - 介绍PageAbility组件的基本概念、设计理念和在FA模型中的核心地位
- [创建PageAbility](references/创建PageAbility.md) - 详细说明如何创建一个PageAbility组件，包括代码实现和配置文件的编写方法
- [PageAbility组件配置](references/PageAbility组件配置.md) - 介绍PageAbility组件在config.json中的配置方法，包括各项属性的含义和使用规范
- [PageAbility的生命周期](references/PageAbility的生命周期.md) - 说明PageAbility组件的完整生命周期流程，包括Initialize、Active、Inactive、Background等回调的使用
- [PageAbility的启动模式](references/PageAbility的启动模式.md) - 介绍PageAbility组件支持的启动模式，包括单实例和多实例模式的配置方法
- [启动本地PageAbility](references/启动本地PageAbility.md) - 介绍启动同一应用内PageAbility组件的方法，包括参数传递和返回结果处理
- [启动指定页面](references/启动指定页面.md) - 说明如何启动PageAbility中的指定页面，实现精确的页面导航
- [启动远程PageAbility](references/启动远程PageAbility.md) - 介绍跨应用启动PageAbility组件的方法，包括跨设备启动的实现方式
- [停止PageAbility](references/停止PageAbility.md) - 说明如何正确停止PageAbility组件，包括资源释放和生命周期管理

### ServiceAbility组件

- [ServiceAbility组件概述](references/ServiceAbility组件概述.md) - 介绍ServiceAbility组件的基本概念和适用场景，用于实现后台服务和长时任务
- [创建ServiceAbility](references/创建ServiceAbility.md) - 详细说明如何创建一个ServiceAbility组件，包括代码实现和配置方法
- [ServiceAbility组件配置](references/ServiceAbility组件配置.md) - 介绍ServiceAbility组件在config.json中的配置方法，包括各项属性的含义
- [ServiceAbility的生命周期](references/ServiceAbility的生命周期.md) - 说明ServiceAbility组件的生命周期管理，包括Connect和Disconnect回调的处理
- [启动ServiceAbility](references/启动ServiceAbility.md) - 介绍通过startAbility方式启动ServiceAbility的方法和使用场景
- [连接ServiceAbility](references/连接ServiceAbility.md) - 介绍通过connectAbility方式连接ServiceAbility的方法，实现跨组件的服务调用和数据交互

### DataAbility组件

- [DataAbility组件概述](references/DataAbility组件概述.md) - 介绍DataAbility组件的基本概念，用于实现跨应用的数据共享和访问
- [创建DataAbility](references/创建DataAbility.md) - 详细说明如何创建一个DataAbility组件，包括数据操作接口的实现方法
- [DataAbility组件配置](references/DataAbility组件配置.md) - 介绍DataAbility组件在config.json中的配置方法，包括数据访问路径和权限声明
- [DataAbility的生命周期](references/DataAbility的生命周期.md) - 说明DataAbility组件的生命周期管理，包括初始化和数据操作的回调处理
- [DataAbility权限控制](references/DataAbility权限控制.md) - 介绍DataAbility组件的权限控制机制，包括读写权限的配置和跨应用访问的安全策略
- [启动DataAbility](references/启动DataAbility.md) - 介绍启动DataAbility组件的方法和使用场景
- [访问DataAbility](references/访问DataAbility.md) - 详细说明如何通过DataAbilityHelper访问其他应用的DataAbility，实现跨应用数据读写

### Want与应用间跳转

- [Want概述](references/Want概述.md) - 介绍Want作为信息传递载体的基本概念、属性和使用场景
- [信息传递载体Want](references/信息传递载体Want.md) - 详细说明Want的完整属性定义和使用方法，包括显式Want和隐式Want的构造方式
- [显式Want与隐式Want匹配规则](references/显式Want与隐式Want匹配规则.md) - 说明显式Want和隐式Want的匹配规则和优先级，帮助开发者正确使用Want实现组件启动
- [常见action与entities（不推荐使用）](references/常见action与entities（不推荐使用）.md) - 列出系统中常见的action和entities定义及其使用说明（已不推荐使用，建议迁移到应用链接方式）
- [使用显式Want启动应用组件](references/使用显式Want启动应用组件.md) - 介绍如何通过显式Want精确定位并启动目标应用组件的方法和开发步骤
- [应用间跳转概述](references/应用间跳转概述.md) - 介绍HarmonyOS应用间跳转的总体架构，包括Deep Linking和App Linking两种方式的对比
- [应用链接说明](references/应用链接说明.md) - 详细说明应用链接（App Linking）的概念、配置方法和使用规范
- [使用Deep Linking实现应用间跳转](references/使用Deep Linking实现应用间跳转.md) - 介绍通过Deep Linking实现应用间跳转的完整开发流程，包括链接配置和跳转实现
- [使用App Linking实现应用间跳转](references/使用App Linking实现应用间跳转.md) - 介绍通过App Linking实现应用间跳转的完整开发流程，包括链接验证和跳转规则
- [跳转规则](references/跳转规则.md) - 说明应用间跳转的优先级规则和匹配逻辑，包括Deep Linking和App Linking的优先级判断
- [获取目标应用的URL信息](references/获取目标应用的URL信息.md) - 介绍如何获取目标应用支持的URL信息，用于构建正确的应用链接
- [（可选）使用canOpenLink判断应用是否可访问](references/（可选）使用canOpenLink判断应用是否可访问.md) - 说明如何使用canOpenLink接口判断目标应用链接的可达性，优化跳转体验
- [显式Want跳转切换应用链接跳转适配指导](references/显式Want跳转切换应用链接跳转适配指导.md) - 提供从显式Want跳转方式迁移到应用链接跳转方式的适配指导和最佳实践

### 拉起指定应用

- [拉起指定应用概述](references/拉起指定应用概述.md) - 介绍拉起指定类型应用的总体方案和使用场景，包括startAbilityByType接口的设计思路
- [拉起指定类型的应用概述](references/拉起指定类型的应用概述.md) - 概述支持拉起的各类应用类型，包括金融、邮件、航班、快递、导航和图片编辑等
- [拉起金融类应用（startAbilityByType）](references/拉起金融类应用（startAbilityByType）.md) - 介绍如何使用startAbilityByType接口拉起金融类应用，实现支付、转账等金融场景的跳转
- [拉起邮件类应用（startAbilityByType）](references/拉起邮件类应用（startAbilityByType）.md) - 介绍如何使用startAbilityByType接口拉起邮件类应用，实现邮件发送和查看功能
- [拉起邮件类应用（mailto方式）](references/拉起邮件类应用（mailto方式）.md) - 介绍通过mailto协议方式拉起邮件应用的方法，适用于简单的邮件发送场景
- [拉起航班类应用（startAbilityByType）](references/拉起航班类应用（startAbilityByType）.md) - 介绍如何使用startAbilityByType接口拉起航班类应用，实现航班查询和预订功能
- [拉起文件处理类应用（startAbility）](references/拉起文件处理类应用（startAbility）.md) - 介绍如何使用startAbility接口拉起文件处理类应用，实现文件打开、编辑和分享功能
- [拉起快递类应用（startAbilityByType）](references/拉起快递类应用（startAbilityByType）.md) - 介绍如何使用startAbilityByType接口拉起快递类应用，实现快递查询和物流追踪功能
- [拉起导航类应用（startAbilityByType）](references/拉起导航类应用（startAbilityByType）.md) - 介绍如何使用startAbilityByType接口拉起导航类应用，实现路线规划和导航跳转
- [拉起图片编辑类应用（startAbilityByType）](references/拉起图片编辑类应用（startAbilityByType）.md) - 介绍如何使用startAbilityByType接口拉起图片编辑类应用，实现图片裁剪、滤镜等编辑功能
- [拉起系统应用](references/拉起系统应用.md) - 介绍如何拉起系统内置应用，包括拨号、短信、浏览器等系统应用的调用方法

### 意图框架

- [意图框架概述](references/意图框架概述.md) - 介绍HarmonyOS意图框架的设计理念、整体架构和核心概念，帮助开发者理解意图驱动开发的思想
- [意图开发概述](references/意图开发概述.md) - 概述意图开发的两种方式（配置文件和装饰器），包括开发流程和基本步骤
- [使用配置文件开发意图](references/使用配置文件开发意图.md) - 详细说明如何通过配置文件方式开发意图，包括意图定义、参数配置和关联规则的编写方法
- [使用装饰器开发意图](references/使用装饰器开发意图.md) - 详细说明如何通过装饰器方式开发意图，包括注解使用和意图函数的定义方法
- [调试意图](references/调试意图.md) - 介绍意图开发的调试方法和工具，帮助开发者排查意图匹配和执行过程中的问题
- [附录：标准意图接入规范](references/附录：标准意图接入规范.md) - 提供标准意图接入的完整规范说明，包括意图命名规范、参数定义规范和接入流程

### 多端协同与其他能力

- [通过Call调用实现多端协同](references/通过Call调用实现多端协同.md) - 介绍如何通过Call调用机制实现多设备间的协同操作，包括跨设备组件调用和数据传递
- [申请授权](references/申请授权.md) - 介绍应用运行时权限的申请方法，包括权限声明、动态申请和用户授权流程
- [获取应用异常退出原因](references/获取应用异常退出原因.md) - 说明如何获取应用异常退出的原因信息，帮助开发者定位和修复崩溃问题
- [获取/设置环境变量](references/获取_设置环境变量.md) - 介绍应用环境变量的获取和设置方法，用于管理应用运行环境的配置参数
- [应用预加载](references/应用预加载.md) - 介绍应用预加载功能，通过提前加载资源来优化应用启动速度和用户体验
- [应用启动框架AppStartup](references/应用启动框架AppStartup.md) - 详细说明AppStartup框架的使用方法，帮助开发者优化应用启动流程和初始化任务管理
- [窗口属性](references/窗口属性.md) - 介绍窗口属性的配置方法，包括窗口尺寸、位置、亮度等属性的设置和获取
- [创建/终止Native子进程（C/C++）](references/创建_终止Native子进程（C_C++）.md) - 介绍如何通过C/C++接口创建和终止Native子进程，实现多进程架构下的任务处理
- [获取Native子进程退出信息](references/获取Native子进程退出信息.md) - 说明如何获取Native子进程的退出状态和退出原因信息，用于进程生命周期管理
