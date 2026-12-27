# community-assistant-app

社区助手 Android 客户端在线更新分发仓库（C 方案 · 国内加速多源）。

- `updates.json`：最新版本的版本码、版本号、更新日志、APK 下载地址与 SHA-256 校验值
- Releases：APK 附件（固定签名指纹 `30b99eff…000562`）

客户端逐跳 HTTPS + SHA-256 + 官方签名证书指纹校验；加速镜像仅作传输通道，不作信任根。
