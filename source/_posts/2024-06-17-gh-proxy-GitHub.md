---
title: "docker-compose部署gh-proxy(GitHub加速代理)"
date: 2024-06-17 14:46:00
updated: 2024-09-27 17:21:54
categories:
  - "网络与域名"
tags:
  - "代理"
  - "Cloudflare"
  - "DNS"
  - "Docker"
  - "Docker Compose"
  - "gh-proxy"
  - "GitHub"
  - "Python"
---

{% box color:blue 项目简介 %}
`gh-proxy` 用于加速 GitHub release、archive 以及项目文件，支持 `clone`，提供 Cloudflare Workers 无服务器版本和 Python 版本。
{% endbox %}

## 演示地址

[GitHub 文件加速](https://gh-proxy.us.kg/)

## Docker 部署

{% note color:amber 网络要求 使用 Docker 版本部署的机器必须能够正常连通 GitHub。 %}

### Python 版本

```bash
docker run -d --name="gh-proxy-py" \
  -p 0.0.0.0:81:80 \
  --restart=always \
  hunsh/gh-proxy-py:latest
```

部署完成后访问 `http://你的 IP:81`。

## Cloudflare Workers

首页：https://workers.cloudflare.com

1. 注册并登录 Cloudflare，进入 Workers 页面。
2. 点击 **Start building**，设置一个子域名。
3. 创建 Worker，将 Cloudflare Workers 版本的 gh-proxy 代码复制到代码编辑框中。
4. 点击 **Save and deploy**。如果部署正常，右侧会显示首页。

两个参数需要特别留意：

- `ASSET_URL`：静态资源的 URL，即页面中显示的输入框单页面地址。
- `PREFIX`：访问前缀，根路径为 `/`。如果自定义路由为 `example.com/gh/*`，需要将 `PREFIX` 改为 `/gh/`，注意不要漏掉斜杠。

## 使用方法

直接在网页中输入需要加速的 GitHub 链接，或者在原链接前加上 `http://你的 IP:81/`。

## 开源地址

- 项目：`hunshcn/gh-proxy`
- 简介：GitHub release、archive 以及项目文件的加速项目
- Star：6413
- Fork：1596
- 语言：Python
- 分支：`master`
