# community-assistant-app

社区助手 Android 客户端在线更新分发仓库（GitHub 唯一更新源 · 国内加速多源）。

- updates.json：最新版本的版本码、版本号、更新日志、APK 下载地址与 SHA-256 校验值
- Releases：APK 附件（固定签名指纹 30b99eff…000562）

客户端逐跳 HTTPS + SHA-256 + 官方签名证书指纹校验；加速镜像仅作传输通道，不作信任根。

## 许可证

[GPL-3.0](LICENSE) © jimhuhu

本仓库分发的 APK 及其对应源码以 GPL-3.0 授权：可自由使用、修改、分发，
衍生作品须同样以 GPL-3.0 开源并保留版权与免责声明。如需获取对应源码，
可通过 GitHub Issue 联系维护者。
