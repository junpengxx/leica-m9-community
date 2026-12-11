<p align="center">🇨🇳 中文 | <a href="../en/03-repair-tools/README.md">🇬🇧 English</a> | <a href="../es/03-herramientas-reparacion/README.md">🇪🇸 Español</a></p>

# 03 · 修复工具（亮点 / 坏点 / 坏线）

[返回首页](../README.md) ｜ 关键词：亮点修复、坏点、坏线、热像素、红点、竖线、屏蔽

照片里有固定位置的亮点、红点或竖线，多半是 CCD 坏点/坏线。
这里收录社区作者做的小工具，帮你处理这类问题。

## 先分清两类工具

| 类型 | 做什么 | 风险 |
|---|---|---|
| 后期修复工具 | 在电脑上处理已拍的 DNG/JPEG，把坏点/坏线修掉 | 低：不碰相机，先备份原图 |
| 机内屏蔽工具 | 把坏点坐标写进相机/固件，以后拍的照片自动避开 | 高：动相机内部数据，操作前看清说明与回滚方法 |

不确定自己是哪种问题：先看 [CCD 脱膜自查](../05-故障自查/CCD脱膜自查.md)
区分脱膜斑点和坏点；固定位置的红/白亮点、高 ISO 更明显、甚至拖成竖线，
更像坏点/坏线。

## 已收录

| 工具 | 作者 | 类型 | 适用系统 | 下载 | 状态 |
|---|---|---|---|---|---|
| [M9 亮点坏线简单修复工具](M9亮点坏线简单修复工具.md) | 达不溜先森 | 机内屏蔽（写坏点表，高风险） | Win/macOS/Linux 浏览器本地运行 | [小红书原帖](https://xhslink.com/o/JjZ9Ot4ayn) · [本仓 Releases 下载 ZIP](https://github.com/junpengxx/leica-m9-community/releases/download/hot-pixel-tool/LeicaM9HotPixelRepair.zip) | 已收录 |
| [FixBadPixels 后期坏点修复](FixBadPixels后期修复.md) | Eric Chan | 后期修复（修已拍 DNG，低风险） | 仅 Mac（Intel 64 位，老系统时代测试，现代 macOS 待核） | 作者原链接：[文档 PDF](https://people.csail.mit.edu/ericchan/tmp/FixBadPixels.pdf) · [下载 ZIP](https://people.csail.mit.edu/ericchan/tmp/FixBadPixels.zip) | 已收录 |

## 收录原则（版权）

- 每个工具一页：作者、原发布链接、版权声明、版本、文件大小、校验和、
  使用步骤（配图）、效果前后对比、已知问题。
- **声明版权不等于有转载权。** 文件转存到本仓库前，先取得作者明确同意；
  没联系上或未获同意的，只放介绍和作者原链接（包括百度网盘原链接），不搬运文件。
- 作者本人想认领、更新或下架自己的工具：开 issue 联系维护者，优先处理。

## 想投稿你的工具？

看 [投稿与纠错](../CONTRIBUTING.md)，或按
[模板-修复工具页](模板-修复工具页.md) 把信息发给维护者。
