---
name: media-library-kit
description: 媒体文件管理服务，提供相册和图片视频管理能力，支持Picker选择组件、安全保存控件、动态照片以及端云一体化访问和精细化权限管控。
---

## 功能说明

Media Library Kit（媒体文件管理服务）提供了管理相册和媒体文件的能力，包括图片和视频，帮助应用快速构建图片和视频的展示与播放功能。该Kit采用对象化API设计，支持端云一体化访问管理，提供安全精准的权限管控。

面向所有应用，Media Library Kit开放了Picker选择（系统图库选择器让用户选择媒体资源）、安全控件保存（通过SaveButton安全控件保存图片视频到图库）、动态照片管理（保存、获取、读取动态照片）、PhotoPicker/AlbumPicker/RecentPhoto组件（在应用中嵌入相册选择UI组件）、PhotoPicker推荐图片、PickerController编辑替换原图等能力。面向受限应用，还开放了媒体资源查询（获取指定媒体资源、缩略图、重命名）、用户相册管理（查询、重命名、添加/删除媒体资源）、系统相册访问（收藏夹、视频相册）、变更通知监听、MediaAssetManager C/C++接口等高级能力。框架层提供智能格式转化，统一完成不同格式之间的转换。

在开发范式上，Media Library Kit提供ArkTS和C/C++两种接口。C/C++接口通过MediaAssetManager请求媒体资源到目标沙箱路径。所有媒体资源操作需遵循标准路径表示方式和操作流程，确保数据安全和一致性。

## 使用场景

当您的应用需要访问、管理或展示用户设备上的图片、视频、动态照片等媒体资源时，应使用Media Library Kit。典型场景包括：通过系统图库Picker让用户选择图片或视频、在应用中嵌入相册浏览组件、将图片或视频保存到系统图库、播放动态照片、管理用户相册等。

当您需要开发相册应用、图片编辑器、短视频应用、文件管理器等需要操作媒体文件的场景，或者需要使用MovingPhotoView组件播放动态照片、使用RecentPhoto组件获取最近一张图片时，也应使用Media Library Kit。

## 典型场景

- 如何使用系统图库Picker让用户选择图片或视频资源？
- 如何在应用中嵌入PhotoPicker组件实现图片/视频浏览和选择？
- 如何使用AlbumPicker组件展示相册列表供用户选择？
- 如何使用RecentPhoto组件快速获取最近一张图片或视频？
- 如何将图片或视频保存到系统图库（通过安全控件或授权弹窗）？
- 如何使用PickerController将编辑后的图片替换原图并保存？
- 如何访问和管理动态照片资源（保存、获取、读取、播放）？
- 如何查询和获取指定的媒体资源、缩略图，或对媒体资源进行重命名？
- 如何管理用户相册（查询、重命名、添加和删除媒体资源）？
- 如何使用MediaAssetManager C/C++接口请求媒体资源到沙箱路径？
- 如何监听媒体资源的变更通知？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介

- [Media Library Kit 简介](references/Media Library Kit 简介.md) - Media Library Kit的能力范围、框架原理与亮点特征

### 开发准备

- [开发准备](references/开发准备.md) - 获取相册管理模块实例和申请相关权限的步骤
- [如何正确管理媒体资源](references/如何正确管理媒体资源.md) - 媒体资源路径表示方法和标准操作流程指南

### 媒体资源管理

- [媒体资源使用指导](references/媒体资源使用指导.md) - 获取指定媒体资源、缩略图、重命名等操作的详细指导
- [使用MediaAssetManager请求媒体资源(C/C++)](references/使用MediaAssetManager请求媒体资源(C_C++).md) - 使用C/C++接口请求媒体资源到目标沙箱路径的开发方法

### 相册管理

- [用户相册资源使用指导](references/用户相册资源使用指导.md) - 用户相册的查询、重命名、添加和删除媒体资源的操作方法
- [系统相册资源使用指导](references/系统相册资源使用指导.md) - 收藏夹和视频相册等系统相册的操作指导
- [媒体资源变更通知相关指导](references/媒体资源变更通知相关指导.md) - 注册和取消监听指定媒体资源变更的开发方法

### Picker与组件

- [使用Picker选择媒体库资源](references/使用Picker选择媒体库资源.md) - 通过系统图库Picker让用户选择媒体资源的开发方法
- [使用PhotoPicker组件访问图片/视频](references/使用PhotoPicker组件访问图片_视频.md) - 在应用中嵌入PhotoPicker组件访问图片和视频的开发方法
- [使用AlbumPicker组件访问相册列表](references/使用AlbumPicker组件访问相册列表.md) - 在应用中嵌入AlbumPicker组件访问相册列表的开发方法
- [使用RecentPhoto组件获取最近一张图片](references/使用RecentPhoto组件获取最近一张图片.md) - 使用RecentPhoto组件获取最近一张图片或视频的开发方法
- [使用PhotoPicker推荐图片](references/使用PhotoPicker推荐图片.md) - 配置PhotoPicker推荐参数实现智能图片推荐的开发方法

### 资源保存与编辑

- [保存媒体库资源](references/保存媒体库资源.md) - 通过安全控件或授权弹窗保存图片和视频到图库的开发方法
- [使用PickerController将编辑后的图片替换原图](references/使用PickerController将编辑后的图片替换原图.md) - 将编辑后的图片替换原图并保存到图库的开发方法

### 动态照片

- [访问和管理动态照片资源](references/访问和管理动态照片资源.md) - 动态照片的保存、获取、读取等操作的开发方法
- [使用MovingPhotoView播放动态照片](references/使用MovingPhotoView播放动态照片.md) - 使用MovingPhotoView组件播放动态照片的开发方法

### 其他

- [设备升级继承媒体文件访问权限](references/设备升级继承媒体文件访问权限.md) - 设备升级后继承媒体文件访问权限的方法说明
