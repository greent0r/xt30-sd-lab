# X-T30 SD Lab

第一代富士 **X-T30 2.01** 的独立社区研究。公开版提供**实验记录、官方固件下载指南和离线校验器**。固件二进制与公众生成器尚未发布。

**[下载指南和校验器 ZIP](https://github.com/greent0r/xt30-sd-lab/releases/latest/download/xt30-sd-lab.zip)** · [发布说明](https://github.com/greent0r/xt30-sd-lab/releases/latest)

1. 按[官方固件下载指南](docs/DOWNLOAD.md)准备所需文件。
2. 解压 ZIP，双击 `tools/check-files.html`。一次选中四份官方 `.DAT`，或选中一套已有的 `ffboot.bin` 和 `ffinit.bin`，再点 **校验 SHA-256**。文件留在本机。

日用实验版实现了四种胶片模拟、彩色效果蓝、白色优先和氛围优先。SD 启动和拍照在一台机身上做过实测。录像、闪光和机内 RAW 转换的白平衡路径做过模拟，实际输出仍待验证。 [功能与测试结果](docs/STATUS.md)

- [SD 启动和故障恢复](docs/USAGE.md)
- [构建依赖、缺口和文件指纹](docs/REPRODUCIBILITY.md)
- [发布范围、权利与风险](docs/DISTRIBUTION.md) · [第三方来源](THIRD_PARTY_NOTICES.md)

遇到问题可提 [Issue](https://github.com/greent0r/xt30-sd-lab/issues/new)，写明机身版本、卡型号、文件 SHA-256 和复现步骤。请勿上传固件、第三方补丁或含个人信息的照片与日志。

本项目非营利，与富士胶片无隶属、赞助或背书关系。原创文档与校验器采用 [MIT 许可证](LICENSE)。

## English

Independent research notes and an offline verifier for the **original Fujifilm X-T30, body firmware 2.01**. [Download the docs and verifier](https://github.com/greent0r/xt30-sd-lab/releases/latest/download/xt30-sd-lab.zip). Extract the ZIP and open `tools/check-files.html`. Guides are in Simplified Chinese. Firmware and a public builder are outside this release. [Official X-T30 firmware](https://www.fujifilm-x.com/global/support/download/firmware/cameras/x-t30/)
