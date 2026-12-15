---
title: "通过 CloudFlare Workers 部署 Github 文件加速"
date: 2024-09-10 16:53:00
updated: 2024-09-13 09:41:37
categories:
  - "网络与域名"
tags:
  - "Cloudflare"
  - "GitHub"
  - "Python"
---

{% box color:blue 项目说明 %}
**项目地址**：`hunshcn/gh-proxy`

GitHub release、archive 以及项目文件的加速项目，支持 `clone`，提供 Cloudflare Workers 无服务器版本和 Python 版本。
{% endbox %}

## 创建 Worker

1. 注册一个 Cloudflare 账户。
2. 进入 Cloudflare Workers 页面，点击 **创建应用程序**。

   ![image.png][1]

3. 点击 **创建 Worker**。

   ![image.png][2]

4. 按需填写名称，点击右下角的 **部署**。

   ![image.png][3]

## 部署代码

1. 点击 **编辑代码**。

   ![image.png][4]

2. 将代码复制并替换编辑框中的内容，点击右侧的 **保存并部署**，然后返回管理页面。

{% note color:amber 代码地址 `https://cdn.jsdelivr.net/gh/hunshcn/gh-proxy@master/index.js` %}

![image.png][5]

## 验证访问

点击查看链接，显示如下界面即表示部署成功：

![image.png][6]
![image.png][7]

## 计费说明

{% box color:amber 免费额度 %}
到 Overview 页面可以查看使用情况。免费版每天有 10 万次请求额度，并且每分钟限制 1000 次请求。

如果不够用，可以升级到 $5 的高级版本，每月可用 1000 万次请求，超出部分按 $0.5/百万次请求计费。
{% endbox %}

[1]: /uploads/2024/09/6210404.png
[2]: /uploads/2024/09/1066144565.png
[3]: /uploads/2024/09/2209214830.png
[4]: /uploads/2024/09/2085633267.png
[5]: /uploads/2024/09/3539435374.png
[6]: /uploads/2024/09/3907037151.png
[7]: /uploads/2024/09/2518322441.png
