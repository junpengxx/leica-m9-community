<p align="center">🇨🇳 中文 | <a href="../en/01-firmware/README.md">🇬🇧 English</a> | <a href="../es/01-firmware/README.md">🇪🇸 Español</a></p>

# 01 · 固件下载

[返回首页](../README.md) ｜ 关键词：固件下载、1.216、1.210、1.202、升级、upd

## 先看这里

- 最新版是 **1.216**（2017-11-29），M9 / M9-P / M-E 都能用。
- 升级步骤看：[固件升级步骤](../04-新手指南/固件升级步骤.md)，照着做就行。
- 2026-12-11 实测：徕卡官网下载区**还能下到 1.202、1.210、1.216**
  三个版本的固件文件（.upd，约 8.8–8.97 MB）：
  [徕卡官网下载区（M9 & M9-P）](https://leica-camera.com/en-US/downloads?download_area_category=1161&download_area_subcategory=1115&field_media_document_topic=1074&page=4)
  官网还能下的时候，优先下官网的。

> **固件文件已收录进本仓库**（Releases 下载区，2026-12-11 从徕卡官网取得原文件存档）：
> [1.216](https://github.com/junpengxx/leica-m9-community/releases/download/firmware/m9-1_216.upd) · [1.210](https://github.com/junpengxx/leica-m9-community/releases/download/firmware/m9-1_210.upd) · [1.202](https://github.com/junpengxx/leica-m9-community/releases/download/firmware/m9-1_202.upd)。
> 固件版权归徕卡所有，本仓仅作社区存档；如权利方要求下架将配合移除。
> 下载后请核对下表 SHA-256。

## 版本全表

| 版本 | 日期 | 改了什么（一句话） | 文件 |
|---|---|---|---|
| 1.002 | 2009-09-09 | 初始版本 | 无 |
| 1.116 | 2010-03-15 | 放大/格式化变快，SD 卡兼容，广角偏色与暗角修正，修多个小毛病 | 无 |
| 1.138 | 2010-08-06 | SDHC 兼容改善，自动白平衡改善，用户预设保存改善，自动关机 bug 修复 | 无 |
| 1.162 | 2011-06-15 | 广角镜头色彩均匀性，系统稳定性 | 无 |
| 1.174 | 2011-11-08 | 修某些新存储卡的兼容问题（当时部分闪迪 UHS-I 卡仍不推荐） | 无 |
| 1.176 | 2011-12-06 | 当时在售的闪迪卡均已做兼容测试（不保证此后同名新卡） | 无 |
| 1.196 | 2012-07-23 | SD 卡兼容再改进，支持 APO-Summicron-M 50 f/2 ASPH 识别，电源管理 | 无 |
| 1.202 | 2014-11-15 | 支持 Summarit-M 35/50/75/90 f/2.4 镜头识别 | [m9-1_202.upd](https://github.com/junpengxx/leica-m9-community/releases/download/firmware/m9-1_202.upd) 9,228,516 字节<br>SHA-256 `7f7bc56cc8444da507823b101afd682d40a8f612a049f99f5657900b7ebb2628` |
| 1.210 | 2016-11 | 支持 Summaron-M 28 f/5.6 镜头识别 | [m9-1_210.upd](https://github.com/junpengxx/leica-m9-community/releases/download/firmware/m9-1_210.upd) 9,377,664 字节<br>SHA-256 `4eb7b87f6820a2539facad40327744355687bd5a77936acfb3d7773336d98535` |
| **1.216** | **2017-11-29** | **支持 Thambar-M 90 f/2.2、Noctilux-M 75 f/1.25 ASPH 镜头识别（最新版）** | [m9-1_216.upd](https://github.com/junpengxx/leica-m9-community/releases/download/firmware/m9-1_216.upd) 9,407,124 字节<br>SHA-256 `c3d30d7124abe6a3674cf2095719c178454b8773b1454cb70cf54ae468024da4` |

## 容易搞混的两件事

1. 论坛里提到的 **1.204**，有多例报告称是换 CCD 传感器后
   售后装上的版本，未见公开发布下载；相关说法未经官方证实（待核）。
2. 固件版本高低**不能**证明传感器换没换过。要判断脱膜，
   看 [CCD 脱膜自查](../05-故障自查/CCD脱膜自查.md)。

## 出处

- 徕卡官网下载区与 1.202 / 1.210 / 1.216 官方更新说明（2026-12-11 核对）。
- 1.002–1.196 的日期与说明来自 Leica Wiki（L-Camera-Forum）。
- 1.202 发布日期：Red Dot Forum 与 Leica Rumors 均于 2014-11-15 报道。
