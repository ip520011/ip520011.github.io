---
title: "CloudFlare Workers 设置使用自己的域名"
date: 2024-09-10 16:47:00
updated: 2024-09-13 09:42:04
categories:
  - "网络与域名"
tags:
  - "Cloudflare"
  - "DNS"
  - "GitHub"
---

{% box color:blue 文章背景 %}
Cloudflare 是全球知名的 CDN 解决方案和域名解析服务商。Workers 是基于其全球 CDN 网络运行的无服务器应用服务。

之前分享了使用 Cloudflare Workers 搭建 GDIndex 的方法。通过这种方式创建的默认域名比较长（`*.workers.dev`），不太适合分享，因此考虑使用自己的域名访问。
{% endbox %}

## 核心原则

只要 Cloudflare CDN 本身支持的域名，都可以作为 Cloudflare Workers 的域名。需要注意的是，该域名必须托管在 Cloudflare 上，即域名的 Name Server 必须是 Cloudflare。

使用其他教程设置自定义域名却无法生效，通常就是因为域名没有托管在 Cloudflare 上。

## 配置步骤

主要分为两步：先将自定义域名添加到 Cloudflare 网络，再将该域名指向 Worker 子域名进行关联。两步没有严格的先后顺序。

### 1. 添加自定义域名

如前面所述，域名必须托管在 Cloudflare。在其他 DNS 注册商通过 CNAME 接入是不行的，会出现各种异常错误。域名托管的操作根据页面提示完成即可。

![image.png][1]

域名添加成功后，新增一条 DNS 记录。`Name` 填写要作为自定义域名的子域名部分，例如 `gd.idcfq.com` 填写 `gd`；记录值不重要，关键是启用代理（Proxied）。

![image.png][2]

### 2. 关联 Worker

创建 Worker 后，切换到域名页面中的 **Workers** 页签（不是在 Workers 页面中），点击 **Add route** 添加关联：

![image.png][3]

`Route` 填写上一步的子域名加路径，例如 `gd.idcfq.com/_`。Worker 选择需要通过自定义域名访问的服务。因此需要先创建 Worker，再进行关联：

![image.png][4]

完成后，就可以通过自定义域名（例如 `https://gh-proxy.us.kg`）访问 Worker 服务。

## 总结

总结一下，两个关键点：

- 域名必须托管在 Cloudflare。
- Worker 创建后需要添加路由关联。

[1]: /uploads/2024/09/2220602170.png
[2]: /uploads/2024/09/1172817533.png
[3]: /uploads/2024/09/2346349798.png
[4]: /uploads/2024/09/3078677098.png
