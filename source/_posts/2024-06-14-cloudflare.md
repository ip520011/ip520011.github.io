---
title: "通过cloudflare实现内网穿透"
date: 2024-06-14 14:18:53
updated: 2024-06-14 14:18:53
categories:
  - "网络与域名"
tags:
  - "Cloudflare"
  - "DNS"
  - "Linux"
---

## 1. 下载程序

```bash
wget https://git.histb.com/cloudflare/cloudflared/releases/download/2023.4.1/cloudflared-linux-arm -O /usr/bin/cloudflared
```

## 2. 设置权限

```bash
chmod +x /usr/bin/cloudflared
```

## 3. 登录

```bash
cloudflared login
```

## 4. 授权

把 SSH 页面显示的网址复制到浏览器中打开，登录账号并选择域名，然后点击授权。

## 5. 创建隧道

```bash
# 20230701 是通道名
cloudflared tunnel create 20230701

# 输出示例
Tunnel credentials written to /root/.cloudflared/818f00ee-a2af-4171-a7c6-ae57ebcb35e3.json.
cloudflared chose this file based on where your origin certificate was found.
Keep this file secret. To revoke these credentials, delete the tunnel.
Created tunnel 20230701 with id 818f00ee-a2af-4171-a7c6-ae57ebcb35e3
```

{% note color:amber 隧道 ID 此步骤会返回通道 ID，例如 `818f00ee-a2af-4171-a7c6-ae57ebcb35e3`。 %}

## 6. 配置隧道

把上一步的隧道 ID 和凭据文件路径填入配置中的两个位置：

```bash
mkdir -p /etc/cloudflared && cd /etc/cloudflared
vim config.yml
```

```yaml
tunnel: 818f00ee-a2af-4171-a7c6-ae57ebcb35e3
credentials-file: /root/.cloudflared/818f00ee-a2af-4171-a7c6-ae57ebcb35e3.json
ingress:
  - hostname: blog.stay-home.top
    service: http://127.0.0.1
  - service: http_status:404
```

## 7. 给隧道分配域名

```bash
cloudflared tunnel route dns 20230701 blog.stay-home.top
```

## 8. 安装服务

```bash
cloudflared service install
```

## 9. 启动服务

```bash
systemctl start cloudflared
```

## 10. 查看状态

```bash
systemctl status cloudflared
```

以上是本站的内网穿透操作流程。
