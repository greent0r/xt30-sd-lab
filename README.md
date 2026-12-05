# X-T30 SD Lab

这是第一代富士 **X-T30（机身固件 2.01）** 的独立、非营利研究项目。实验在一台 X-T30 上通过 SD 卡启动，研究更快的 SD 加载、四款胶片模拟、彩色效果蓝和两种自动白平衡。X-T30 II 和 X-T30 III 在部分实验中是参考机型，适用机身仍为一代 X-T30 2.01。

**[下载指南和校验器 ZIP](https://github.com/greent0r/xt30-sd-lab/releases/latest/download/xt30-sd-lab.zip)** · [发布说明](https://github.com/greent0r/xt30-sd-lab/releases/latest)

公开包包含完整实验说明、官方下载指南、文件校验指纹和离线校验器。用户可现在下载官方输入、校验文件，也可核对自己已有的启动文件。**定制固件、公众生成器尚未发布。** 维护机上的本地脚本已经重建出同一套日用文件，公众复现仍有输入准备、移植和权利核对工作。

## 做了什么，验证到哪一步

| 功能 | 已实现 | 已验证和待验证 |
| --- | --- | --- |
| SD 卡启动 | 标准和快速两套启动文件，快速版 `ffboot.bin` 约 29.7 MB | 一台机身实测启动。快速版人工计时约 5–6 秒。不同卡和自动启动的可靠性待验证。 |
| 四种胶片模拟 | 经典负片、ETERNA 漂白效果、怀旧负片和 REALA ACE，接入图像处理、菜单和文件信息 | 核对过四档的菜单和图标，保留 NC 实拍证据。全部档位与原厂机型的色卡一致性待验证。 |
| 彩色效果蓝 | 关、弱、强，接入主菜单、Q 菜单和设置保存路径 | 有三个档位的实拍对照。菜单提交、Q 菜单分配和设置读写做过模拟。 |
| 白色优先、氛围优先 | 拍照白平衡、微调、JPEG 档位、RAF 实际值和备选校正 | 两档均有拍照证据。部分条件下氛围优先与 AUTO 重合，这是核对过的原厂行为。 |
| 录像、闪光和机内 RAW 转换 | 接入了有关的白平衡选项及处理路径 | 验证限于电脑模拟。录像和闪光的成片以及机内 RAW 最终导出待实测。 |

## 准备、复现和使用

1. 按[官方固件下载指南](docs/DOWNLOAD.md)准备所需文件。
2. 解压 ZIP，双击 `tools/check-files.html`。一次选中四份官方 `.DAT`，或选中一套已有的 `ffboot.bin` 和 `ffinit.bin`，再点 **校验 SHA-256**。文件留在本机。
3. 已合法取得实验启动文件的用户，可阅读[备份、SD 启动和恢复](docs/USAGE.md)。先用专用测试卡验证开关机、菜单、拍照和回放。

| 需要了解 | 在哪里看 |
| --- | --- |
| 功能清单、测试过程、已知问题、潜在风险和未实现项 | [功能、验证与局限](docs/STATUS.md) |
| 需要哪些输入、如何重建各阶段、能复现到哪一步 | [构建与复现](docs/REPRODUCIBILITY.md) |
| 怎样备份、确认版本、放卡、启动和回到原厂模式 | [文件校验、SD 启动和恢复](docs/USAGE.md) |
| 开源许可、非营利与非官方声明、第三方权利和发布风险 | [发布范围和权利声明](docs/DISTRIBUTION.md) · [第三方来源](THIRD_PARTY_NOTICES.md) |

## 注意事项

实验只记录 SD 卡启动。以往发生过黑屏、关机拨杆无响应以及断电后机身设置重置。请使用自己有权操作的设备和已备份的测试卡，按[操作说明](docs/USAGE.md)核对文件和启动方式。复现问题时，请提供机身版本、卡型号、文件 SHA-256 和出错步骤。 [提交 Issue](https://github.com/greent0r/xt30-sd-lab/issues/new)

## 许可与声明

项目免费、非营利，与富士胶片无隶属、赞助或背书关系。[MIT 许可证](LICENSE)适用于本仓库的原创文档与校验器。富士固件、品牌、图标、校准数据和其他上游材料适用各自权利及条款。请勿在仓库或 Issue 上传专有文件、第三方补丁或含有个人信息的照片和日志。 [声明与权利反馈](docs/DISTRIBUTION.md)

## English

Independent research notes and an offline verifier for the **original Fujifilm X-T30, body firmware 2.01**. [Download the docs and verifier](https://github.com/greent0r/xt30-sd-lab/releases/latest/download/xt30-sd-lab.zip). Extract the ZIP and open `tools/check-files.html`. Guides are in Simplified Chinese. Firmware and a public builder are outside this release. [Official X-T30 firmware](https://www.fujifilm-x.com/global/support/download/firmware/cameras/x-t30/)
