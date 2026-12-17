# LeshyAI 公开发布仓库

此仓库只提供 LeshyAI 的公开安装包、版本说明和自动更新清单，不包含私有源码或开发历史。

- `update.json`：供软件启动时检查最新稳定版。
- GitHub Releases：下载对应版本的 ZIP 发布包。
- 每个 ZIP 的 SHA-256 同时记录在更新清单和版本发布说明中，软件校验通过后才会安装。

清华 TUNA `github-release` 仅镜像选定的常用项目，本仓库当前不在其镜像范围内。更新器优先使用 HTTPS 官方直连，失败后尝试清单中已实测的 `ghproxy.net` 镜像，再回退系统代理。无论使用哪个通道，下载内容都必须与同一更新清单中的 SHA-256 完全一致。

程序文件、用户设置和 AI 密钥彼此分离。自动更新不会覆盖 `%LOCALAPPDATA%\\LeshiAI`，也不会覆盖程序目录中的 `app.local.json`。
Public LeshyAI release packages and update manifests
