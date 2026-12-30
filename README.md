# Limingcode 科研版

Limingcode 把模型会话、项目资料和远程任务放在一个科研工作台中。可以在 Mac 上安排分析，在手机或平板上跟进，回到原项目继续工作。

[下载最新版本](https://github.com/xlmming/limingcode/releases/latest) · [所有版本](https://github.com/xlmming/limingcode/releases) · [反馈问题](https://github.com/xlmming/limingcode/issues)

## 适用场景

- 按项目管理会话、资料、工作副本和研究记录。
- 选择已配置的模型和思考档位，组织多角色讨论，查看各账号的限额和重置时间。
- 在授权的账号池内接力，保留多实例隔离和跨账号接续设置。
- 连接已授权的计算环境，查看长任务、终端、文件传输和 Bot 进度。

## 下载与更新

| 设备 | 如何安装 |
| --- | --- |
| Apple 芯片 Mac | 打开 DMG，把 Liming Code 拖入「应用程序」。首次覆盖前先结束任务并正常退出旧版。 |
| Android ARM64 手机 | 选择名称包含 `phone` 的 APK。 |
| Android ARM64 平板 | 选择名称包含 `tablet` 的 APK。与手机版共用包名，按设备选择其一。 |
| iPhone | 查看发布说明。iPhone 版需使用已配对 Mac 的签名和安装流程。公开发布不含个人开发签名的 IPA。 |

从 Mac R63 起，软件会定期检查本仓库的正式版，无需 GitHub 账号。也可以在「设置 → 更新与关于」中检查。确认下载后，软件会核验项目签名、文件摘要和版本，等任务空闲后备份、覆盖并重新打开。R62 及更早版本请先手动安装一次。

Android 2.9.0 起支持应用内检查和下载。安装前会核对包名、版本、设备类型和签名，最后由 Android 询问是否允许安装。

**签名说明**　公开 Mac 包使用 macOS 本地签名，未经过 Apple 公证。首次打开时系统可能拦截。请仅使用本仓库的正式发布，核对下载来源和校验值。发布清单由项目的独立密钥签名，应用内更新使用内置公钥验证。

本仓库用于项目介绍、安装包发布与问题反馈。模型账号、CLI 登录和服务器权限由使用者自行配置。提交问题时请注明版本、设备和复现步骤，并从日志和截图中移除私人信息、密钥、服务器地址和未公开的研究数据。

## 项目来源

Limingcode 基于 [T3 Code](https://github.com/pingdotgg/t3code) 开发，由本项目独立维护和发布。感谢上游开发者及贡献者。本项目是非官方衍生项目，与 T3 Tools Inc. 没有隶属或赞助关系。

T3 Code 的版权归 T3 Tools Inc. 及相应权利人所有，适用[上游 MIT 许可证](https://github.com/pingdotgg/t3code/blob/main/LICENSE)。应用保留相应的版权、许可和第三方声明。上游名称仅用于说明项目来源。
