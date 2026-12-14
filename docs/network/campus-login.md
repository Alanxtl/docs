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

## 常用命令

通过 SSH 连到服务器时，先用 `bit-login check` 看当前账号，再用 `sudo bit-login plan` 看调度建议。下面这些命令都不会切换账号。

| 想看什么 | 命令 |
| --- | --- |
| 当前是否在线、登录账号和剩余流量 | `bit-login check` |
| 配置文件路径、账号总数和启用数量 | `sudo bit-login validate` |
| 根据当前余额和其他账号的缓存，预演下一步调度 | `sudo bit-login plan` |
| 上次和下次自动检查时间 | `systemctl list-timers campus-login.timer` |
| 最近 20 条自动登录日志 | `sudo journalctl -u campus-login.service -n 20 --no-pager` |
| 查看更多命令和参数 | `bit-login --help` |

如果看到 `hold: unmanaged session`，说明当前在线账号不在配置里。程序会保留连接，等自然掉线后再接管。

### 可能中断 SSH 的操作

**如果 SSH 是你唯一的连接方式，先别手动执行下面的命令。** 平时改完配置，等定时任务自动读取即可。

| 命令 | 作用 |
| --- | --- |
| `sudo bit-login ensure` | 立即执行一次检查，必要时登录、刷新余额或切换账号 |
| `sudo bit-login refresh` | 轮流登录查询余额，结束后尝试恢复原连接。遇到未纳管账号时跳过 |

## 账号怎么自动调度？

只启用一个账号时，服务器掉线后会用它重新登录。启用多个账号后，服务器会优先沿用当前账号。接近个人预留流量或服务器月预算上限时，程序会优先切换到可用流量最多的账号。

如果所有账号都到了保护线，服务器会保留当前连接，继续下载可能用掉个人预留流量。多账号模式下，其他账号的余额缓存默认有效 24 小时。首次运行或缓存到期时，即使当前流量充足，也可能轮登查余额，短暂中断 SSH。

源码见 [Alanxtl/BIT-login](https://github.com/Alanxtl/BIT-login)，调度规则在 [src/scheduler.rs](https://github.com/Alanxtl/BIT-login/blob/main/src/scheduler.rs)。
