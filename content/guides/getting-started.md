---
title: "快速开始与安装注册"
date: 2026-12-14
summary: "下载离线安装包，或从源码构建并手动注册命令。"
---

Windows 上的 Process Simulate 2402 使用 .NET Framework 4.8 和 x64 插件。使用 eMServer 的工程请查看 [Process Designer 2402 导入指南](/plugins/processdesigner/)。仿真助手、连杆运动学和机器人竞技场的界面需要 WebView2 Runtime。

## 离线安装包

1. 从 [GitHub Releases](https://github.com/ShuiYinMaster/PDPS_TxTools/releases/latest) 下载 `TxToolsInstaller.zip`。发行页同时提供 SHA-256 校验文件。
2. 完整解压并保留 `TxToolsInstaller.exe` 同目录下的 `offline` 文件夹。
3. 关闭目标 Tecnomatix 应用，运行 `TxToolsInstaller.exe`，选择安装目录并执行部署。

各发行版包含的命令与修复见对应发行说明。Process Designer 的 eMServer 环境和手动注册步骤见 [导入插件说明](/plugins/processdesigner/#注册)。

安装后，打开工程跟着[第一次练习选焊点](/plugins/selectbutton/)，或[查看其他插件的使用步骤](/help/)。

## 源码构建与手动注册


1. 克隆仓库，打开解决方案或主项目，并还原 `packages.config` 中的 NuGet 依赖。

   ```powershell
   git clone https://github.com/ShuiYinMaster/PDPS_TxTools.git
   cd PDPS_TxTools
   ```

2. 将 `ProcessSimulateDllDir` 配置为本机 PS 的 `eMPower` SDK 目录，检查 CATIA COM 引用及 JT 解码器依赖。
3. 使用 `Release / AnyCPU` 构建。**AnyCPU 是配置名称，主插件实际目标为 x64。** 默认输出到仓库外的 `TxTools.Local/build/bin/TxTools/<Configuration>/`。

   在 VS Developer PowerShell 中运行下面的命令。构建脚本需要 `rtk`，请将 `$psSdk` 改为本机 SDK 路径。

   ```powershell
   $psSdk = 'G:\Program Files\Tecnomatix_2402\eMPower'
   rtk proxy powershell -NoProfile -ExecutionPolicy Bypass -File tools/Build.ps1 -Configuration Release -SdkDirectory $psSdk
   ```

4. 将主 DLL、依赖及资源部署到 `<Tecnomatix 安装目录>\eMPower\DotNetCommands\TxTools\`。保留构建生成的相对目录结构。
5. 运行 `eMPower\CommandReg.exe`，Assembly 选择 `TxTools.dll`，勾选需要的 `TxButtonCommand` 类和 **Process Simulate** 产品，选择或创建注册 XML，然后点击 **Register**。
6. 启动或重启 PS，通过 **Customize** 把已注册命令加入工具栏。

卸载命令时，在 CommandReg 中选择同一注册 XML，点击 **Unregister**。构建参数和独立测试入口见 [构建与目录布局](https://github.com/ShuiYinMaster/PDPS_TxTools/blob/main/docs/build.md)。

## 第一次使用

1. 在 PS 中打开目标工程，选择当前任务所需对象。
2. 打开已注册的插件，阅读对应[插件文档](/plugins/)中的前置条件和参数说明。
3. 从小范围对象开始执行，检查日志、失败明细和输出。
4. 核对结果后保存工程；撤销与恢复方式见[专门说明](/guides/undo-safety/)。

## 常见问题

| 现象 | 优先检查 |
|---|---|
| 工具栏没有命令 | DLL 目录、CommandReg 的产品 / 类 / XML，注册后重启 PS |
| 构建缺少 SDK 或 COM | 本机 ProcessSimulateDllDir、CATIA 类型库与 JT 解码器 |
| TxAgent 界面不可用 | WebView2 运行时和完整资源目录 |
| 路径规划跳过操作 | 是否已准备干涉集、操作是否绑定机器人 |
