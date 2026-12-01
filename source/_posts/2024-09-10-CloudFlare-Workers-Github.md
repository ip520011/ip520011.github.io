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

> 项目地址：hunshcn/gh-proxy: github release、archive 以及项目文件的加速项目
> 项目简介：github release、archive 以及项目文件的加速项目，支持 clone，有 Cloudflare Workers 无服务器版本以及 Python 版本

1. 注册一个 CloudFlare 账户
2. 进入 CF Workers 页面，点击 创建应用程序

![image.png][1]

3. 点击 创建 Worker

![image.png][2]

4. 按需填写 名称，点击右下角 部署

![image.png][3]

5. 点击 编辑代码

![image.png][4]

6. 将代码复制并替换编辑框里的内容，点击右边的 保存并部署，返回刚才的管理页面

> 代码地址：cdn.jsdelivr.net/gh/hunshcn/gh-proxy@master/index.js

![image.png][5]

1. 点击查看链接，显示如下界面即为成功

![image.png][6]
![image.png][7]

> # Cloudflare Workers 计费

> 到 overview 页面可参看使用情况。免费版每天有 10 万次免费请求，并且有每分钟 1000 次请求的限制。

> 如果不够用，可升级到 $5 的高级版本，每月可用 1000 万次请求（超出部分 $0.5/百万次请求）。

[1]: /uploads/2024/09/6210404.png
[2]: /uploads/2024/09/1066144565.png
[3]: /uploads/2024/09/2209214830.png
[4]: /uploads/2024/09/2085633267.png
[5]: /uploads/2024/09/3539435374.png
[6]: /uploads/2024/09/3907037151.png
[7]: /uploads/2024/09/2518322441.png
