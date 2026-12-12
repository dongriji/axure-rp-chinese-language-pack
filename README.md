# Axure RP 10 & 11 中文语言包（简体中文 / 繁體中文・正體中文）

适用于 **Axure RP 10** 与 **Axure RP 11** 全部正式版及测试版的简体中文、繁體中文（正體中文）语言包，Windows 与 macOS 通用。

当前版本 **v1.2** · 更新日期 2026-09-28 · 作者：东日

> 繁體中文（正體中文）說明請見 [README.zh-TW.md](README.zh-TW.md)

---

## 简介

这套语言包把 Axure RP 10 / 11 的界面、菜单、提示弹窗、报错文案、入门指南、元件库名称等词条完整汉化，覆盖到日常建模会用到的绝大部分位置。

- **简体中文版**：最早发布在 [Axure 中文网](https://www.axure.com.cn/88390)，几年来断断续续更新，是这套语言包的主线版本。
- **繁體中文版（正體中文）**：2026 年首次发布。台湾、香港习惯称「正體中文」，与「繁體中文」指同一套字形，本仓库两个说法并用。繁中用语与简中差异不小，早年一直没做，是因为对繁中用語習慣不熟、手边也没有顺手的工具。这两年 AI 进步很快，繁體版终于变得可行——用「AI 转换 + AI 校对 + 人工校对测试」的方式完成，并非简单的简繁转换。

两个版本都基于 **v1.2** 简体源文件制作，并参照 Axure 中文网此前的方法**修复了 macOS 兼容性问题**，理论上 Windows / macOS 都能正常使用。

> **名称说明**：本仓库中的「繁體中文」「正體中文」「繁体中文」指的是同一份文件——`zh-TW/lang/default`。港台地区多称「正體中文」，大陆多称「繁體中文」，两者只是称呼习惯不同。

## 当前版本 v1.2 更新内容

1. 完善部分报错提示的汉化；
2. 完善更新安装失败提示文案汉化；
3. 修正部分登录提示文案的翻译错误；
4. 完善 Axure Whiteboards 相关功能汉化；
5. 优化入门指南相关翻译；
6. 完善打开高版本文件时弹出的错误提示弹窗的汉化；
7. 修正部分图标翻译错误；
8. 修正一些其他翻译错误；
9. 完善激活码使用界面的汉化；
10. 完善变量事件的汉化；
11. 修正一些图标名称的汉化；
12. 修正部分窗格菜单的汉化；
13. Raise Event 译文修改为「引发事件」；
14. 完善团队项目相关界面及提示的汉化；
15. 完善新版本增加的 MCP 支持相关功能的汉化；
16. 修正 Account 的错误翻译；
17. 依照 AI 建议修正和优化大量翻译。

**v1.2 的重点是 macOS 兼容性修复：同一个语言包同时适用于 Axure RP 10 和 11，Windows 与 macOS 都不用再分版本。**

## 下载

| 版本 | 直接下载 | 内容 |
|---|---|---|
| 简体中文 | [dist/【V1.2】Axure RP 10&11简体中文语言包.zip](dist/【V1.2】Axure%20RP%2010%2611简体中文语言包.zip) | `lang/default` + 使用说明 |
| 繁體中文（正體中文） | [dist/【V1.2】Axure RP 10&11繁體中文語言包.zip](dist/【V1.2】Axure%20RP%2010%2611繁體中文語言包.zip) | `lang/default` + 使用說明 |

也可以只取仓库里的原始文件：简体 [`zh-CN/lang/default`](zh-CN/lang/default)、繁體 [`zh-TW/lang/default`](zh-TW/lang/default)。

不想翻文件列表的话，直接去 [Releases](https://github.com/dongriji/axure-rp-chinese-language-pack/releases/latest) 下载打包好的 zip 更快。

百度网盘备用地址（后续更新会同步到这里，链接不变）：

- 链接：https://pan.baidu.com/s/1O13BajYsWm6ovUfnV2E2yA?pwd=ax11
- 提取码：`ax11`（后两位是数字十一，链接自带提取码，一般不用再输入）

## 安装方法

### Windows

把整个 `lang` 文件夹复制到 Axure 安装目录下即可，一般是：

```
C:\Program Files (x86)\Axure\Axure RP 10
C:\Program Files (x86)\Axure\Axure RP 11
```

复制完成后，`lang` 文件夹应与 `AxureRP.exe` 位于同一层。

### macOS

1. **先正常启动一次 Axure**（务必，否则 `Contents/MacOs` 目录可能还没生成）；
2. 打开「访达 → 前往 → 应用程序」，找到 `Axure RP 10` / `Axure RP 11`；
3. 右键（或按住 Control 点按）→「显示包内容」；
4. 进入 `Contents/MacOs`，把 `lang` 文件夹复制进去；
5. 重新启动 Axure。

### 视频教程

- 中文化教程：https://www.bilibili.com/video/BV18osbe9Eew
- Windows（旧版）：https://www.bilibili.com/video/BV1nV411j7RZ
- macOS（旧版）：https://www.bilibili.com/video/BV1XS4y1S7yc

安装成功后可打开 Axure 欢迎界面确认版本号，欢迎界面里会显示「汉化作者：东日 / 语言包版本：v1.2」。

## 关于 macOS 兼容性

早期版本的语言包在部分 macOS 系统上会导致 Axure 报错或异常退出，原因是少数词条与系统自身的资源名称冲突。v1.2 已按 Axure 中文网的方案做了针对性处理（见下方「已知限制」），简体与繁體两个版本均已包含该修复。

若在 macOS 上仍遇到异常，可以先确认版本是否为 v1.2，并反馈具体词条或截图。

## 已知限制：以下词条不可汉化

汉化这些词条会导致功能异常，语言包内已刻意保留英文：

| 词条 | 汉化后果 |
|---|---|
| `Team edition` / `Pro edition` / `Enterprise edition` | 无法上传原型至 Axure Cloud，提示网络连接异常 |
| `Libraries` | 直接译为「元件库」会导致 Mac 版异常，故译为「元件库~」 |
| `Components` | 有反馈称汉化后 Mac 版异常（仅一例，待确认） |
| `Default` / `Flow` / `Icons` / `Sample form patterns` / `Sample UI patterns` | 部分版本会多出一个默认元件库 |

## 授权与转载

语言包可自由用于个人与商业项目，欢迎转载、二次分发，**请保留作者署名与出处**（东日 / [Axure 中文网](https://www.axure.com.cn/)）。如果你在自己的产品、教程或课程里用到它，提一句来源就好。

Axure RP 本身的界面文案版权归 Axure Software Solutions 所有，本仓库仅提供语言映射文件，不包含 Axure 软件本体的任何代码或资源。

## 相关链接

- Axure 中文网：https://www.axure.com.cn/
- 简体版发布页：https://www.axure.com.cn/88390
- 繁體版发布说明（B 站）：https://www.bilibili.com/opus/1258516342248570886
- 百度网盘（长期更新）：https://pan.baidu.com/s/1O13BajYsWm6ovUfnV2E2yA?pwd=ax11

## 写在最后

AI 时代，手搓原型的人越来越少，Axure 大概也快被淘汰了。这套语言包前后做了好几年，谈不上什么正经项目，只是希望它还能对某些人有用——哪怕只是让你少看一眼英文菜单。

有问题、有错译，欢迎提 Issue。
