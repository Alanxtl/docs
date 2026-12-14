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

保存退出即可。服务器每 5 分钟读取一次配置，无需重启服务。

## 账号怎么自动调度？

只启用一个账号时，服务器掉线后会用它重新登录。启用多个账号后，服务器会优先沿用当前账号。接近个人预留流量或服务器月预算上限时，程序会优先切换到可用流量最多的账号。

如果所有账号都到了保护线，服务器会保留当前连接，继续下载可能用掉个人预留流量。轮流登录查询余额或切换账号时，SSH 连接可能短暂中断。

源码见 [Alanxtl/BIT-login](https://github.com/Alanxtl/BIT-login)，调度规则在 [src/scheduler.rs](https://github.com/Alanxtl/BIT-login/blob/main/src/scheduler.rs)。
