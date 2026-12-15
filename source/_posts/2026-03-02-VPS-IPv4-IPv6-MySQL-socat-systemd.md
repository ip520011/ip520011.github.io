---
title: "用双栈 VPS 做 IPv4 → IPv6 的 MySQL 端口转发（socat + systemd）"
date: 2026-03-02 14:19:00
updated: 2026-03-02 14:21:33
tags:
  - "CentOS"
  - "Debian"
  - "IPv6"
  - "MySQL"
  - "VPS"
categories:
  - "网络与域名"
---

{% box color:blue 文章说明 %}
手里只有一台对外可用 IPv4 的服务器，但目标 MySQL 只开在纯 IPv6 机器上时，可以用一台**双栈 VPS**做四层 TCP 转发：在转发机上监听 IPv4 端口，把流量转到目标 IPv6 的 MySQL 端口即可。

本文记录一次实操：把转发机的 `IPv4:13306` 转发到目标 IPv6 `2a01:4f8:151:534a:5a::a:13306`，并做成 systemd 后台服务常驻运行。
{% endbox %}

## 场景与目标

- 转发机：一台双栈 VPS（外部客户能访问它的 IPv4；它自己能出站访问 IPv6）。
- 目标库：MySQL 仅在 IPv6 上可达，地址 `2a01:4f8:151:534a:5a::a`，端口 `13306`。
- 目标：外部客户端只需要连 `转发机IPv4:13306`，就能访问目标 MySQL。

{% note color:amber 使用范围 这是一种“协议无关”的 TCP 代理，适用于 MySQL 这种纯 TCP 服务。 %}

## 连通性自检（很关键）

在转发机上先验证自己能连到目标 IPv6 的 13306，否则转发再正确也没用：

```bash
nc -6vz 2a01:4f8:151:534a:5a::a 13306
```

如果不通，优先检查目标机防火墙或安全组是否放行 13306，以及 MySQL 是否真的监听在 IPv6 地址上（例如 `bind-address` 配置）。

## 方案一：临时后台运行（nohup）

临时测试或短期使用，可以直接后台跑 `socat`：

```bash
nohup socat TCP4-LISTEN:13306,fork,reuseaddr TCP6:[2a01:4f8:151:534a:5a::a]:13306 \
  >/var/log/socat-mysql-forward.log 2>&1 &
```

这里的 `TCP4-LISTEN` 表示只监听 IPv4，`TCP6:[IPv6]:port` 表示转发到 IPv6 目标，`fork` 用于并发处理多个连接。

停止可用（按需改端口）：

```bash
pkill -f 'socat TCP4-LISTEN:13306'
```

## 方案二：做成 systemd 服务（推荐）

长期运行建议交给 systemd：自动重启、开机自启、日志进 journald，维护更省心。

### 1. 安装 socat

Debian/Ubuntu：

```bash
apt-get update
apt-get install -y socat
```

### 2. 创建服务文件

写入 `/etc/systemd/system/mysql-v4-to-v6-forward.service`：

```bash
cat >/etc/systemd/system/mysql-v4-to-v6-forward.service <<'EOF'
[Unit]
Description=MySQL IPv4->IPv6 port forward (socat)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP4-LISTEN:13306,fork,reuseaddr TCP6:[2a01:4f8:151:534a:5a::a]:13306
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
EOF
```

这种写法是常见的“用 systemd 管 socat 端口转发”模式：把转发命令写进 `ExecStart=`，用 `Restart=` 确保异常退出后拉起。 

### 3. 启动并设置开机自启

```bash
systemctl daemon-reload
systemctl enable --now mysql-v4-to-v6-forward.service
```

### 4. 查看状态与日志

```bash
systemctl status mysql-v4-to-v6-forward.service
journalctl -u mysql-v4-to-v6-forward.service -f
```

## 安全与使用建议

- 强烈建议在转发机上用防火墙只放行“需要访问数据库的来源 IP”，不要把 13306 全网开放（MySQL 暴露公网风险很高）。
- 如果你希望客户端仍使用默认 3306，可以把转发机监听端口从 13306 改为 3306（前提是转发机本地 3306 没被占用），转发目标端口仍然是 13306。

***

如果你告诉我：转发机的系统发行版（Debian/Ubuntu/CentOS/Alpine）以及你希望对外暴露的端口是 13306 还是 3306，我可以把 blog 里再补上对应的防火墙（ufw/firewalld/iptables）示例，做到“只允许指定 IP 访问”。
