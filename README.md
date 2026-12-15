# Duou-Switch 官方下载

**[Duou-Switch 4.9.0](https://github.com/DuouTech/duou-switch-releases/releases/tag/v4.9.0)** · Windows x64 · 当前用户安装

[国内下载（CNB）](https://cnb.cool/duoutech/duou-switch/-/releases/latest/download/Duou-Switch_x64-setup.exe) · [GitHub 下载](https://github.com/DuouTech/duou-switch-releases/releases/latest/download/Duou-Switch_x64-setup.exe) · [历史版本](https://github.com/DuouTech/duou-switch-releases/releases)

授权中心支持分组排序和隐藏。应用页可按渠道管理多份 CLI。本版还修复了旧数据库升级、Antigravity 登录、分支会话重复统计和连续保存配置的问题。

## 升级

- 已安装的用户可以从「设置 → 关于」检查更新。手动升级前请退出本地路由，保持原安装目录，保留 `.duou-switch` 资料。
- Duou-Switch 使用独立的数据目录、`duou-switch://` 协议和默认路由端口 15722。两款产品共用一台电脑时，先退出或释放原有路由，再在另一款产品中启用对应配置。保存配置后仍需手动启用。
- 4.0.0 用户请手动运行安装包。带 Acceptance 标识的包仅供测试。

## 核对安装包

上方的两个固定下载入口会随正式版更新。以下校验值对应 [Duou-Switch_4.9.0_x64-setup.exe](https://github.com/DuouTech/duou-switch-releases/releases/download/v4.9.0/Duou-Switch_4.9.0_x64-setup.exe)，文件大小为 16,801,458 字节。

`SHA256 44f5640519d63f38aa7afca058343f6408d5b733fa7abe026ce78a6d01356204`

本版安装器和签名已通过公开下载核验。客户端使用独立的 Tauri 更新公钥和 [stable 清单](https://raw.githubusercontent.com/DuouTech/duou-switch-releases/main/channels/stable/latest.json) 验签。安装器未附 Windows Authenticode 发布者证书。

## 发行文件

GitHub 是正式发行源，CNB 每 30 分钟检查新版本。[查看镜像任务](https://cnb.cool/duoutech/duou-switch/-/builds)。同步出现延迟时，可从上方 GitHub 入口下载。

版本安装器与固定文件名 `Duou-Switch_x64-setup.exe` 对应同一份内容。发行附件还包括更新签名、更新清单、两个校验文件、中文说明和 MIT 许可。GitHub 自动生成的 Source code 压缩包仅包含本分发仓库资料。请使用上方的 Windows 安装包。

本项目保留 CC Switch 作者版权、MIT 许可和第三方署名。
