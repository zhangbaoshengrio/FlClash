<div>

[**English**](README.md)

</div>

## FlClash（Fork 版本）

> **本项目是 [chen08209/FlClash](https://github.com/chen08209/FlClash) 的个人 Fork（基于 v0.8.92 版本），使用 [Claude](https://claude.ai)（Anthropic AI）辅助修改代码。**

### 本 Fork 新增功能

- **托盘菜单显示当前选中节点** — 系统托盘菜单中，每个代理组名称旁边会显示当前选中的节点（格式：`组名  ›  节点名`），无需打开 App 即可一眼看到当前使用的代理。

---

[![License](https://img.shields.io/github/license/chen08209/FlClash?style=flat-square)](LICENSE)

基于 ClashMeta 的多平台代理客户端，简单易用，开源无广告。

on Desktop:
<p style="text-align: center;">
    <img alt="desktop" src="snapshots/desktop.gif">
</p>

on Mobile:
<p style="text-align: center;">
    <img alt="mobile" src="snapshots/mobile.gif">
</p>

## 功能特性

✈️ 多平台：Android, Windows, macOS and Linux

💻 自适应多个屏幕尺寸，多种颜色主题可供选择

💡 基于 Material You 设计，类 [Surfboard](https://github.com/getsurfboard/surfboard) 用户界面

☁️ 支持通过 WebDAV 同步数据

✨ 支持一键导入订阅，深色模式

## 下载

<a href="https://github.com/zhangbaoshengrio/FlClash/releases"><img alt="Get it on GitHub" src="snapshots/get-it-on-github.svg" width="200px"/></a>

## 使用

### Linux

⚠️ 使用前请确保安装以下依赖

   ```bash
    sudo apt-get install libayatana-appindicator3-dev
    sudo apt-get install libkeybinder-3.0-dev
   ```

### Android

支持下列操作

   ```bash
    com.follow.clash.action.START

    com.follow.clash.action.STOP

    com.follow.clash.action.TOGGLE
   ```

## 构建

1. 更新 submodules
   ```bash
   git submodule update --init --recursive
   ```

2. 安装 `Flutter` 以及 `Golang` 环境

3. 构建应用

    - android

        1. 安装 `Android SDK`，`Android NDK`

        2. 设置 `ANDROID_NDK` 环境变量

        3. 运行构建脚本

           ```bash
           dart .\setup.dart android
           ```

    - windows

        1. 你需要一个 Windows 客户端

        2. 安装 `Gcc`，`Inno Setup`

        3. 运行构建脚本

           ```bash
           dart .\setup.dart windows --arch <arm64 | amd64>
           ```

    - linux

        1. 你需要一个 Linux 客户端

        2. 运行构建脚本

           ```bash
           dart .\setup.dart linux --arch <arm64 | amd64>
           ```

    - macOS

        1. 你需要一个 macOS 客户端

        2. 运行构建脚本

           ```bash
           dart .\setup.dart macos --arch <arm64 | amd64>
           ```

## 致谢

- 原项目：[chen08209/FlClash](https://github.com/chen08209/FlClash)
- 代码修改由 [Claude](https://claude.ai)（Anthropic）辅助完成
