---
title: "TxTools 12 月更新与安装指南"
date: 2026-12-14
summary: "v3.0.11 的离线安装、CAD 导入和镜头预演，以及主分支新增的模型拖放、围栏编辑和截面导出改进。"
---

## 选择安装包

截至 2026 年 12 月 14 日，最新正式版是 [v3.0.11](https://github.com/ShuiYinMaster/PDPS_TxTools/releases/tag/v3.0.11)。下载 TxToolsInstaller.zip，完整解压并保留 offline 目录。关闭目标应用后运行安装器，按[安装指南](/guides/getting-started/)部署。已安装的用户也可用安装器中的“检查更新”。

插件库按模块组织，一个模块可能提供多条命令。正式版按产品注册命令和功能区，Process Simulate 提供 30 条命令，Process Designer 提供仿真助手以及零件、资源、焊点导入。

## 按工程选择导入工具

| 工作环境 | 任务 | 操作入口 |
|---|---|---|
| PS 离线工程 | 保留装配层级并归类零件 | [零件导入](/plugins/catiaparttree/) |
| PS 离线工程 | 批量分配设备原型和 COJT 目录 | [资源导入](/plugins/resourceimporter/) |
| PS 离线工程 | 从 CATIA 或点表取点，检查重复项并创建焊接操作 | [焊点导入](/plugins/weldpointimporter/) |
| Process Designer on eMServer | 核对目标库，导入零件、资源或制造焊点 | [工程入库与结果核对](/plugins/processdesigner/) |

## 正式版中的建模与评审工具

- [连杆运动学](/plugins/linkagekinematics/)支持保存和导入草图。先绑定零位与几何，再预览关节运动和从动关系。
- [围栏生成](/plugins/autofance/)支持 DXF 基线和原位编辑。[线槽与水管](/plugins/linetosolid/)可以共用路径，之后分别载入修改。
- [仿真录像](/plugins/autorecorder/)使用 PS 原生控件拾取对象和坐标。编排镜头时间轴后，可先整段预演，再批量录制。
- [焊点标注截图](/plugins/weldannotator/)可选用制造焊点名称，标注前后缀可同时填写，样式可保存复用。

## 主分支在 v3.0.11 之后的变化

以下操作需要包含相应改动的构建。使用正式版时，请以对应发行说明为准。

- [资源导入](/plugins/resourceimporter/)支持把模型直接拖入 PS 主窗口。模型与 .psz 工程包一起拖入时，整批由 PS 处理。
- [围栏编辑](/plugins/autofance/)可合并网片、在网片中插入立柱，并查看门的行程限制。
- [截面导出](/plugins/footingplanexport/)自动写入中间 JT 文件，最终 DXF 仍由用户选择保存位置。转换失败时可检查缓存中的日志。

[主项目更新记录](https://github.com/ShuiYinMaster/PDPS_TxTools/blob/main/CHANGELOG.md) · [浏览全部插件](/plugins/)
