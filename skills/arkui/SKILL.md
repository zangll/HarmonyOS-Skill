---
name: arkui
description: ArkUI为HarmonyOS提供完整的UI框架，包括声明式和类Web开发范式、丰富的组件、布局、动画、状态管理（V1/V2）、自定义渲染、Navigation路由以及NDK构建UI能力。
---

## 功能说明

ArkUI（方舟UI框架）为应用的UI开发提供完整的基础设施，包括简洁的UI语法、丰富的UI功能（组件、布局、动画以及交互事件）以及实时界面预览工具。框架支持两种开发范式：基于ArkTS的声明式开发范式（推荐）和兼容JS的类Web开发范式。声明式开发范式从组件、动画和状态管理三个维度提供UI绘制能力，适用于复杂应用的高效开发。

状态管理是ArkUI的核心机制，分为V1和V2两个版本。V1提供@State、@Prop、@Link、@Provide/@Consume、@Observed/@ObjectLink等装饰器管理组件级和应用级状态；V2提供@Local、@Param、@Event、@Monitor、@ObservedV2/@Trace、@Provider/@Consumer等增强装饰器，推荐新应用直接使用V2版本。全局状态管理支持AppStorage/AppStorageV2（应用全局）、LocalStorage（页面级）和PersistentStorage/PersistenceV2（持久化）。框架还支持MVVM模式、自定义组件生命周期管理、组件冻结、渲染控制（ForEach、LazyForEach、Repeat、if/else）等高级能力。

ArkUI提供丰富的UI组件和布局能力，包括线性布局（Row/Column）、层叠布局（Stack）、弹性布局（Flex）、相对布局（RelativeContainer）、栅格布局（GridRow/GridCol）等布局系统，以及List、Grid、Swiper、WaterFlow、Tabs等容器组件。动画系统涵盖属性动画、帧动画、转场动画、粒子动画、弹簧曲线等。交互方面支持手势事件（触屏、鼠标、键盘、触控板、表冠、游戏手柄）、拖拽、焦点处理等。高级能力包括Navigation路由、自定义组件/节点/渲染、NDK构建UI、画中画、智慧多窗、嵌入式组件、无障碍、国际化、窗口和屏幕管理等。

## 使用场景

开发HarmonyOS应用的UI界面时，请使用ArkUI框架。对于新项目，推荐使用声明式开发范式（ArkTS语言）。当需要构建动态交互界面时，请使用状态管理装饰器（V1或V2）驱动UI更新。当需要页面导航和路由管理时，请使用Navigation组件替代Router。当需要实现自定义绘制效果时，可使用Canvas组件或自定义渲染节点（RenderNode）。

当标准组件无法满足需求时，请使用自定义能力：自定义组件、自定义节点（FrameNode、BuilderNode、RenderNode）、自定义绘制修改器（DrawModifier）、属性修改器（AttributeModifier）等。当需要使用C/C++构建UI时，请使用NDK接口。当应用需要适配深浅色、多语言、智慧多窗、折叠屏等场景时，请使用对应的适配和主题换肤能力。

## 典型场景

- 如何选择状态管理方案（V1与V2的区别、装饰器选型）
- 如何使用Navigation实现页面路由和导航管理
- 如何使用@State、@Link、@Prop等装饰器实现父子组件数据同步
- 如何实现属性动画、帧动画、转场动画和弹簧动画效果
- 如何使用List、Grid、WaterFlow等容器组件实现列表和网格布局
- 如何使用自定义组件、自定义节点和自定义渲染实现复杂UI需求
- 如何处理手势事件冲突和实现多层级手势交互
- 如何实现应用沉浸式效果和窗口管理
- 如何进行V1到V2状态管理的迁移
- 如何使用NDK接口在C/C++中构建UI界面

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### Kit简介与概述

- [ArkUI简介](references/ArkUI简介.md) - 介绍ArkUI框架的整体架构、两种开发范式和分层API选型建议
- [ArkUI术语](references/ArkUI术语.md) - 解释ArkUI开发中涉及的专业术语
- [UI开发（ArkTS声明式开发范式）概述](references/UI开发（ArkTS声明式开发范式）概述.md) - 概述ArkTS声明式开发范式的基本概念和开发流程
- [UI开发 (兼容JS的类Web开发范式)概述](references/UI开发 (兼容JS的类Web开发范式)概述.md) - 概述兼容JS的类Web开发范式的基本概念
- [组件介绍](references/组件介绍.md) - 介绍ArkUI提供的UI组件体系
- [基本语法概述](references/基本语法概述.md) - 概述ArkTS声明式UI的基本语法
- [基础知识](references/基础知识.md) - 介绍ArkUI开发所需的基础知识
- [文件组织](references/文件组织.md) - 说明ArkUI应用的文件组织方式
- [声明式UI描述](references/声明式UI描述.md) - 说明声明式UI的描述语法

### 状态管理V2（装饰器）

- [@Local装饰器：组件内部状态](references/@Local装饰器：组件内部状态.md) - 说明V2版本@Local装饰器的用法，用于管理组件内部状态
- [@Param：组件外部输入](references/@Param：组件外部输入.md) - 说明V2版本@Param装饰器的用法，用于接收组件外部输入参数
- [@Event装饰器：规范组件输出](references/@Event装饰器：规范组件输出.md) - 说明V2版本@Event装饰器的用法，用于规范组件输出事件
- [@Once：初始化同步一次](references/@Once：初始化同步一次.md) - 说明V2版本@Once装饰器的用法，实现初始化时同步一次
- [@Monitor装饰器：状态变量修改异步监听](references/@Monitor装饰器：状态变量修改异步监听.md) - 说明V2版本@Monitor装饰器的用法，用于异步监听状态变量修改
- [@Computed装饰器：计算属性](references/@Computed装饰器：计算属性.md) - 说明V2版本@Computed装饰器的用法，用于定义计算属性
- [@ObservedV2装饰器和@Trace装饰器：类属性变化观测](references/@ObservedV2装饰器和@Trace装饰器：类属性变化观测.md) - 说明V2版本@ObservedV2和@Trace装饰器的用法，用于观测类属性变化
- [@Type装饰器：标记类属性的类型](references/@Type装饰器：标记类属性的类型.md) - 说明V2版本@Type装饰器的用法，用于标记类属性的类型信息
- [@Provider装饰器和@Consumer装饰器：跨组件层级双向同步](references/@Provider装饰器和@Consumer装饰器：跨组件层级双向同步.md) - 说明V2版本@Provider和@Consumer装饰器的用法，实现跨组件层级双向同步
- [@SyncMonitor装饰器：状态变量修改同步监听](references/@SyncMonitor装饰器：状态变量修改同步监听.md) - 说明V2版本@SyncMonitor装饰器的用法，用于同步监听状态变量修改
- [@Env：环境变量](references/@Env：环境变量.md) - 说明V2版本@Env装饰器的用法，用于注入环境变量
- [@ReusableV2装饰器：V2组件复用](references/@ReusableV2装饰器：V2组件复用.md) - 说明V2版本@ReusableV2装饰器的用法，用于实现V2组件复用

### 状态管理V1（装饰器）

- [@State装饰器：组件内状态](references/@State装饰器：组件内状态.md) - 说明V1版本@State装饰器的用法，用于管理组件内状态
- [@Prop装饰器：父子单向同步](references/@Prop装饰器：父子单向同步.md) - 说明V1版本@Prop装饰器的用法，实现父子组件单向数据同步
- [@Link装饰器：父子双向同步](references/@Link装饰器：父子双向同步.md) - 说明V1版本@Link装饰器的用法，实现父子组件双向数据同步
- [@Provide装饰器和@Consume装饰器：与后代组件双向同步](references/@Provide装饰器和@Consume装饰器：与后代组件双向同步.md) - 说明V1版本@Provide和@Consume装饰器的用法，实现与后代组件双向同步
- [@Observed装饰器和@ObjectLink装饰器：嵌套类对象属性变化](references/@Observed装饰器和@ObjectLink装饰器：嵌套类对象属性变化.md) - 说明V1版本@Observed和@ObjectLink装饰器的用法，用于观测嵌套类对象属性变化
- [@Watch装饰器：状态变量更改通知](references/@Watch装饰器：状态变量更改通知.md) - 说明V1版本@Watch装饰器的用法，用于监听状态变量更改并发出通知
- [@Track装饰器：class对象属性级更新](references/@Track装饰器：class对象属性级更新.md) - 说明V1版本@Track装饰器的用法，实现class对象属性级别的更新
- [@Require装饰器：校验构造传参](references/@Require装饰器：校验构造传参.md) - 说明@Require装饰器的用法，用于校验组件构造时的必传参数
- [@Reusable装饰器：V1组件复用](references/@Reusable装饰器：V1组件复用.md) - 说明V1版本@Reusable装饰器的用法，用于实现V1组件复用

### 全局状态管理

- [AppStorage：应用全局的UI状态存储](references/AppStorage：应用全局的UI状态存储.md) - 说明V1版本AppStorage的用法，实现应用全局UI状态存储
- [AppStorageV2_ 应用全局UI状态存储](references/AppStorageV2_ 应用全局UI状态存储.md) - 说明V2版本AppStorageV2的用法，实现应用全局UI状态存储
- [LocalStorage：页面级UI状态存储](references/LocalStorage：页面级UI状态存储.md) - 说明LocalStorage的用法，实现页面级UI状态存储
- [PersistentStorage：持久化存储UI状态](references/PersistentStorage：持久化存储UI状态.md) - 说明V1版本PersistentStorage的用法，实现UI状态的持久化存储
- [PersistenceV2_ 持久化存储UI状态](references/PersistenceV2_ 持久化存储UI状态.md) - 说明V2版本PersistenceV2的用法，实现UI状态的持久化存储
- [Environment：设备环境查询](references/Environment：设备环境查询.md) - 说明Environment的用法，用于查询设备环境参数

### 状态管理框架与迁移

- [MVVM模式（V1）](references/MVVM模式（V1）.md) - 说明V1版本的MVVM模式工作机制
- [MVVM模式（V2）](references/MVVM模式（V2）.md) - 说明V2版本的MVVM模式工作机制
- [状态管理概述](references/状态管理概述.md) - 概述ArkUI状态管理的整体架构和V1/V2版本介绍
- [状态管理术语](references/状态管理术语.md) - 解释状态管理相关的专业术语
- [状态管理原理介绍](references/状态管理原理介绍.md) - 介绍状态管理的工作原理和内部机制
- [管理应用拥有的状态概述](references/管理应用拥有的状态概述.md) - 概述应用级状态管理的整体方案
- [V1-V2迁移概述](references/V1-V2迁移概述.md) - 概述从状态管理V1迁移到V2的整体方案
- [状态管理V1和V2更新机制差异](references/状态管理V1和V2更新机制差异.md) - 对比状态管理V1和V2的更新机制差异
- [状态管理V1和V2混用指导（API version 19及之后）](references/状态管理V1和V2混用指导（API version 19及之后）.md) - 指导在API version 19及之后版本中混用V1和V2状态管理
- [状态管理V1和V2混用指导（API version 19前）](references/状态管理V1和V2混用指导（API version 19前）.md) - 指导在API version 19之前版本中混用V1和V2状态管理
- [应用内状态变量迁移](references/应用内状态变量迁移.md) - 指导应用内状态变量从V1迁移到V2
- [组件内状态变量迁移](references/组件内状态变量迁移.md) - 指导组件内状态变量从V1迁移到V2
- [数据对象状态变量迁移](references/数据对象状态变量迁移.md) - 指导数据对象状态变量从V1迁移到V2
- [内置对象的迁移](references/内置对象的迁移.md) - 指导内置对象从V1迁移到V2
- [组件复用迁移](references/组件复用迁移.md) - 指导组件复用机制从V1迁移到V2
- [渲染控制概述](references/渲染控制概述.md) - 概述渲染控制的机制和能力
- [循环渲染迁移](references/循环渲染迁移.md) - 指导循环渲染从ForEach/LazyForEach迁移到Repeat
- [AnimateTo使用迁移](references/AnimateTo使用迁移.md) - 指导AnimateTo的使用迁移方法
- [状态变量改变不触发组件刷新问题常用定位方法](references/状态变量改变不触发组件刷新问题常用定位方法.md) - 提供状态变量改变但不触发组件刷新问题的常用定位方法
- [应用内状态管理和其他常见问题](references/应用内状态管理和其他常见问题.md) - 汇总应用内状态管理的常见问题及解决方法
- [组件内状态管理常见问题](references/组件内状态管理常见问题.md) - 汇总组件内状态管理的常见问题及解决方法
- [数据对象状态管理常见问题](references/数据对象状态管理常见问题.md) - 汇总数据对象状态管理的常见问题及解决方法

### 状态管理工具接口

- [makeObserved接口：将非观察数据变为可观察数据](references/makeObserved接口：将非观察数据变为可观察数据.md) - 说明makeObserved接口的用法，将非观察数据变为可观察数据
- [getTarget接口：获取状态管理框架代理前的原始对象](references/getTarget接口：获取状态管理框架代理前的原始对象.md) - 说明getTarget接口的用法，获取代理前的原始对象
- [canBeObserved接口：判断对象是否可被观察](references/canBeObserved接口：判断对象是否可被观察.md) - 说明canBeObserved接口的用法，判断对象是否可被观察
- [applySync_flushUpdates_flushUIUpdates接口：同步刷新](references/applySync_flushUpdates_flushUIUpdates接口：同步刷新.md) - 说明同步刷新相关接口的用法
- [addMonitor_clearMonitor接口：动态添加_取消监听](references/addMonitor_clearMonitor接口：动态添加_取消监听.md) - 说明动态添加和取消监听接口的用法
- [!!语法：双向绑定](references/!!语法：双向绑定.md) - 说明!!双向绑定语法的用法
- [$$语法：系统组件双向同步](references/$$语法：系统组件双向同步.md) - 说明$$系统组件双向同步语法的用法
- [UI装饰器总览](references/UI装饰器总览.md) - 总览ArkUI提供的所有UI装饰器

### 自定义构建函数与样式

- [@Builder装饰器：自定义构建函数](references/@Builder装饰器：自定义构建函数.md) - 说明@Builder装饰器的用法，用于定义自定义构建函数
- [@BuilderParam装饰器：引用@Builder函数](references/@BuilderParam装饰器：引用@Builder函数.md) - 说明@BuilderParam装饰器的用法，用于引用@Builder函数
- [@LocalBuilder装饰器： 维持组件关系](references/@LocalBuilder装饰器： 维持组件关系.md) - 说明@LocalBuilder装饰器的用法，维持组件关系
- [@Styles装饰器：定义组件重用样式](references/@Styles装饰器：定义组件重用样式.md) - 说明@Styles装饰器的用法，用于定义可复用的组件样式
- [@Extend装饰器：定义扩展组件样式](references/@Extend装饰器：定义扩展组件样式.md) - 说明@Extend装饰器的用法，用于定义扩展组件样式
- [@AnimatableExtend装饰器：定义可动画属性](references/@AnimatableExtend装饰器：定义可动画属性.md) - 说明@AnimatableExtend装饰器的用法，用于定义可动画属性
- [stateStyles：多态样式](references/stateStyles：多态样式.md) - 说明stateStyles多态样式的用法
- [mutableBuilder：实现全局@Builder动态更新](references/mutableBuilder：实现全局@Builder动态更新.md) - 说明mutableBuilder的用法，实现全局@Builder动态更新
- [wrapBuilder：封装全局@Builder](references/wrapBuilder：封装全局@Builder.md) - 说明wrapBuilder的用法，用于封装全局@Builder

### Navigation路由

- [组件导航和页面路由概述](references/组件导航和页面路由概述.md) - 概述组件导航和页面路由的整体方案
- [Navigation基础架构介绍](references/Navigation基础架构介绍.md) - 介绍Navigation组件的基础架构设计
- [Navigation页面路由](references/Navigation页面路由.md) - 说明Navigation页面路由的开发方法
- [Navigation子页面](references/Navigation子页面.md) - 说明Navigation子页面的管理方法
- [Navigation分栏开发](references/Navigation分栏开发.md) - 说明Navigation分栏模式的开发方法
- [Navigation跨包路由](references/Navigation跨包路由.md) - 说明Navigation跨包路由的实现方法
- [Navigation转场动画](references/Navigation转场动画.md) - 说明Navigation转场动画的实现方法
- [Navigation动画常见问题](references/Navigation动画常见问题.md) - 汇总Navigation动画的常见问题及解决方法
- [Router切换Navigation](references/Router切换Navigation.md) - 指导如何从Router迁移到Navigation
- [页面路由](references/页面路由.md) - 说明页面路由的开发方法
- [页面路由 (@ohos.router)(不推荐)](references/页面路由 (@ohos.router)(不推荐).md) - 说明Router页面路由的用法（不推荐，建议使用Navigation）
- [页面转场动画 (不推荐)](references/页面转场动画 (不推荐).md) - 说明页面转场动画的用法（不推荐）

### 渲染控制

- [ForEach：循环渲染](references/ForEach：循环渲染.md) - 说明ForEach循环渲染的用法
- [LazyForEach：数据懒加载](references/LazyForEach：数据懒加载.md) - 说明LazyForEach数据懒加载的用法
- [Repeat：可复用的循环渲染](references/Repeat：可复用的循环渲染.md) - 说明Repeat可复用循环渲染的用法
- [if_else：条件渲染](references/if_else：条件渲染.md) - 说明if/else条件渲染的用法
- [ContentSlot：混合开发](references/ContentSlot：混合开发.md) - 说明ContentSlot混合开发的用法

### 布局

- [布局概述](references/布局概述.md) - 概述ArkUI提供的布局系统
- [布局说明](references/布局说明.md) - 说明各布局方式的特点和选型建议
- [线性布局 (Row_Column)](references/线性布局 (Row_Column).md) - 说明线性布局Row和Column的用法
- [层叠布局 (Stack)](references/层叠布局 (Stack).md) - 说明层叠布局Stack的用法
- [弹性布局 (Flex)](references/弹性布局 (Flex).md) - 说明弹性布局Flex的用法
- [相对布局 (RelativeContainer)](references/相对布局 (RelativeContainer).md) - 说明相对布局RelativeContainer的用法
- [栅格布局](references/栅格布局.md) - 说明栅格布局的概念和原理
- [栅格布局 (GridRow_GridCol)](references/栅格布局 (GridRow_GridCol).md) - 说明栅格布局GridRow和GridCol的用法
- [检查页面布局](references/检查页面布局.md) - 说明如何检查页面布局效果

### 列表与网格

- [列表与网格概述](references/列表与网格概述.md) - 概述列表和网格组件的功能特点
- [创建列表 (List)](references/创建列表 (List).md) - 说明如何创建List列表组件
- [使用列表](references/使用列表.md) - 说明列表组件的使用方法
- [创建网格 (Grid_GridItem)](references/创建网格 (Grid_GridItem).md) - 说明如何创建Grid网格组件
- [使用网格](references/使用网格.md) - 说明网格组件的使用方法
- [创建轮播 (Swiper)](references/创建轮播 (Swiper).md) - 说明如何创建Swiper轮播组件
- [创建瀑布流（WaterFlow）](references/创建瀑布流（WaterFlow）.md) - 说明如何创建WaterFlow瀑布流组件
- [使用瀑布流](references/使用瀑布流.md) - 说明瀑布流组件的使用方法

### 组件 - 按钮、文本、输入

- [按钮 (Button)](references/按钮 (Button).md) - 说明Button按钮组件的用法
- [切换按钮 (Toggle)](references/切换按钮 (Toggle).md) - 说明Toggle切换按钮的用法
- [单选框 (Radio)](references/单选框 (Radio).md) - 说明Radio单选框的用法
- [进度条 (Progress)](references/进度条 (Progress).md) - 说明Progress进度条的用法
- [选项卡 (Tabs)](references/选项卡 (Tabs).md) - 说明Tabs选项卡的用法
- [文本显示 (Text_Span)](references/文本显示 (Text_Span).md) - 说明Text和Span文本显示组件的用法
- [文本输入 (TextInput_TextArea_Search)](references/文本输入 (TextInput_TextArea_Search).md) - 说明TextInput、TextArea和Search文本输入组件的用法
- [富文本编辑（RichEditor）](references/富文本编辑（RichEditor）.md) - 说明RichEditor富文本编辑组件的用法
- [文本概述](references/文本概述.md) - 概述文本组件的功能和分类
- [属性字符串（StyledString_MutableStyledString）](references/属性字符串（StyledString_MutableStyledString）.md) - 说明StyledString和MutableStyledString属性字符串的用法
- [Text组件的文本绘制与显示](references/Text组件的文本绘制与显示.md) - 说明Text组件的文本绘制与显示原理
- [使用文本常见问题](references/使用文本常见问题.md) - 汇总文本使用中的常见问题及解决方法
- [添加标题行和文本区域](references/添加标题行和文本区域.md) - 说明如何添加标题行和文本区域
- [添加留言区域](references/添加留言区域.md) - 说明如何添加留言区域
- [表单与选择组件概述](references/表单与选择组件概述.md) - 概述表单和选择类组件
- [按钮与选择组件常见问题](references/按钮与选择组件常见问题.md) - 汇总按钮与选择组件的常见问题及解决方法

### 组件 - 图片、视频、图形

- [显示图片 (Image)](references/显示图片 (Image).md) - 说明Image图片显示组件的用法
- [添加图片区域](references/添加图片区域.md) - 说明如何添加图片区域
- [视频播放 (Video)](references/视频播放 (Video).md) - 说明Video视频播放组件的用法
- [图标小符号 (SymbolGlyph_SymbolSpan)](references/图标小符号 (SymbolGlyph_SymbolSpan).md) - 说明SymbolGlyph和SymbolSpan图标小符号的用法
- [图文混排](references/图文混排.md) - 说明图文混排能力的用法

### 组件 - 画布与绘制

- [使用画布绘制自定义图形 (Canvas)](references/使用画布绘制自定义图形 (Canvas).md) - 说明如何使用Canvas画布绘制自定义图形
- [Canvas对象](references/Canvas对象.md) - 说明Canvas对象的属性和方法
- [CanvasRenderingContext2D对象](references/CanvasRenderingContext2D对象.md) - 说明CanvasRenderingContext2D对象的属性和方法
- [OffscreenCanvasRenderingContext2D对象](references/OffscreenCanvasRenderingContext2D对象.md) - 说明OffscreenCanvasRenderingContext2D对象的属性和方法
- [Path2D对象](references/Path2D对象.md) - 说明Path2D对象的属性和方法
- [几何图形绘制概述](references/几何图形绘制概述.md) - 概述几何图形绘制的能力
- [绘制几何图形 (Shape)](references/绘制几何图形 (Shape).md) - 说明Shape几何图形绘制组件的用法
- [绘制路径](references/绘制路径.md) - 说明路径绘制的方法
- [绘制图形](references/绘制图形.md) - 说明图形绘制的方法
- [绘制文本](references/绘制文本.md) - 说明文本绘制的方法
- [使用WebGL绘制图形](references/使用WebGL绘制图形.md) - 说明如何使用WebGL绘制图形

### 组件 - 弹窗与菜单

- [弹窗概述](references/弹窗概述.md) - 概述弹窗组件的功能和分类
- [弹出框概述](references/弹出框概述.md) - 概述弹出框的功能和分类
- [弹出框层级管理](references/弹出框层级管理.md) - 说明弹出框的层级管理机制
- [弹出框焦点策略](references/弹出框焦点策略.md) - 说明弹出框的焦点策略
- [弹出框控制器](references/弹出框控制器.md) - 说明弹出框控制器的用法
- [弹出框蒙层控制](references/弹出框蒙层控制.md) - 说明弹出框蒙层的控制方法
- [基础自定义弹出框 (CustomDialog)](references/基础自定义弹出框 (CustomDialog).md) - 说明CustomDialog自定义弹出框的用法
- [固定样式弹出框](references/固定样式弹出框.md) - 说明固定样式弹出框的用法
- [构建弹窗](references/构建弹窗.md) - 说明如何构建自定义弹窗
- [页面级弹出框](references/页面级弹出框.md) - 说明页面级弹出框的用法
- [不依赖UI组件的全局自定义弹出框 (openCustomDialog)](references/不依赖UI组件的全局自定义弹出框 (openCustomDialog).md) - 说明不依赖UI组件的全局自定义弹出框的用法
- [气泡提示概述](references/气泡提示概述.md) - 概述气泡提示的功能和分类
- [气泡提示（Popup）](references/气泡提示（Popup）.md) - 说明Popup气泡提示的用法
- [不依赖UI组件的全局气泡提示 (openPopup)](references/不依赖UI组件的全局气泡提示 (openPopup).md) - 说明不依赖UI组件的全局气泡提示的用法
- [即时反馈（Toast）](references/即时反馈（Toast）.md) - 说明Toast即时反馈的用法
- [菜单概述](references/菜单概述.md) - 概述菜单的功能和分类
- [菜单控制（Menu）](references/菜单控制（Menu）.md) - 说明Menu菜单控制的用法
- [不依赖UI组件的全局菜单 (openMenu)](references/不依赖UI组件的全局菜单 (openMenu).md) - 说明不依赖UI组件的全局菜单的用法
- [弹窗组件常见问题](references/弹窗组件常见问题.md) - 汇总弹窗组件的常见问题及解决方法

### 组件 - 模态页面

- [绑定模态页面概述](references/绑定模态页面概述.md) - 概述模态页面的功能和分类
- [绑定半模态页面（bindSheet）](references/绑定半模态页面（bindSheet）.md) - 说明半模态页面bindSheet的用法
- [绑定全模态页面（bindContentCover）](references/绑定全模态页面（bindContentCover）.md) - 说明全模态页面bindContentCover的用法
- [模态转场](references/模态转场.md) - 说明模态转场动画的实现方法

### 组件 - 其他

- [添加容器](references/添加容器.md) - 说明如何添加容器组件
- [添加交互](references/添加交互.md) - 说明如何添加交互功能
- [感知组件可见性](references/感知组件可见性.md) - 说明如何感知组件的可见性变化
- [形状裁剪（clipShape）](references/形状裁剪（clipShape）.md) - 说明clipShape形状裁剪的用法
- [设置浮层（OverlayManager）](references/设置浮层（OverlayManager）.md) - 说明OverlayManager浮层设置的用法
- [使用组件截图（ComponentSnapshot）](references/使用组件截图（ComponentSnapshot）.md) - 说明ComponentSnapshot组件截图的用法
- [粒子动画](references/粒子动画.md) - 说明粒子动画的实现方法
- [媒体查询 (@ohos.mediaquery)](references/媒体查询 (@ohos.mediaquery).md) - 说明媒体查询的用法
- [全屏启动元服务组件（FullScreenLaunchComponent）](references/全屏启动元服务组件（FullScreenLaunchComponent）.md) - 说明FullScreenLaunchComponent全屏启动元服务组件的用法
- [旋转屏动画](references/旋转屏动画.md) - 说明旋转屏动画的实现方法

### 自定义组件

- [创建自定义组件](references/创建自定义组件.md) - 说明如何创建自定义组件
- [构建自定义组件](references/构建自定义组件.md) - 说明如何构建自定义组件
- [自定义组件](references/自定义组件.md) - 说明自定义组件的概念和用法
- [自定义组合](references/自定义组合.md) - 说明自定义组合的实现方法
- [自定义组件成员属性访问限定符使用限制](references/自定义组件成员属性访问限定符使用限制.md) - 说明自定义组件成员属性访问限定符的使用限制
- [自定义组件的自定义布局](references/自定义组件的自定义布局.md) - 说明自定义组件自定义布局的实现方法
- [自定义组件生命周期](references/自定义组件生命周期.md) - 说明自定义组件的生命周期管理
- [自定义组件生命周期（推荐）](references/自定义组件生命周期（推荐）.md) - 说明推荐的自定义组件生命周期管理方式
- [自定义组件冻结功能（V1）](references/自定义组件冻结功能（V1）.md) - 说明V1版本自定义组件冻结功能的用法
- [自定义组件冻结功能（V2）](references/自定义组件冻结功能（V2）.md) - 说明V2版本自定义组件冻结功能的用法
- [生命周期](references/生命周期.md) - 说明应用和组件的生命周期机制
- [自定义能力概述](references/自定义能力概述.md) - 概述ArkUI的自定义能力体系
- [自定义扩展能力概述](references/自定义扩展能力概述.md) - 概述自定义扩展能力的体系
- [组件扩展概述](references/组件扩展概述.md) - 概述组件扩展的能力

### 自定义节点与渲染

- [自定义节点概述](references/自定义节点概述.md) - 概述自定义节点的能力和分类
- [自定义节点常见问题](references/自定义节点常见问题.md) - 汇总自定义节点的常见问题及解决方法
- [查询和操作自定义节点](references/查询和操作自定义节点.md) - 说明如何查询和操作自定义节点
- [设置自定义节点跨语言属性](references/设置自定义节点跨语言属性.md) - 说明如何设置自定义节点的跨语言属性
- [自定义占位节点](references/自定义占位节点.md) - 说明自定义占位节点的用法
- [自定义声明式节点 (BuilderNode)](references/自定义声明式节点 (BuilderNode).md) - 说明BuilderNode声明式节点的用法
- [自定义组件节点 (FrameNode)](references/自定义组件节点 (FrameNode).md) - 说明FrameNode组件节点的用法
- [构建渲染节点](references/构建渲染节点.md) - 说明如何构建渲染节点
- [自定义渲染节点 (RenderNode)](references/自定义渲染节点 (RenderNode).md) - 说明RenderNode渲染节点的用法
- [自定义渲染 (XComponent)](references/自定义渲染 (XComponent).md) - 说明XComponent自定义渲染的用法
- [命令式节点常见问题](references/命令式节点常见问题.md) - 汇总命令式节点的常见问题及解决方法

### 自定义样式与修改器

- [自定义绘制](references/自定义绘制.md) - 概述自定义绘制的能力
- [自定义绘制修改器 (DrawModifier)](references/自定义绘制修改器 (DrawModifier).md) - 说明DrawModifier绘制修改器的用法
- [属性修改器 (AttributeModifier)](references/属性修改器 (AttributeModifier).md) - 说明AttributeModifier属性修改器的用法
- [属性更新器 (AttributeUpdater)](references/属性更新器 (AttributeUpdater).md) - 说明AttributeUpdater属性更新器的用法
- [内容修改器 (ContentModifier)](references/内容修改器 (ContentModifier).md) - 说明ContentModifier内容修改器的用法
- [自定义属性动画](references/自定义属性动画.md) - 说明自定义属性动画的实现方法

### 动画

- [动画概述](references/动画概述.md) - 概述ArkUI动画系统的整体架构
- [动画](references/动画.md) - 说明动画功能的基本概念
- [动画动效](references/动画动效.md) - 说明动画动效的实现方法
- [动画曲线概述](references/动画曲线概述.md) - 概述动画曲线的分类和特点
- [传统曲线](references/传统曲线.md) - 说明传统动画曲线的用法
- [弹簧曲线](references/弹簧曲线.md) - 说明弹簧动画曲线的用法
- [动画衔接](references/动画衔接.md) - 说明动画衔接的实现方法
- [动画帧](references/动画帧.md) - 说明动画帧的概念和用法
- [属性动画概述](references/属性动画概述.md) - 概述属性动画的能力
- [属性样式动画](references/属性样式动画.md) - 说明属性样式动画的实现方法
- [实现属性动画](references/实现属性动画.md) - 说明如何实现属性动画效果
- [使用动画](references/使用动画.md) - 说明动画的使用方法
- [组件动画](references/组件动画.md) - 说明组件动画的实现方法
- [组件动画-1](references/组件动画-1.md) - 说明更多组件动画的实现方法
- [转场动画概述](references/转场动画概述.md) - 概述转场动画的能力和分类
- [出现_消失转场](references/出现_消失转场.md) - 说明出现和消失转场动画的实现方法
- [共享元素转场 (一镜到底)](references/共享元素转场 (一镜到底).md) - 说明共享元素转场（一镜到底）的实现方法
- [帧动画（ohos.animator）](references/帧动画（ohos.animator）.md) - 说明帧动画animator的用法
- [阴影](references/阴影.md) - 说明阴影效果的实现方法
- [模糊](references/模糊.md) - 说明模糊效果的实现方法
- [色彩](references/色彩.md) - 说明色彩系统的使用方法

### 手势与交互

- [交互基础机制说明](references/交互基础机制说明.md) - 说明交互的基础机制
- [交互响应概述](references/交互响应概述.md) - 概述交互响应的机制
- [绑定手势方法](references/绑定手势方法.md) - 说明绑定手势的方法
- [绑定手势事件](references/绑定手势事件.md) - 说明绑定手势事件的方法
- [单一手势](references/单一手势.md) - 说明单一手势的类型和用法
- [组合手势](references/组合手势.md) - 说明组合手势的实现方法
- [手势冲突处理](references/手势冲突处理.md) - 说明手势冲突的处理方法
- [手势事件](references/手势事件.md) - 说明手势事件的处理机制
- [多层级手势事件](references/多层级手势事件.md) - 说明多层级手势事件的处理方法
- [监听组件事件](references/监听组件事件.md) - 说明如何监听组件事件
- [监听输入框事件](references/监听输入框事件.md) - 说明如何监听输入框事件
- [监听组件布局和绘制送显事件](references/监听组件布局和绘制送显事件.md) - 说明如何监听组件布局和绘制送显事件
- [拖拽事件](references/拖拽事件.md) - 说明拖拽事件的处理方法
- [支持统一拖拽](references/支持统一拖拽.md) - 说明统一拖拽的实现方法
- [支持焦点处理](references/支持焦点处理.md) - 说明焦点处理的实现方法
- [动态属性设置常见问题](references/动态属性设置常见问题.md) - 汇总动态属性设置的常见问题及解决方法

### 输入事件

- [支持触屏输入事件](references/支持触屏输入事件.md) - 说明触屏输入事件的处理方法
- [支持鼠标输入事件](references/支持鼠标输入事件.md) - 说明鼠标输入事件的处理方法
- [支持键盘输入事件](references/支持键盘输入事件.md) - 说明键盘输入事件的处理方法
- [支持触控板输入事件](references/支持触控板输入事件.md) - 说明触控板输入事件的处理方法
- [支持表冠输入事件](references/支持表冠输入事件.md) - 说明表冠输入事件的处理方法
- [支持游戏手柄输入事件](references/支持游戏手柄输入事件.md) - 说明游戏手柄输入事件的处理方法
- [支持适老化](references/支持适老化.md) - 说明适老化支持的开发方法

### 窗口管理

- [窗口开发概述](references/窗口开发概述.md) - 概述窗口开发的功能和流程
- [窗口开发术语](references/窗口开发术语.md) - 解释窗口开发中的专业术语
- [窗口开发常见问题](references/窗口开发常见问题.md) - 汇总窗口开发的常见问题及解决方法
- [窗口旋转](references/窗口旋转.md) - 说明窗口旋转的处理方法
- [窗口元数据配置](references/窗口元数据配置.md) - 说明窗口元数据的配置方法
- [管理应用窗口（Stage模型）](references/管理应用窗口（Stage模型）.md) - 说明Stage模型下的应用窗口管理方法
- [管理应用窗口（FA模型）](references/管理应用窗口（FA模型）.md) - 说明FA模型下的应用窗口管理方法
- [开发应用沉浸式效果](references/开发应用沉浸式效果.md) - 说明应用沉浸式效果的开发方法
- [管理软键盘](references/管理软键盘.md) - 说明软键盘的管理方法

### 屏幕管理

- [屏幕管理简介](references/屏幕管理简介.md) - 介绍屏幕管理的基本概念
- [屏幕管理开发术语](references/屏幕管理开发术语.md) - 解释屏幕管理开发中的专业术语
- [屏幕开发常见问题](references/屏幕开发常见问题.md) - 汇总屏幕开发的常见问题及解决方法
- [使用Display实现屏幕属性查询及状态监听 (ArkTS)](references/使用Display实现屏幕属性查询及状态监听 (ArkTS).md) - 说明如何使用ArkTS Display接口实现屏幕属性查询及状态监听
- [使用OH_DisplayManager实现屏幕基础信息查询和状态监听 (C_C++)](references/使用OH_DisplayManager实现屏幕基础信息查询和状态监听 (C_C++).md) - 说明如何使用C/C++ OH_DisplayManager接口实现屏幕基础信息查询和状态监听

### 画中画

- [画中画开发概述](references/画中画开发概述.md) - 概述画中画开发的功能和流程
- [画中画常见问题](references/画中画常见问题.md) - 汇总画中画开发的常见问题及解决方法
- [使用XComponent实现画中画功能开发（ArkTS）](references/使用XComponent实现画中画功能开发（ArkTS）.md) - 说明如何使用ArkTS XComponent实现画中画功能
- [使用typeNode实现画中画功能开发（ArkTS）](references/使用typeNode实现画中画功能开发（ArkTS）.md) - 说明如何使用ArkTS typeNode实现画中画功能
- [使用NDK接口实现画中画功能开发（C_C++）](references/使用NDK接口实现画中画功能开发（C_C++）.md) - 说明如何使用C/C++ NDK接口实现画中画功能

### 智慧多窗

- [智慧多窗简介](references/智慧多窗简介.md) - 介绍智慧多窗的基本概念
- [应用声明支持智慧多窗](references/应用声明支持智慧多窗.md) - 说明应用如何声明支持智慧多窗
- [应用布局适配智慧多窗](references/应用布局适配智慧多窗.md) - 说明应用布局如何适配智慧多窗
- [顶部窗口控制条避让适配智慧多窗](references/顶部窗口控制条避让适配智慧多窗.md) - 说明如何进行顶部窗口控制条避让适配

### 应用主题与资源

- [设置应用内主题换肤](references/设置应用内主题换肤.md) - 说明应用内主题换肤的实现方法
- [应用深浅色适配](references/应用深浅色适配.md) - 说明应用深浅色适配的实现方法
- [资源限定与访问](references/资源限定与访问.md) - 说明资源限定与访问的方法

### 国际化与无障碍

- [UI国际化](references/UI国际化.md) - 说明UI国际化的开发方法
- [多语言支持](references/多语言支持.md) - 说明多语言支持的实现方法
- [无障碍开发指导](references/无障碍开发指导.md) - 指导无障碍功能的开发
- [通过自绘制接入无障碍](references/通过自绘制接入无障碍.md) - 说明如何通过自绘制方式接入无障碍

### 启动页

- [应用启动页简介](references/应用启动页简介.md) - 介绍应用启动页的基本概念
- [配置应用启动页](references/配置应用启动页.md) - 说明应用启动页的配置方法
- [启动页资源分类配置](references/启动页资源分类配置.md) - 说明启动页资源的分类配置方法

### 嵌入式组件

- [同应用进程嵌入式组件 (EmbeddedComponent)](references/同应用进程嵌入式组件 (EmbeddedComponent).md) - 说明同应用进程嵌入式组件EmbeddedComponent的用法
- [通过EmbeddedComponent拉起EmbeddedUIExtensionAbility](references/通过EmbeddedComponent拉起EmbeddedUIExtensionAbility.md) - 说明如何通过EmbeddedComponent拉起EmbeddedUIExtensionAbility
- [嵌入ArkTS组件](references/嵌入ArkTS组件.md) - 说明嵌入ArkTS组件的方法
- [接入ArkTS页面](references/接入ArkTS页面.md) - 说明接入ArkTS页面的方法

### 圆形屏幕组件

- [创建弧形轮播 (ArcSwiper)（圆形屏幕推荐使用）](references/创建弧形轮播 (ArcSwiper)（圆形屏幕推荐使用）.md) - 说明ArcSwiper弧形轮播的用法（圆形屏幕推荐使用）
- [弧形列表 (ArcList)（圆形屏幕推荐使用）](references/弧形列表 (ArcList)（圆形屏幕推荐使用）.md) - 说明ArcList弧形列表的用法（圆形屏幕推荐使用）
- [弧形按钮 (ArcButton)](references/弧形按钮 (ArcButton).md) - 说明ArcButton弧形按钮的用法

### 全局闪控球

- [全局闪控球开发指导](references/全局闪控球开发指导.md) - 指导全局闪控球的开发方法

### NDK开发

- [基于NDK构建UI概述](references/基于NDK构建UI概述.md) - 概述基于NDK构建UI的能力和流程
- [使用UI上下文接口操作界面（UIContext）](references/使用UI上下文接口操作界面（UIContext）.md) - 说明UIContext接口的操作界面方法
- [使用多线程NDK接口并行化构建UI页面](references/使用多线程NDK接口并行化构建UI页面.md) - 说明如何使用多线程NDK接口并行化构建UI页面
- [使用WindowManager管理多模输入事件（C_C++）](references/使用WindowManager管理多模输入事件（C_C++）.md) - 说明如何使用C/C++ WindowManager管理多模输入事件
- [在NDK中保证多实例场景功能正常](references/在NDK中保证多实例场景功能正常.md) - 说明如何在NDK中保证多实例场景功能正常

### 类Web开发范式

- [JS语法参考](references/JS语法参考.md) - 提供类Web开发范式的JS语法参考
- [HML语法参考](references/HML语法参考.md) - 提供类Web开发范式的HML语法参考
- [CSS语法参考](references/CSS语法参考.md) - 提供类Web开发范式的CSS语法参考
- [js标签配置](references/js标签配置.md) - 说明js标签的配置方法
- [app.js](references/app.js.md) - 说明app.js的配置方法
- [tabs开发指导](references/tabs开发指导.md) - 指导类Web开发范式中tabs组件的开发
- [swiper开发指导](references/swiper开发指导.md) - 指导类Web开发范式中swiper组件的开发
- [stepper开发指导](references/stepper开发指导.md) - 指导类Web开发范式中stepper组件的开发
- [list开发指导](references/list开发指导.md) - 指导类Web开发范式中list组件的开发
- [form开发指导](references/form开发指导.md) - 指导类Web开发范式中form组件的开发
- [dialog开发指导](references/dialog开发指导.md) - 指导类Web开发范式中dialog组件的开发
- [toolbar开发指导](references/toolbar开发指导.md) - 指导类Web开发范式中toolbar组件的开发
- [text开发指导](references/text开发指导.md) - 指导类Web开发范式中text组件的开发
- [switch开发指导](references/switch开发指导.md) - 指导类Web开发范式中switch组件的开发
- [slider开发指导](references/slider开发指导.md) - 指导类Web开发范式中slider组件的开发
- [search开发指导](references/search开发指导.md) - 指导类Web开发范式中search组件的开发
- [rating开发指导](references/rating开发指导.md) - 指导类Web开发范式中rating组件的开发
- [qrcode开发指导](references/qrcode开发指导.md) - 指导类Web开发范式中qrcode组件的开发
- [picker开发指导](references/picker开发指导.md) - 指导类Web开发范式中picker组件的开发
- [menu开发指导](references/menu开发指导.md) - 指导类Web开发范式中menu组件的开发
- [marquee开发指导](references/marquee开发指导.md) - 指导类Web开发范式中marquee组件的开发
- [input开发指导](references/input开发指导.md) - 指导类Web开发范式中input组件的开发
- [image开发指导](references/image开发指导.md) - 指导类Web开发范式中image组件的开发
- [image-animator开发指导](references/image-animator开发指导.md) - 指导类Web开发范式中image-animator组件的开发
- [chart开发指导](references/chart开发指导.md) - 指导类Web开发范式中chart组件的开发
- [button开发指导](references/button开发指导.md) - 指导类Web开发范式中button组件的开发
- [transform样式动画](references/transform样式动画.md) - 说明类Web开发范式中transform样式动画的用法
- [svg动画](references/svg动画.md) - 说明类Web开发范式中SVG动画的用法
- [background-position样式动画](references/background-position样式动画.md) - 说明类Web开发范式中background-position样式动画的用法

### 调试与性能优化

- [UI调优](references/UI调优.md) - 提供UI性能调优的指导
- [UI高性能开发](references/UI高性能开发.md) - 指导如何进行高性能UI开发
- [UI预览](references/UI预览.md) - 说明UI预览功能的使用方法
- [UI显示异常调试](references/UI显示异常调试.md) - 指导UI显示异常的调试方法
- [UI上下文异常调试](references/UI上下文异常调试.md) - 指导UI上下文异常的调试方法
- [UI并行化常见问题](references/UI并行化常见问题.md) - 汇总UI并行化的常见问题及解决方法
- [UI稳定性故障分析概述](references/UI稳定性故障分析概述.md) - 概述UI稳定性故障的分析方法
- [UI相关应用崩溃常见问题](references/UI相关应用崩溃常见问题.md) - 汇总UI相关应用崩溃的常见问题及解决方法
- [UI相关应用无响应常见问题](references/UI相关应用无响应常见问题.md) - 汇总UI相关应用无响应的常见问题及解决方法
