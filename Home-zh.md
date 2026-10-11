# NativePluginKit

[![License](https://flat.badgen.net/github/license/GoWelkinDev/NativePluginKit)](https://github.com/GoWelkinDev/NativePluginKit/blob/master/LICENSE)

为 *Unknown: Site-0* 提供的官方客户端插件系统 (兼容 **NativeAOT** )

**English documentation:** [Home](Home)

---

## 概述

NativePluginKit 提供轻量级的插件基础设施，允许第三方开发者在运行时扩展游戏客户端。插件以 **.NET NativeAOT** 编译为原生动态库，由宿主动态加载。

整个系统由三个角色协作：

- **宿主（Host）** —— 游戏客户端构建 `HostApiTable` 并通过 `PluginLoader` 传递给插件
- **契约（Contract）** —— `NativePluginKit` 定义 `HostApiTable`、`HostApiBridgeBuilder`、`Plugin` 基类、事件结构，以及由源生成器产出的 `Features.*` API 类
- **插件（Plugin）** —— 第三方库继承 `Plugin`, 实现生命周期方法，通过强类型功能模块调用宿主 API

## 目录

| 页面 | 说明 |
| --- | --- |
| [插件开发教程](Plugin-Development-Tutorial-zh) | 编写第一个插件 |

## 许可证

见 [LICENSE](https://github.com/GoWelkinDev/NativePluginKit/blob/master/LICENSE)