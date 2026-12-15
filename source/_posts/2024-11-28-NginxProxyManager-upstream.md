---
title: "NginxProxyManager 配置upstream 负载均衡"
date: 2024-11-28 15:48:00
updated: 2024-11-28 15:52:41
tags:
  - "GitHub"
  - "Nginx"
categories:
  - "网络与域名"
---

## 背景

NPM 默认不支持通过配置 upstream 为多个后端服务做负载均衡。

本质上，NPM 就是 nginx 加上一些自动化的通用配置，因此负载均衡功能应该是支持的。

网上相关资料不多，NPM 界面本身无法直接完成这项配置。GitHub issue 中有一种变通实现方式：

{% box color:amber 社区回复 %}
> Hi Guys, I know there is another way to achieve load balancing.
>
> First you need to create a custom directory under the data/nginx directory corresponding to the server where you deploy npm, and then create a file named http.conf in the custom directory. The content of the file is upstream your_server { server … }
>
> Then go back to your npm background, select the corresponding Proxy Host.
>
> And finally select the Advanced option, fill in the location configuration, such as location /api { proxy_pass http://your_server }.
>
> OK, like this npm achieves the effect of load balancing.
{% endbox %}

## 配置 upstream

在 NPM 的配置目录 `data/nginx` 下创建 `custom` 目录，并在其中创建 `http.conf` 文件，写入类似下面的 upstream 配置：

```nginx
upstream my_custom_upstream {
  server 172.20.1.15:8000;
  server 172.20.1.16:8000;
}
```

然后打开 NPM 配置界面，在高级配置中添加一个根路径的 `location`，将请求转发到配置的 upstream：

![m410j5t6.png](/uploads/2024/11/3731830466.png)

## 日志说明

核查请求是否进入负载均衡时，日志中会出现 `[Sent-to 172.20.1.15]`，看起来好像每次都只走一个节点。这是 NPM 官方配置中指定的变量，它取的是第一个标签页配置里的后端地址，不影响实际负载均衡。

如果想修改访问日志以观察效果，可以修改 `/etc/nginx/nginx.conf` 中的 `log_format proxy` 配置，将 `[Sent-to $server]` 改为 `[Sent-to $server|$upstream_addr]`。

## 参考资料

- <https://github.com/NginxProxyManager/nginx-proxy-manager/issues/156#issuecomment-1541582980>
