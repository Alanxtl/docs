---
title: 校园网自动登录
nav_order: 12
---

# 校园网自动登录

服务器已配置自动登录。修改账号或密码时，只需编辑一个文件。

```bash
sudoedit /etc/campus-login/config.toml
```

找到自己的 `[accounts.别名]`，修改 `username` 和 `password`。如果只是改了密码，只改 `password` 那一行即可。

```toml
[accounts.example]
username = '你的学号'
password = '你的校园网密码'
```

新增账号时，用一个未使用的别名替换 `example`，保留其他人的配置。文件里有明文密码，请勿上传或截图分享。

保存退出即可。服务器每 5 分钟读取一次配置，无需重启服务。多账号轮登时可能短暂断网，影响 SSH 连接。
