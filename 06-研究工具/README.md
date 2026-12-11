<p align="center">🇨🇳 中文 | <a href="../en/06-research/README.md">🇬🇧 English</a> | <a href="../es/06-investigacion/README.md">🇪🇸 Español</a></p>

# 06 · 研究项目收录

[返回首页](../README.md) ｜ 关键词：研究、逆向、固件结构、色彩科学、LUT、DCP、开源项目

社区对 M9 的好研究收录在这里：固件逆向、色彩还原、风格 LUT。
都是链接到作者原项目，去原仓库点 Star 支持作者。

## 固件与机身内部研究

| 项目 | 作者 | 做什么 |
|---|---|---|
| <a id="leica-m9-firmware"></a>[leica-m9-firmware](https://github.com/jacobjuul/leica-m9-firmware) | @jacobjuul | ⭐ 目前最完整的 M9 固件拆解：PWAD 容器、1021 字节 XOR 表、CRC-32、20 组色彩矩阵与色调曲线、58 支镜头识别表、双处理器维修控制台；附解包/校验/替换工具与参考显影实现（MIT） |
| <a id="leica-bedrock"></a>[leica-bedrock](https://github.com/DujDDx/leica-bedrock) | @DujDDx | ⭐ M9 模拟器：在电脑上运行原厂 1.216 主处理器固件（BF547），带屏幕/按键/虚拟 SD 卡/USB，供维修与保存研究，目标是重建 CCD 坏点重映射等维修知识；不含徕卡固件，需用户自备 1.216 文件（SHA-256 与本仓存档一致）；非商业许可 PolyForm Noncommercial 1.0.0（patches 为 GPL-3.0+）；2026-12-10 创建，中英双语 README。⚠️ 警告：实验用的 `M9DbgCmd.ini` 绝不能插进真机 |
| <a id="leicahacks"></a>[LeicaHacks](https://github.com/alexhude/LeicaHacks) | @alexhude | 早期 M 固件逆向工具集：`pwadsplit` 解包 M8/M9 固件包，`xortool` 处理 M9 固件 XOR 加密 |
| <a id="leica-m9-research-public"></a>[leica-m9-research-public](https://github.com/saramhs5-art/leica-m9-research-public) | @saramhs5-art | M9/M9-P 1.216 机身内部研究笔记：USB/PTP、维修初始化、存储与 FIS/NOR、常驻接口；只发研究结论与离线工具，不含固件与反汇编 |

## 色彩研究与还原

| 项目 | 作者 | 做什么 |
|---|---|---|
| <a id="offline-m9"></a>[OffLineM9](https://github.com/benbaobaoshigemi/OffLineM9) | @benbaobaoshigemi | 逆向小米 17 Ultra「徕卡一瞬 · M9」的离线 RAW 渲染复刻，含 M9 风格分析与节点核对表 |
| <a id="anycam"></a>[AnyCam](https://github.com/benbaobaoshigemi/AnyCam) | @benbaobaoshigemi | 虚拟传感器色彩移植：把 M9 CCD 色彩与黑白、富士胶片模拟等管线移植到任意 RAW（GPL-3.0） |
| <a id="leica-m9-style-lut"></a>[leica-m9-style-lut](https://github.com/LaowuENT/leica-m9-style-lut) | @LaowuENT | 从 M9 固件（1.210/1.216）提取的风格 LUT：Capture One ICC、通用 .cube、Lightroom XMP，黑白/老照片/彩色 |
| <a id="leica-m-darkroom"></a>[leica-m-darkroom](https://github.com/marvinsir/leica-m-darkroom) | @marvinsir | Android 离线暗房 App：M9 CCD 色彩模型在手机本地显影 RAW，含胶片负片显影与 LUT |
| <a id="m9-simulation"></a>[m9-simulation](https://github.com/Starship111-dyx/m9-simulation) | @Starship111-dyx | M9 色彩科学模拟：STD 33 点 .cube LUT（Rec.709）与网页演示 |

## 姊妹机型 M8（方法可借鉴）

| 项目 | 作者 | 做什么 |
|---|---|---|
| <a id="leicam8-mod"></a>[LeicaM8-mod](https://github.com/lukebaze/LeicaM8-mod) | @lukebaze | 给 M8 JPG 管线做 Kodachrome 64 / Portra 160 胶片外观（柯达数据表建模），可与 14-bit DNG 补丁合并刷入 |
| <a id="leica-m8-firmware"></a>[leica-m8-firmware](https://github.com/gasdevmco/leica-m8-firmware) | @gasdevmco | M8 社区固件补丁：14-bit DNG、用户预设、拨轮 EV/ISO 等；不附带徕卡固件、用户自备原厂文件打补丁的模式值得 M9 借鉴 |
| <a id="m8-firmware-refresh"></a>[m8-firmware-refresh](https://github.com/WarsawYing/m8-firmware-refresh) | @WarsawYing | M8 2.014 整合补丁：方向键 ISO/白平衡偏移、A/B 双 JPG 外观切换、14-bit DNG，整合 gasdevmco 与 lukebaze 的工作（中英双语文档） |
| <a id="m8raw2dng2"></a>[m8raw2dng2](https://github.com/botrx555/m8raw2dng2) | @botrx555 | 净室重写的 Python 工具：把 M8 诊断模式 RAW 转储转成 DNG |
| <a id="m8raw2dng"></a>[m8raw2dng](https://github.com/BlackCursive/m8raw2dng) | @BlackCursive | M8 RAW 转 DNG 工具（早期实现） |

## 相关但不是 M9（防混淆）

- <a id="open-camera-firmware"></a>[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)（@iampaulc）：
  徕卡支持是 D-Lux / V-Lux 类 Venus 引擎机器，与 M9 无关。
- libgphoto2：M9 在 USB/PTP 控制支持列表内（传文件/遥控，不刷机）。

## 收录标准

与 M9 直接相关、有公开成果（代码、文档或数据）、作者可署名。
想推荐项目：开 issue 给链接和一句话理由，见 [投稿与纠错](../CONTRIBUTING.md)。
