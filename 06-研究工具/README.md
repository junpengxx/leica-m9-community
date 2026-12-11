# 06 · 研究工具

[返回首页](../README.md) ｜ 关键词：工具、逆向、pwadsplit、xortool、libgphoto2

> 这一区需要编程基础。普通用户不用看，跳过不影响用相机。
> 刷改版固件有变砖风险；动手前备好一张原厂固件卡用于恢复。

这里只做索引，工具都在各自的仓库里，按各自的许可证使用。

| 工具 | 做什么 | 和 M9 的关系 |
|---|---|---|
| [alexhude/LeicaHacks](https://github.com/alexhude/LeicaHacks) | 徕卡 M 固件逆向工具集；`pwadsplit` 解包 M8/M9 固件包，`xortool` 处理 M9 固件 XOR 加密 | 直接相关（另含 M240 工具） |
| [iampaulc/open-camera-firmware](https://github.com/iampaulc/open-camera-firmware) | 松下/徕卡 Venus 引擎 UPD、富士、尼康固件工具箱 | **与 M9 无关**：它的徕卡支持是 D-Lux / V-Lux 类机器，列在这里是为防混淆 |
| libgphoto2 | 开源相机 USB 控制 | M9 在支持列表内（控制/传文件，不刷机） |

相关参考（非 M9）：M8 有社区固件补丁项目（如 gasdevmco/leica-m8-firmware），
做法是「不附带徕卡固件，用户用自己的原厂文件打补丁」，
以后本仓库收补丁类投稿可参考这个模式。

想收录你的工具：看 [投稿与纠错](../CONTRIBUTING.md)。
